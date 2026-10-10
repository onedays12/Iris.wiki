# TeamServer 指南

TeamServer 是 Iris 的服务端枢纽。操作员的 REST/WS API 和 Beacon 的 external 监听器都由它承载，任务队列、payload 生成、持久化、审计、通知也都在这个进程里。**源码未公开，以发布包形式分发**，所以本章只讲怎么运行、怎么配置，以及它对外呈现的行为。

## 安装与运行

TeamServer 随发布包提供，解压即用。目录里应该有 `TeamServer.exe`、`config.example.yaml` 和 `static/` 模板目录。

版本号可以看健康检查端点 `GET /api/v1/healthz` 的返回。

所有相对路径（config.yaml、c2profile/、static/）都按进程工作目录解析，所以要在发布包目录里启动。

启动时碰这些资源：

| 资源 | 说明 |
|---|---|
| `config.yaml` | 主配置 |
| `teamserver.db` | SQLite（WAL 模式），存会话、监听器、任务和审计记录。如果没有这个文件，则server会在启动时自动生成 |
| `logs/zap.log` | JSON 日志，自动轮转。如果没有这个文件，则server会在启动时自动生成 |
| `static/server.crt|key` | API HTTPS 证书（必填） |
| `static/beacon_templates/` | payload 模板（`C-Beacon` 16 个、`C-Beacon-Obf` 8 个、`Go-Beacon`） |
| `static/stager_templates/` | stager 模板 |
| `static/upload|download|screenshot|stages|listeners/` | 运行时产物目录 |

## config.yaml 字段参考

| 字段 | 默认/示例 | 说明 |
|---|---|---|
| `TeamServer.host` / `port` | `0.0.0.0` / `8080` | API 监听地址与端口（强制 HTTPS） |
| `TeamServer.endpoint` | `/api` | API 根路径 |
| `TeamServer.password` | 必填 | 统一登录密码（所有操作员共用，用户名只是会话别名） |
| `TeamServer.jwt_secret` | 必填 | JWT HS256 密钥，**≥32 字节否则启动失败** |
| `TeamServer.access_token_live_hours` | 12 | access token 有效期，单位小时 |
| `TeamServer.allowed_origins` | `["*"]` | WebSocket Origin 白名单（`*` 与空值均合法，不做环境相关校验） |
| `TeamServer.cert` / `key` | `static/server.crt/key` | API 证书与私钥 |
| `TeamServer.Env` | `debug` | 取值 `debug`/`release`；`release` 时 Gin 进入 ReleaseMode（不影响 Origin 校验） |
| `ServerResponse.status/headers/pagepath` | `404` / `Server: OneServer...` / 空 | API 的 404 伪装响应 |
| `Tunnel.max_total_channels` 等 | 64 / 64 / 32 | 隧道 channel 全局与单 Beacon 上限 |
| `Tunnel.batch_max_bytes` | 2MB | 单次心跳下发的字节预算 |
| `Tunnel.idle_channel_timeout_secs` | 120 | channel 空闲自动回收，单位秒 |
| `zap.*` | info / 200MB×30 | 日志级别与轮转 |
| `task.pending_recovery_ttl_seconds` | 300 | 重启后 pending 任务恢复窗口（秒），超期标 expired |
| `task.recover_tunnel_tasks` | false | 隧道类任务是否随重启恢复 |
| `database.path` | `teamserver.db` | SQLite 路径 |
| `dingtalk.*` | disabled | 钉钉机器人上线通知（webhook + secret/keyword） |
| `observability.metrics_enabled/addr` | false / `127.0.0.1:6060` | expvar 指标端口 |

## 对操作员的 API

REST 前缀 `/api/v1`。除了 `/login` 和 `/connect`，全部要 JWT Bearer。给写自动化脚本的人做参考：

| 资源 | 端点（节选） |
|---|---|
| 认证 | `POST /login`、`POST /logout`、`GET /connect?token=<jwt>`（WebSocket 升级）、`GET /healthz` |
| Beacon | `POST /beacon/command`、`GET /beacon/list`、`POST /beacon/remove(_batch)`、`POST /beacon/note`、`POST /beacon/group`、`POST /beacon/:id/preview` |
| 监听器 | `POST /listener/create|remove|pause|resume|edit`、`GET /listener/list` |
| Payload | `POST /payload/generate`、`POST /payload/shellcode` |
| 文件 | `POST /files/uploads`（multipart ≤100MB）、`GET /files/downloads`、`GET /files/downloads/:id`、`GET /transfers/active` |
| 截图 | `GET /screenshot/list|preview|download`、`DELETE /screenshot` |
| 隧道 | `POST /tunnels`、`GET /tunnels`、`POST /tunnels/:id/pause|resume|stop`、`PATCH /tunnels/:id`、`DELETE /tunnels/:id`、`GET /tunnels/:id/channels` |
| 浏览/预览 | `POST /explorer/files`、`GET /preview/:id` |
| 审计 | `GET /audit/list`（分页 `page`/`page_size`，默认 1/20、上限 100；返回倒序列表 + `total` + `has_more`） |

认证模型是 Cobalt Strike 风格：一个全局密码大家共用，用户名是自定义的会话别名（不超过 32 字节，全局唯一，被占用的名字不能再登录，再登返回 409）。JWT 用 HS256，带 `username` 和 `jti`，支持吊销黑名单。会话恢复分两种情况：

- **平时断线**（服务端没重启）：有 60 秒宽限期，期内同样的 token 重连直接恢复原会话；超时才释放用户名并吊销 token。
- **服务端重启后**：内存会话表清空，持有效 JWT 的客户端首次连接会自动恢复会话（落审计 `session_restored`），不用重新登录。副作用是已登出但未过期的 token 也会复活，见[可靠性行为](#可靠性行为)一节的警告。

实时事件走 WebSocket，单独一节：见[WebSocket 事件](#websocket-事件)。

## WebSocket 事件

连接入口是 `GET /api/v1/connect?token=<jwt>`（全 API 唯一允许 query token 的端点），升级后服务端以 `{type, data}` 信封持续推送。事件按主题分四组：

| 分组 | 事件 | 触发时机 |
|---|---|---|
| Beacon 生命周期 | `BEACON_REGISTERED` | 新会话上线（含删除后复活重新上线） |
| | `BEACON_TICK` | 心跳到达，高频，携带 last_seen 等增量 |
| | `BEACON_META` | 备注、分组等元数据变更 |
| | `BEACON_REMOVED` | 会话被删除 |
| 命令结果 | `COMMAND_EVENT` | 统一的命令结果信封，字段含 Phase、Status、ResultType、CommandID、TaskID、BeaconID、Client、Time、Data、Error |
| 监听器与用户 | `LISTENER_STATE_CHANGED` | 监听器启动、暂停、恢复、停止、出错 |
| | `USER_ONLINE` | 操作员上线 |
| 隧道 | `TUNNEL_*` | 全生命周期：`STARTED/PAUSED/RESUMED/STOPPED/CLEARED`、`CHANNEL_OPEN/CLOSE/RECYCLED`、`UPDATED/ACK`；`STATS` 每 2 秒广播一次各通道字节数 |

客户端怎么消费：

- **事件流页**：客户端左侧导航的"事件流"页只展示重要事件；`BEACON_TICK`、Tunnel 的 channel 级事件（开/关/回收、每 2 秒的 STATS）这类高频静默事件不进面板，避免刷屏，页面内存里最多留 80 条。
- **命令结果结构化分发**：`COMMAND_EVENT` 按 `ResultType` 查注册表分发（`PS_LIST`、`NET_INFO`、`NETSTAT`、`DOWNLOAD`、`UPLOAD`、`POSTEX_OUTPUT`、`TEXT` 等），进程列表、网络信息这些有专属表格渲染，未识别的按纯文本回显到控制台。
- **自动化消费**：MCP 的 `list_recent_events` / `wait_for_event` 消费同一条事件流（5000 条环形缓冲），支持按 since_seq、type_prefix、beacon_id、command_id 过滤——脚本和 LLM Agent 下发命令后靠它等结果。

连接本身有 ping/pong 存活探测（客户端 30s ping / 75s pong），探测失败判定断线，进入重连流程。

## 数据存放

会话、监听器、任务、操作员记录和审计流水存在 `teamserver.db`（SQLite）里。文件类产物不进数据库：下载落 `static/download`（分块 `.partial` 加 SHA-256 校验），截图落 `static/screenshot`（JPEG 加 JSON 元数据），上传暂存 `static/upload`，stage 落 `static/stages`。

## 可靠性行为

几个对使用有影响的行为。

高频心跳不会频繁写盘：只是时间戳变化的心跳由服务端合并后批量落库；监听器、IP 这类结构性变化才立即写。

重启不丢状态。会话（含备注、分组）、监听器、任务、审计记录都在 SQLite 里，重启时逐项恢复，启动日志会打印每一项的统计（recovered/skipped/total）：

- **Beacon 运行态**：按数据库记录重建，软删除的跳过（保持删除态，除非再次心跳复活并广播 REGISTERED）；恢复阶段漏掉的，下次心跳会自动补建运行态。
- **操作员**：加载历史用户名记录。**运行中的 WebSocket 会话不恢复**，重启瞬间在线的操作员都会断开。
- **监听器**：按数据库记录重新拉起。
- **遗留任务**：没执行完的 pending 任务有恢复窗口（`task.pending_recovery_ttl_seconds`，默认 300 秒），窗口内继续下发，超期标 expired，防止旧命令打到已经离开的目标上。隧道类任务默认不恢复（`task.recover_tunnel_tasks` 可开）。

> ⚠️ 重启有一个安全副作用要知道：**token 吊销黑名单在内存里，重启即清空**。已登出但尚未过期的 JWT，重启后会重新可用，直到自然过期（默认 12 小时）。这类隐式恢复会打 WARN 日志（"Session restored from valid JWT without login"）并落审计 `session_restored`，运维可以据此排查。同样地，仍有效的 JWT 在重启后首次连接会自动恢复会话、不用重新登录，这是刻意的兼容语义。

internal Beacon 的命令由服务端自动逐跳打包转发（CASCADE_ROUTE 机制，最多 16 跳防环），操作员不用关心中间链路。

## 可观测性

- `GET /api/v1/healthz`：版本、uptime、DB 状态、在线操作员数。
- 结构化日志：启动过程打印版本与逐项恢复统计（recovered/skipped/total）；所有 API 请求有访问日志（方法、路径、状态码、来源 IP、UA、耗时），敏感 query 参数会脱敏。
- expvar 指标（默认 `127.0.0.1:6060/debug/vars`）：心跳计数、任务计数、WS 丢帧、通知计数等。

> ⚠️ 6060 指标端口是**独立的裸 HTTP 服务，没有任何鉴权**（JWT 只保护 `/api/v1`）。它的安全边界靠两条配置：`observability.metrics_enabled` 默认关闭，`metrics_addr` 默认只绑回环。部署时保持关闭，需要观测时临时开、用完关，**不要绑到非回环地址**；要持续监控就走 SSH 隧道或反代加访问控制。端口暴露的是运营元数据（Beacon 数、监听器数、任务计数、`cmdline`），对侦察者有价值。
- 审计：登录、命令下发、监听器与隧道管理、预览这些敏感操作都有流水，`GET /api/v1/audit/list` 可分页查询（详情 Detail 已反序列化为 JSON）。客户端"运维"页上半看健康、下半看这份流水。
- 钉钉上线通知：区分新上线和复活上线，支持加签和关键词两种安全模式。

## 已知边界

- DNS / mTLS / ICMP 监听器**只是骨架**，创建会返回 not implemented。
- TCP stager 没实现（staged 只走 HTTP）。
- 服务端没有独立的"离线"状态机，离线判定由客户端按 `last_seen` 加 sleep/jitter 展示。

> 源码未公开，Bug 和需求请通过内部渠道反馈给维护者。
