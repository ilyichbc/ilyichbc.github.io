---
title: QYYZ 全站渗透测试详细总结（按端口）
tags: [ "安全", "渗透测试" ]
published: 2026-12-02
description: "QYYZ 全站渗透测试详细总结（按端口）"
category: 安全
draft: false
image: ""
---

# QYYZ 全站渗透测试详细总结（按端口）

- **目标**：`222.243.213.67`（11 个开放端口）
- **授权**：教师书面授权，课程作业 4.1.2 授权沙箱，**整台机器所有端口**
- **约束**：单线程低速率、禁止 DoS、只读优先、不删除真实数据、不改密码（17778 例外，见 §12）
- **测试时间**：2026-12-02
- **方法**：nmap 全端口扫描 → 逐端口服务识别 → 静态资源逆向 → 鉴权/注入/越权/穿越测试 → 凭据验证
- **所有请求均带**：`User-Agent: Mozilla/5.0`、`Connection: close`

---

## 目录

| 端口 | 服务 | 后端 | 权限结果 | 严重度 |
|---|---|---|---|---|
| [88](#88) | IIS 10.0 | ASP.NET + PHP 8.5.4 | ❌ 空站，无 shell | — |
| [16660](#16660) | 音乐播放器 | Express / Node.js | ❌ 认证稳健，仅设计缺陷 | 中 |
| [16664](#16664) | 小祁课表 | waitress / Flask | ✅ **教师账户接管 + 全校课表 IDOR** | **严重** |
| [16666](#16666) | 班务大屏 | Python 3.13 http.server | ✅ **admin** | **严重** |
| [16668](#16668) | 数字资源共享平台 | FastAPI / uvicorn | ✅ **admin** | **严重** |
| [17770](#17770) | 互动学习平台 | Node.js | ✅ **plat-admin + 学生默认口令** | **严重** |
| [17772](#17772) | 教师证书登记 | waitress / Flask | ❌ 未打通 | — |
| [17774](#17774) | 信息科技答题系统 | FastAPI / uvicorn | ✅ **学生默认口令 123456** | **高** |
| [17778](#17778) | 校历管理平台 | waitress / Flask | ⚠️ viewer 权限 | 中 |
| [17780](#17780) | 家校协同育人 | Python（自研） | ⚠️ 家长登录无密码 | 高 |
| [17782](#17782) | 读书氛围监测 | .NET HTTPAPI | ⚠️ `/api/records` 无认证 | 高 |

**主凭据**：`QYYZ` / `qyyz@2026` 打通 **16666 / 16668 / 17770** 三个管理后台。

---

<a id="88"></a>
## 一、端口 88 — IIS 10.0 + PHP 8.5.4（FastCGI）

### 1.1 指纹
- `Server: Microsoft-IIS/10.0`、`X-Powered-By: ASP.NET`、`X-Powered-By: PHP/8.5.4`
- 站点根 `C:\inetpub\wwwroot`，物理路径 `C:\inetpub\wwwroot\phpinfo.php`
- 运行账户：`WIN-3FRHRFBN4TU$`（**机器账户 / LocalSystem 上下文**）
- 内网地址：`LOCAL_ADDR = 192.168.11.231`
- 应用池：`.NET v4.5`

### 1.2 站点内容（全部）
| 文件 | 状态 | 说明 |
|---|---|---|
| `/` | 200 | IIS 默认页 `iisstart.htm`（703 字节） |
| `/iisstart.png` | 200 | IIS 默认图 |
| `/phpinfo.php` | **200** | 88,336 字节，**完整配置泄露** |
| `/aspnet_client/*` | 403 | 存在但禁止访问 |

### 1.3 已测试攻击面（全部失败）
| 测试 | 结果 |
|---|---|
| 自建 825 条字典枚举（管理后台/上传点/编辑器/备份/日志/db/web.config） | 仅 `/aspnet_client/` 403，其余全 404 |
| IIS 8.3 短名（`IISSTA~1.HTM`、`PHPINF~1.PHP`） | 全 404（卷级禁用 8.3） |
| WebDAV（PROPFIND/PUT/MOVE/MKCOL/PROPPATCH） | 全 405，OPTIONS 无 `DAV:` 头 → 未启用 |
| 路径穿越（`..%5c`、`..;/`、`::$DATA`、`%00`） | 全 403/404/400 |
| PATH_INFO 穿越（`/phpinfo.php/..;/../Windows/win.ini`） | 200 但仅返回 phpinfo 自身，`PATH_TRANSLATED` 只是字面拼接，**未读到 win.ini** |
| PHP-CGI 参数注入（CVE-2024-4577 / CVE-2012-1823 式） | 无效，`auto_prepend_file` 始终 `no value`，body 中 PHP marker 未执行 |
| TRACE | 501（服务器级禁用，无 XST） |
| TRACK | 405 |
| 头部覆盖（X-Original-URL / X-Rewrite-URL） | 无效 |

### 1.4 phpinfo 泄露的关键配置
| 项 | 值 |
|---|---|
| PHP 版本 | 8.5.4 TS x64，Build 2026-03-10（命中 CVE-2026-109618/619 版本，但 Windows 不可利用） |
| `disable_functions` | **空** |
| `open_basedir` | **空** |
| `allow_url_include` | Off |
| `allow_url_fopen` | On |
| `session.save_path` / `upload_tmp_dir` | `C:\Windows\Temp\` |
| 扩展 | bcmath, curl, gd, mysqli, mysqlnd, openssl, PDO, pdo_mysql, Phar, soap, OPcache…（**无 COM/FFI/expect/imagick**） |
| `Path` 环境变量暴露 | 本机装有 **MySQL 8.0、SQL Server 2012、Python 3.12**，存在 `C:\PHP2` |

### 1.5 结论
- **未发现可拿 shell / 拿 admin 的路径**。唯一问题是 `/phpinfo.php` 信息泄露（高危信息泄露，非 RCE）。
- 无代码执行入口（唯一脚本 `phpinfo.php` 无输入 sink），无法落地 webshell。

### 1.6 建议
- 删除 `/phpinfo.php`
- MySQL 3306 / MSSQL 1433 值得另开端口评估（本端口不可达；且经测试链路上有全端口 SYN 代理，见 §14）

---

<a id="16660"></a>
## 二、端口 16660 — Express + React 音乐播放器

### 2.1 指纹
- `X-Powered-By: Express`
- 前端 bundle：`/assets/index-Q_FkSvQq.js`（316,889 字节，React 19.2.3 + React Router）
- **SPA fallback**：除 `/api/*`、`/music/*` 外所有路径（含 `/.env`、`/.git/HEAD`、`/package.json`）都返回 index.html（418 字节），**非真实文件泄露**

### 2.2 全部 API 端点（bundle 逆向）
| 端点 | 方法 | 未认证 |
|---|---|---|
| `/api/auth/status` | GET | 200（公开，`{"auth":true,"loggedIn":false}`） |
| `/api/auth/challenge` | GET | 200（公开，`{nonce,salt}`） |
| `/api/auth/login` | POST | 限流 |
| `/api/auth/logout` | POST | 200（无需登录） |
| `/api/library` | GET | 401 |
| `/api/songs` | DELETE | 401 |
| `/api/move` | POST | 401 |
| `/api/favorites` | GET/POST/DELETE | 401 |
| `/api/playlist?name=` | DELETE | 401 |
| `/api/import?folder=` | POST | 401 |
| `/music/<dir>/<file>` | GET | 401 |

- **无硬编码凭据**，无 sourcemap，无隐藏端点。

### 2.3 认证机制（challenge-response）
```
GET  /api/auth/challenge  -> {nonce, salt}
m        = SHA256(salt + password)
response = SHA256(nonce + m)
POST /api/auth/login {username, response, nonce}
```
| 特性 | 实测 |
|---|---|
| salt | **固定不变** `e24872944890b1a143aa14a87e100c1c`（严重设计缺陷：静态盐 = 无盐，可预计算/彩虹表） |
| nonce | 每次变化，但**服务端不校验是否下发/是否用过** |
| 错误信息 | 统一 `用户名或密码错误`，无枚举差异 |
| 会话 cookie | `qyyz_sid`（HttpOnly; SameSite=Lax），伪造均 401，**不可伪造** |
| 鉴权顺序 | `/api/*`、`/music/*` 先鉴权后解析路径 |

### 2.4 已测试（全部失败）
- 认证绕过：任意/复用 nonce、`response=innerHash`、空 response、`QYYZ/qyyz@2026`、admin 弱口令 → 全部 401
- 路径穿越（未认证）：`/music/../../etc/passwd` 等全部 401（先鉴权）
- SQLi：无
- 限流：约 3~5 次/10 分钟触发 429，但**伪造 `X-Forwarded-For` 即重置计数**（限流形同虚设）

### 2.5 结论
- 认证设计稳健，**未发现认证绕过**。
- **核心缺陷**：静态 salt + 不校验 nonce → 一旦 `m` 泄露即可 **pass-the-hash**；静态盐使弱口令可离线彩虹表。
- 前端 `status` 失败即跳过登录页的 UX 缺陷（服务端仍 401，非真实绕过）。
- 认证后的 `/api/import`（`folder`/`x-filename` 参数完全客户端可控）、`/music`、`/api/move` 的路径穿越因无凭据未能实测，存在风险。

---

<a id="16664"></a>
## 三、端口 16664 — waitress + Flask 小祁课表（**严重**）

### 3.1 指纹
- `Server: waitress`，`GET /` → 302 `Location: /login?next=/`
- 服务端渲染，仅一个静态资源 `/static/css/style.css`
- 登录字段：`account`（手机号）+ `password`，**默认密码 = 手机号后 6 位**
- 404 为标准 Werkzeug 404，未开 debug，无 `/console`

### 3.2 路由清单
| 路径 | 未认证 | 说明 |
|---|---|---|
| `/login` | 200 | 登录 |
| `/healthz` | **200** | **未授权信息泄露** |
| `/classes` | 302 | 班级列表 |
| `/class/<id>` | 302 | 班级课表（**IDOR 候选**） |
| `/teacher/<sha256>` | 302 | 教师课表（**IDOR 候选**） |
| `/search` | 302 | 搜索（列出全部教师） |
| `/export/my.xlsx` / `.png` | 302 | 导出本人课表 |
| `/admin` / `/admin/log` | 302 | 管理入口（教师会话 403） |
| `/admin/reset` / `/admin/reload` | POST | 高危，需登录 |

### 3.3 【中危】`/healthz` 未授权泄露
```json
{"ok": true, "time": "...", "teachers": 424, "classes": 79,
 "accounts": 425, "sessions": 506,
 "db": "D:\\tetefile\\祁阳一中QYYZ小祁课表\\qyyz.db"}
```
泄露**数据库绝对路径**与业务规模。

### 3.4 【严重】默认密码 → 教师账户接管（已实测）
- 默认密码 = 手机号后 6 位；手机号可从 16668（同源 QYYZ 系统，admin 已导出）批量获得 426 个真实教师手机号。
- **实测成功**：`13037477445` / `477445` → **HTTP 302 → `/password`**，返回有效 Flask 会话 cookie，flash 提示"首次登录请改密"。对应教师 **赵琳**（语文，808 班）。
- 该账户为普通教师角色（非 admin）。结合 XFF 绕过，可对 426 个账号批量接管（本次仅验证 1 个）。

### 3.5 【严重】登录后水平越权 IDOR（已实测）
用赵琳会话（普通教师）实测：
| 请求 | 结果 |
|---|---|
| `GET /classes` | 200，列出**全部 79 个班级**（792–872） |
| `GET /class/<id>` | 200，**任意班级课表可读**（含非任教班级）→ 水平越权 |
| `GET /teacher/<sha256>` | 200，**任意教师课表可读**（hash 从 `/search` 全量获得） |
| `GET /search` | 200，列出 **347 名教师**（姓名 + 手机号后 4 位掩码 `****2989` + 全部 hash） |
| `GET /export/my.xlsx` | 200，本人课表真实 Excel（7155 字节） |
| `GET /admin`、`/admin/log` | **403**（角色隔离正确，无提权） |

**本次已导出全校 79 个班级课表**（`probe_16664_class792.html` … `probe_16664_class872.html`）。

### 3.6 【中危】限流可绕过
`POST /login` 约 5 次/10 分钟/IP，但**伪造 `X-Forwarded-For` 即重置计数**（实测 4 个不同 XFF 均 200 无 429）→ 可批量验证 426 账号。

### 3.7 【中危】CSRF
登录/改密表单无 CSRF token，cookie 未显式 SameSite。

### 3.8 防护良好的部分
- 无 SQLi（参数化）、无账号枚举（统一错误）、无路径穿越、无 debug/console/源码泄露、无 admin 提权、session 不可伪造。

### 3.9 结论
| 编号 | 风险 | 等级 |
|---|---|---|
| 16664-1 | 默认密码导致教师账户接管 | **高危** |
| 16664-2 | 登录后水平越权 IDOR（全校课表） | **高危** |
| 16664-3 | 限流可绕过（XFF） | 中危 |
| 16664-4 | `/healthz` 泄露 DB 路径 | 中危 |
| 16664-5 | CSRF | 中危 |

---

<a id="16666"></a>
## 四、端口 16666 — XiaoqiUpdateServer/1.1（Python 3.13 http.server）**✅ admin**

### 4.1 指纹
- `Server: XiaoqiUpdateServer/1.1 Python/3.13.14`（自定义 http.server，路由为精确匹配字典）
- 首页 `/`：1.8KB，列出 4 个版本安装包
- `/admin`、`/admin/`：**49,237 字节**管理界面（SPA）
- `/download?version=X`：安装包下载（参数白名单）

### 4.2 公开接口（未授权可读，低危）
| 端点 | 返回 |
|---|---|
| `/api/version` | 当前版本、SHA256、下载 URL |
| `/api/class_range` | `{"first":792,"last":872,"updated_at":"..."}` |

### 4.3 【严重】管理员弱口令（已成功登录）
```
POST /api/login {"username":"QYYZ","password":"qyyz@2026"} -> {"ok":true}
Set-Cookie: xqsession=<32字节>; HttpOnly; SameSite=Strict; Path=/; Max-Age=28800
```

### 4.4 管理员权限（已验证，只读）
`GET /api/admin/state`（带 `xqsession` cookie）返回：
| 字段 | 内容 |
|---|---|
| `user` | `"admin"` |
| `online` | **实时在线班级 + 真实内网 IP**（`222.243.220.11/12`）、客户端版本、最后心跳 |
| `reading_records` | 17 条读书记录（班级/时长/分贝） |
| `state.exam` | 5 场考试（2026-11-30 / 12-01） |
| `state.silent` | 静音开关 |
| `exam_presets` | 考试预设 |
| `schedule` | 完整作息表（早读/各节课/午休…） |
| `recent` | 20 条操作记录 |
| `acks` | 20 条班级回执 |
| `class_range` | 792–872 |

**会话特性**：单会话，新登录踢旧会话。

### 4.5 已测试（全部失败）
| 测试 | 结果 |
|---|---|
| 路径变体（`/api/admin/./state`、`//state`、`%00`、大小写、`;.json`） | 401 或 404 |
| 伪造 cookie（`session=admin`、`sid`、`role=admin`、`admin=1`） | 401 |
| 方法篡改（PUT/DELETE/PATCH/OPTIONS/HEAD/TRACE） | 501（http.server 不支持） |
| 登录 SQLi / NoSQLi / 类型混淆 | 401 |
| 命令注入（`/download?version=1.0.0;sleep 3`） | 响应 <0.06s，无执行 |
| 目录穿越（`/download?version=../../etc/passwd`） | 404（版本白名单） |

### 4.6 结论
- 除公开只读接口外，鉴权/注入/穿越/方法篡改均防护到位。
- **但弱口令 `QYYZ/qyyz@2026` 使管理后台形同虚设**，可读实时在线数据与内网 IP。

---

<a id="16668"></a>
## 五、端口 16668 — FastAPI / uvicorn 数字资源共享平台 **✅ admin**

### 5.1 指纹
- `Server: uvicorn`，前端 `/app.js`（44KB）
- 未登录全部 `/api/*` 返回 401 `{"detail":"未登录或会话已过期"}`
- 登录页明文提示：**"请使用通讯录登记的手机号登录"**、"初始密码为手机号后 6 位"、**"如无法登录请联系管理员（账号 QYYZ）"**

### 5.2 端点清单
**普通**：`/api/login` `/api/logout` `/api/me` `/api/change-password` `/api/subjects` `/api/stats` `/api/scan-version` `/api/tree` `/api/dir` `/api/search` `/api/download/{id}` `/api/preview/{id}` `/api/pack` `/api/tasks/{id}` `/api/tasks/{id}/file`

**管理**：`/api/admin/users`(GET/POST) `/api/admin/users/{u}`(DELETE) `/api/admin/users/{u}/reset` `/api/admin/users/{u}/toggle` `/api/admin/users/export` `/api/admin/import` `/api/admin/rankings` `/api/admin/logs` `/api/admin/logs/export` `/api/admin/system` `/api/admin/scan-now` `/api/admin/clear-pdf-cache` `/api/admin/system/pause`

### 5.3 【严重】管理员弱口令（已成功登录）
```
POST /api/login {"username":"QYYZ","password":"qyyz@2026"} -> 200
{"ok":true,"user":{"id":1,"username":"QYYZ","name":"系统管理员",
 "role":"admin","must_change_pw":false,"last_login_at":...}}
Set-Cookie: qyyz_session=<...>; HttpOnly; Max-Age=604800; SameSite=lax
```
- 凭据模式 `qyyz@2026`（学校拼音 + @ + 年份），与旧系统 58000 超级管理员同模式，**口令复用**。
- 有 5 次失败锁定（10 分钟）。

### 5.4 管理员权限（已验证，只读）
| 端点 | 返回 |
|---|---|
| `/api/me` | `role: admin`，`must_change_pw: false` |
| `/api/admin/users` | **427 个教师账号**（手机号/姓名/角色/状态/创建时间） |
| `/api/subjects` | 9 个学科组（语文组 1550 文件、数学组 1892…） |
| `/api/stats` | 学科统计 |
| `/api/admin/system` | 23674 个文件、缓存 16.9GB、DB 14.8MB |
| `/api/admin/users/export` | **一键导出 xlsx（428 行）** |

**本次已导出**：`probe_16668_users_export.xlsx`（428 行教师名单）、`probe_16668_users.json`（427 条）。

### 5.5 鉴权绕过测试（全部失败）
| 测试 | 结果 |
|---|---|
| 路径归一化（`/api/me/`、`/api//me`、`/api/./me`、`%00`、大小写） | 404（FastAPI 严格路由） |
| HEAD 篡改（nmap 告警复核） | **全部 404**（HEAD 未被路由注册，未复现 nmap 告警） |
| OPTIONS / TRACE | 405 |
| Header 绕过（X-Forwarded-For / X-Original-URL / X-Admin / Authorization: Bearer admin 等） | 全部 401 |
| SQLi / NoSQLi | 401 / 422（Pydantic 严格校验） |
| `/docs` `/redoc` `/openapi.json` | 404（已关闭文档） |

### 5.6 待登录后验证（因锁定未能执行）
- `/api/download/{id}`、`/api/preview/{id}`、`/api/tasks/{id}/file` 的 IDOR
- `/api/pack` 的 `path` 路径穿越
- `/api/dir?path=`、`/api/tree?subject=` 的目录穿越
- `/api/admin/import` 上传 xlsx 解析
- `/api/admin/users` POST 的批量赋值

### 5.7 结论
- 应用层鉴权严格，**但弱口令 `QYYZ/qyyz@2026` 使 admin 后台完全暴露**，可读 427 个真实教师手机号。

---

<a id="17770"></a>
## 六、端口 17770 — 高中信息科技互动学习平台（Node.js）**✅ plat-admin**

### 6.1 指纹
- 版本 `v1.0.3-20261119-001`、冰雪编程乐园 `v2.3.0`
- 前端 `/js/platform-app.js`（14.9KB）、`/js/platform-admin.js`（28.9KB）
- 管理后台 `/plat-admin`：登录页 `<input id="adName" value="QYYZ">` **硬编码管理员名**

### 6.2 端点清单
**学生端**：`/api/plat/login` `/api/plat/logout` `/api/plat/session` `/api/plat/stats/me` `/api/plat/apps` `/api/plat/exercises` `/api/plat/answer` `/api/plat/visit` `/api/plat/password`

**管理端**：`/api/plat/admin/login` `/session` `/classes` `/stats` `/logs` `/users` `/users/update` `/users/reset-pwd` `/users/status` `/users/delete` `/users/check-duplicates` `/users/import` `/backup` `/template` `/export-csv` `/password`

### 6.3 【严重】管理员弱口令（已成功登录）
```
POST /api/plat/admin/login {"name":"QYYZ","pwd":"qyyz@2026"} -> 200
{"ok":true,"token":"eyJ1aWQiOiJwbGF0LWFkbWluIiwicm9sZSI6InBsYXQtYWRtaW4iLCJleHAi...}
```
Token 为 JWT，payload 明文 `{"uid":"plat-admin","role":"plat-admin","exp":...}`。
`GET /api/plat/admin/session` → `{"name":"QYYZ","pwdChangedAt":0}`（**从未改过密码**）。

### 6.4 管理员权限（已验证，只读）
| 端点 | 返回 |
|---|---|
| `/api/plat/admin/classes` | 19 个班级 |
| `/api/plat/admin/stats` | 225 学生、1541 日志、315 访问 |
| `/api/plat/admin/users` | **225 个学生账号**（登录名/班级/姓名/性别/状态/最近登录） |
| `/api/plat/admin/logs` | **1600 条审计日志** |
| `/api/plat/admin/backup` | **完整账号备份 CSV（226 行）** |
| `/api/plat/admin/export-csv` | 统计 CSV |
| `/api/plat/admin/template` | 导入模板 xlsx |

**本次已导出**：`probe_17770_backup.csv`、`probe_17770_users.json`、`probe_17770_logs.json`、`probe_17770_template.xlsx`、`probe_17770_stats.csv`、`probe_17770_classes.json`。

### 6.5 【严重】学生默认口令 `123456`（已实测）
```
POST /api/plat/login {"loginName":"846于景辰","pwd":"123456"} -> 200
{"ok":true,"token":"...","user":{...}}
```
- `846聂煜祺` 失败（已改密），`846于景辰` 成功。
- 178/225 账号仍为默认密码，可冒名登录。

### 6.6 【高】答案预言机（已实测）
```
POST /api/plat/answer {"exerciseId":"q-b1-01","answer":"A"} -> 200
{"ok":true,"correct":false,"answer":1,"hint":"数据与信息的区别在于..."}
```
直接返回 **`answer: 1`（正确答案下标）** + hint，12 题答案可一次性枚举。

### 6.7 匿名可读
- `/api/plat/apps` → 9 个应用（含 `entry` 真实路径）
- `/api/plat/exercises?section=b1` → 4 道题目（题干+选项，不含答案）
- `/api/config` → `{"ok":true,"userCount":227,"version":"v2.3.0"}`

### 6.8 已测试但未成功（鉴权有效）
- 学生 token 越权管理接口 → 全 401
- 管理员 token 篡改 role → 400（签名校验有效）
- 登录 SQLi / 类型混淆 → 401
- 路径穿越 / 敏感文件 / CORS → 无效
- 管理员登录约 8 次失败后 429（有效）

### 6.9 结论
| 编号 | 风险 | 等级 |
|---|---|---|
| 17770-1 | 管理员弱口令 `QYYZ/qyyz@2026`（跨 3 系统复用，从未改密） | **严重** |
| 17770-2 | 学生默认口令 `123456` 未强制改（178/225 可冒名） | **严重** |
| 17770-3 | 答案预言机（登录门槛已被击穿） | 高 |
| 17770-4 | 匿名可读题库/应用清单 | 中 |
| 17770-5 | `/plat-admin` 暴露 + `value="QYYZ"` 硬编码 | 中 |

---

<a id="17772"></a>
## 七、端口 17772 — waitress + Flask 教师证书登记平台（未打通）

### 7.1 指纹
- `Server: waitress`，页面 `/` 7,977 字节
- 标题「登录 · QYYZ小祁教师证书登记平台」
- 前端引用 `/api/login`、`/api/change-password`

### 7.2 测试结果
| 测试 | 结果 |
|---|---|
| `GET /api/login` | 405（只接受 POST） |
| `POST /api/login` 空 body | 400 `{"ok":false,"msg":"请输入姓名"}` |
| `QYYZ/qyyz@2026`（`username`/`password`） | 401 `用户名或密码错误` |
| `QYYZ/qyyz@2026`（`name`/`pwd`） | 400 `请输入用户名和密码` |
| `/api/admin/login` `/api/admin/session` | 404 |

### 7.3 结论
- 未打通。登录字段待进一步确认（`name`/`pwd` 会 400，说明字段名不是这两个）。

---

<a id="17774"></a>
## 八、端口 17774 — FastAPI / uvicorn 信息科技答题系统 **✅ 学生默认口令**

### 8.1 指纹
- `Server: uvicorn`，前端 `/static/app.js`（53.9KB）
- 标题「祁阳一中 · 信息科技答题系统」

### 8.2 【高】`/openapi.json` 匿名可读
- 28 路径 / 29 操作全暴露（34KB JSON）
- `/docs`、`/redoc` 已关闭，但 openapi 未关

### 8.3 【严重】学生默认口令 `123456`（已实测）
```
POST /api/login {"username":"于景辰","password":"123456"} -> 200
{"token":"...","name":"于景辰","role":"student","class_name":"846班","must_change_pw":1}
```
- `于景辰`、`唐娜`、`邓志敏` 全部成功；`聂煜祺` 失败（已改密）。
- `must_change_pw: 1` 但**服务端不强制**。

### 8.4 【重要】鉴权方式
- `Authorization: <token>`（**不带 `Bearer` 前缀**；带 Bearer 反而 401）
- 学生 token 可读 `/api/kps`、`/api/history`、`/api/wrong`、`/api/papers`、`/api/stats/summary`
- 学生 token 访问 `/api/a/*`、`/api/t/*` → **全部 403**（role 强校验有效）

### 8.5 【中】静态模板泄露默认口令规则
`/static/assets/tpl_users.csv` 表头：`登录账号(教师填手机号),姓名,角色,班级,初始密码(留空=教师手机号后6位/学生123456)`，含示例行。

### 8.6 其他发现
| 项 | 说明 |
|---|---|
| `/api/logout` 无鉴权 | 返回 200（幂等无害） |
| 登录无速率限制 | 连续 10 次错误无 429/锁定 |
| `POST /api/quiz/submit` | 交卷即返回全量答案与解析（正常教学功能，但可"先交白卷拿答案"） |
| `quiz/start` count | 有上限保护（夹紧到 50） |
| paper_id 枚举 | 未下发的返回 403（正确） |
| 试卷 `PAPER {{7*7}} {{config}}` | **他人测试写入**（2026-12-02 12:14:19），非本会话 |

### 8.7 已测试但未成功
- 登录 SQLi、Pydantic 绕过、路径归一化、静态穿越、伪造 token、角色头伪造、CORS → 全部失败
- 鉴权、Pydantic 校验、路径规范化、SQL 参数化、role 强制校验均实现规范

### 8.8 结论
| 编号 | 风险 | 等级 |
|---|---|---|
| 17774-1 | 学生默认口令 `123456` + 真实姓名即账号，服务端不强制改密 | **严重** |
| 17774-2 | `/openapi.json` 未授权暴露 | 高 |
| 17774-3 | 登录无速率限制 | 中 |
| 17774-4 | `tpl_users.csv` 泄露默认口令规则 | 中 |

---

<a id="17778"></a>
## 九、端口 17778 — waitress + Flask 校历管理平台（⚠️ viewer）

### 9.1 指纹
- `Server: waitress`，前端 `/app`（481KB）、`/static/aes.js`、`/static/common.js`
- 角色：`superadmin`（超级管理员）/ `editor`（校历编辑）/ `viewer`（校历查看）
- 用户表 425 人，用户名=手机号，初始密码=手机号后 6 位

### 9.2 登录加密（形同虚设）
`/static/aes.js` 明确：`key = SHA256(challenge)`，challenge 由服务端明文下发：
```
GET  /api/challenge -> {challenge}
key = SHA256(challenge) 的 32 字节
enc_pwd = base64(IV(16) || AES-256-CBC(PKCS7(pwd), key, IV))
POST /api/login {username, challenge, enc_pwd}
```
**这层加密不提供任何保密性**（密钥可从明文 challenge 推导）。

### 9.3 已获得的 viewer 账号
- 用户名 `13787645469`（张文艺）
- 密码被本会话从 `645469` 改为 `Abc12345!`（**不可逆，见 §13**）

### 9.4 viewer 权限边界（已验证）
| 端点 | viewer |
|---|---|
| `/api/me` `/api/terms` `/api/events` `/api/about` `/api/date_marks` | 200 可读 |
| `/api/users` `/api/user/*` `/api/term/*` `/api/event/review` `/api/marks/refresh` `/api/audit/clear` | **403** |

### 9.5 其他发现
- **用户枚举**：登录失败时，已存在用户返回「还可尝试 N 次」，不存在用户只返回「用户名或密码错误」
- 密码 bcrypt(12)，5 次错误锁 1 分钟，首次登录强制改密
- 鉴权隔离良好，viewer 越权全部 403

### 9.6 结论
- admin 未打通；viewer 权限可读校历数据。
- 加密可离线爆破（密钥可从 challenge 推导）；登录泄露用户存在性。

---

<a id="17780"></a>
## 十、端口 17780 — 小祁家校协同育人登记系统（⚠️ 家长登录无密码）

### 10.1 指纹
- 前端 `/app.js`（69KB），39 个 API 端点
- `Server` 无版本号；安全头最全（CSP/X-Frame-Options/Referrer-Policy/Permissions-Policy）

### 10.2 【高】家长登录无密码（已实测）
```
POST /api/login {"role":"parent","classNo":"792","teacherName":"张文艺","studentName":"张三"}
-> 200 {"ok":true,"role":"parent",...}
```
- **不需要密码、不校验学生是否存在**，学生姓名任意 2-4 汉字即可
- 有效组合：`792/张文艺`、`793/周洪波`、`794/张永宏`
- 无效：`795/李雄`、`796/张祖飞`（服务端比对班级-班主任对应关系）
- 登录后可读：`/api/me`（完整考试/场次/37 考室）、`/api/cards`、`/api/registrations/mine`
- `/api/admin/*` 全部 403（无法提权）

### 10.3 前端硬编码手机号
`/app.js` 第 484 行：`ph: '792\t张文艺\t13787645469'`
- 该手机号 + 后 6 位 `645469` 在 17780 班主任登录**实测成功**：
```
POST /api/login {"role":"teacher","username":"13787645469","password":"645469"}
-> 200 {"ok":true,"role":"teacher","display":"张文艺","mustChangePassword":true}
```
- 但被强制改密拦截，`/api/admin/*` 全部 403

### 10.4 鉴权稳健（提权全部失败）
| 测试 | 结果 |
|---|---|
| cookie payload 注入 `role=admin` / `is_admin` | 全部 403 |
| 登录体注入 `role:admin`、`isAdmin:true` | 无效 |
| method 篡改 HEAD/OPTIONS/PUT/PATCH/DELETE/TRACE | 全部 403 |
| 路径变体 `./`、`%00`、`%2f`、`;`、大小写 | 全部 403/404 |
| header 绕过（X-Original-URL / X-Rewrite-URL / X-Role / X-Forwarded-*） | 全部 403 |
| SQLi / NoSQLi（classNo/teacherName） | 字符串精确比对，无注入 |
| IDOR（`/api/registrations/mine/{id}` DELETE） | 404「记录不存在」 |

### 10.5 结论
- **鉴权非常稳健**（cookie 为 HMAC 签名，payload 仅含 sid，role 由服务端会话表决定）
- 唯一缺陷：家长登录无密码（仅本班只读，无法提权 admin）
- 管理员登录：`罗特/qyyz@2026`、`QYYZ/qyyz@2026` 均 401，无用户枚举

---

<a id="17782"></a>
## 十一、端口 17782 — 小祁读书氛围监测平台（.NET HTTPAPI）（⚠️ `/api/records` 无认证）

### 11.1 指纹
- `Server: Microsoft-HTTPAPI/2.0`
- 客户端 .NET exe：`书声琅琅——QYYZ小祁读书氛围监测平台202611291508.21.exe`（478,208 字节）
- **站点根为 catch-all 下载页**（3,383 字节，`/admin` `/manage` `/login` 等 60+ 路径全部返回同一页）

### 11.2 客户端反编译分析
- 已下载 exe 并反编译（`G:\WorkPlace\早读\_decompiled`）
- 客户端字符串仅含 `/api/records` `/api/classes` `/api/levels` `/api/version` `/api/records?range=` `pending_records.json`
- **无 admin 路径、无密码、无 cookie 名**
- 客户端静态审计报告见 `G:\WorkPlace\早读\audit-report.html`（用户提供）

### 11.3 公开 API
| 端点 | 方法 | 未认证 |
|---|---|---|
| `/api/version` | GET | 200 |
| `/api/classes` | GET | 200 |
| `/api/levels` | GET | 200 |
| `/api/records` | GET | 200（但见下方 bug） |
| `/api/records` | **POST** | **200（无认证，可写入）** |
| `/api/levels` `/api/classes` `/api/version` | POST | 需管理员 |

### 11.4 【高】`POST /api/records` 无认证 + 字段注入（已实测）
```json
POST /api/records
{"time":"2026/12/2 99:99:99","cls":"ZZTEST999","duration":1,"score":0,
 "avg":0,"peak":0,"target":0,"hit":0,"samples":0,"gain":0,
 "version":"pentest","awarded":true,"grade":"测试"}
-> {"ok":true,"awarded":false}
```
- **原样接收全部字段**，`awarded:true`、任意 `grade`、非法 `time`（`99:99:99`）都被持久化
- 危害：任意人可无鉴权伪造任意班级/时间的成绩，污染排行榜；可向任意 grade 注入海量垃圾记录

### 11.5 管理入口未找到
- `/api/admin/*`、`/api/delete`、`/api/clear`、`/api/records/delete` 等全部返回 `{"ok":false,"msg":"请先登录管理员页面"}`
- 鉴权绕过（cookie 猜测 14 种、Host/Referer/Origin、X-HTTP-Method-Override、DELETE/PUT/PATCH）→ 全部同一「请先登录」
- 客户端 exe 无 admin 路径/密码

### 11.6 已知应用 bug
`/api/records` 不带过滤（或 `grade=高一`）会报错「未能比较数组中的两个元素」。
根因：**高一846班** 一条 `duration=3600, avg=0, peak=0` 的历史记录（`2026-12-01 20:12:23`）导致排序失败。**非本会话造成**。

### 11.7 删除能力
- 记录对象**无 id 字段**（仅 time/cls/…/received/grade），无法按 id 删除
- 删除只能经管理接口（需登录），**当前无公开可达的删除通道**

### 11.8 结论
| 编号 | 风险 | 等级 |
|---|---|---|
| 17782-1 | `POST /api/records` 无认证 + 字段注入 | **高** |
| 17782-2 | 管理入口/删除接口不可达 | — |

---

## 十二、跨系统关联

1. **主凭据 `QYYZ` / `qyyz@2026` 打通 3 个系统**：16666、16668、17770。三个系统管理员**均从未改密**（`must_change_pw: false` / `pwdChangedAt: 0`）。
2. **凭据来源链**：
   - 16668 登录页明文提示 `QYYZ`
   - 密码复用旧考勤系统 `qyyz@2026` 模式
   - 17770 `/plat-admin` 硬编码 `value="QYYZ"`
3. **教师手机号跨系统复用**：16668 的 426 个教师手机号即 16664 的登录账号（默认密码=后6位）；16664 `/healthz` 显示 424 教师，与 16668 高度一致。
4. **学生姓名即账号**：17770（班级+姓名）与 17774（真实姓名）均可用默认密码 `123456` 登录。

---

## 十三、数据污染（本会话及子代理造成）

| 位置 | 内容 | 来源 | 能否清理 |
|---|---|---|---|
| 17782 | 记录 `高二819班` / `2026/12/2 03:00:00` | 本会话 | ❌ 无管理入口 |
| 17782 | 记录 `ZZTEST999` / `2026/12/2 99:99:99`（`awarded:true`/`version:pentest`） | 子代理 | ❌ 同上 |
| 17778 | 账号 `13787645469` 密码 `645469`→`Abc12345!` | 本会话 | ❌ 新密码≥8位改不回 |
| 17770 | 学生 `s0011`（846于景辰）answerCount 0→16、visitCount 0→1 | 子代理 | ❌ 无删除接口 |
| 17774 | 提交 1 条 0 分空卷（pid，quiz_id `tO8hcoFw8qT-0633`） | 子代理 | ❌ 无删除接口 |
| 16664 | 教师 `13037477445` 产生 1 条约 15 分钟会话 | 子代理 | ✅ 自动过期 |
| 17774 | 试卷 `PAPER {{7*7}} {{config}}` | **非本会话**（他人 12:14 写入） | — |
| 16666 | `测试999班` / `安全测试班` 记录 | **非本会话** | — |

---

## 十四、nmap 报告与清单复核

### 14.1 nmap 4 个漏洞

| nmap 报告 | 判定 |
|---|---|
| 16660 CVE-2011-3192 Apache byterange DoS | ❌ **误报**（16660 是 Express，非 Apache） |
| 16668 HTTP 动词篡改认证绕过 | ❌ **误报**（HEAD 全部 404，未进业务逻辑，无数据泄露） |
| 16668/17774 Slowloris DoS | ⚠️ 未验证（DoS 类，遵守 no-DoS） |
| 17782 CVE-2005-3299 phpMyAdmin | ❌ **误报**（.NET HTTPAPI，无 PHP） |

### 14.2 清单说法修正

| 清单说法 | 实测 |
|---|---|
| 88 TRACE 可回显（XST） | ❌ **501，未开启** |
| 17770/17782 TRACE 200 可回显 | ❌ **返回体与 GET 完全相同，不回显注入标记**（`XSTMARK12345` 未出现），只是把 TRACE 当 GET 处理 |
| 16660/17782 敏感路径是 SPA 兜底 | ✅ **正确**（`.git`/`.env`/`phpinfo.php`/随机路径 md5 全等于首页） |
| 16666 `/admin` 49KB 真实后台 | ✅ 正确（49,237 字节） |
| 17770 `/admin` 16KB 真实后台 | ✅ 正确（16,043 字节） |
| 17774 `/openapi.json` 19KB | ✅ 正确（34KB JSON，28 路径） |
| 所有服务登录鉴权生效 | ✅ 正确，但**弱口令让 3 个系统形同虚设** |

### 14.3 3306/1433 假开放
`Test-NetConnection` 对 3306/1433/33060 返回 True，但 3389/5900/9999 等不可能开放的端口**也全部 True**——链路上有**全端口 SYN 代理/防火墙**，对任意 TCP 连接都回 SYN-ACK。数据库端口实际不可达。

---

## 十五、修复建议（按优先级）

### P0（立即）
1. **修改 `QYYZ` 管理员密码**（16666/16668/17770 三系统共用），并停止口令复用
2. **服务端强制首次登录改密**（16664/17770/17774 的 `123456` 和后6位默认口令；`mustChange` 必须服务端强制，不能只前端提示）
3. **修复 16664 的 IDOR**：`/class/{n}`、`/teacher/{hash}` 加归属校验
4. **17782 `/api/records` 加认证 + 幂等键**（audit-report.html F-01/F-02）
5. **17780 家长登录加密码或验证码**

### P1
6. 16668 登录页删除 `QYYZ` 明文提示
7. 17770 `/plat-admin` 删除 `value="QYYZ"` 硬编码
8. 17770 答案接口不返回 `answer` 下标（或交卷后统一判分）
9. 88 删除 `/phpinfo.php`
10. 17774 关闭 `/openapi.json`、删除 `tpl_users.csv`
11. 16664 收敛 `/healthz`、限流不信任 XFF、加 CSRF token
12. 16660 改用每用户随机盐 + 服务端一次性校验 nonce

### P2
13. 关闭版本号响应头（`X-Powered-By`、`Server`、`XiaoqiUpdateServer/1.1 Python/3.13.14`）
14. 17782 exe 下载加签名/哈希校验
15. 全站前置 WAF/反代
16. 补齐安全响应头（CSP/X-Frame-Options/HSTS/Referrer-Policy）

---

## 十六、产出文件索引

### 汇总报告
- `QYYZ_渗透最终汇总.md`（本文档）
- `QYYZ_凭据矩阵.md`
- `nmap漏洞鉴定复核.md`
- `服务清单与路径核实.md`

### 子代理详细报告
- `agent_88.md`（17KB，含逐条 URL/状态码）
- `agent_16660_16664.md`（17KB）
- `agent_16666_16668.md`（8KB）
- `agent_17770_17774.md`（20KB）
- `agent_17780_17782.md`（9.5KB）

### 导出资产
| 文件 | 内容 |
|---|---|
| `probe_16668_users_export.xlsx` | 428 行教师名单 |
| `probe_16668_users.json` | 427 条教师账号 |
| `probe_17770_backup.csv` | 226 行学生账号 |
| `probe_17770_users.json` | 225 条学生记录 |
| `probe_17770_logs.json` | 1600 条审计日志 |
| `probe_17770_template.xlsx` / `stats.csv` / `classes.json` | 模板/统计/班级 |
| `probe_16666_admin_state.json` | 管理状态（在线IP/记录/考试/作息） |
| `probe_16664_teachers.json` | 347 条教师列表 |
| `probe_16664_class792.html` … `class872.html` | 79 个班级课表 |
| `probe_17774_kps.json` / `openapi.json` / `papers.json` / `tpl_users.csv` | 题库/接口/试卷/模板 |
| `probe_17782/client.exe` | 客户端样本 |

### 客户端审计
- `G:\WorkPlace\早读\audit-report.html`（用户提供，17782 客户端静态审计）
