# Iris

**Iris 是一套自研的 C2 框架，面向已获授权的攻防模拟与红队行动。** 它由三部分组成：Go 写的服务端（TeamServer）、Wails 桌面客户端（Client）、C 语言 implant（Beacon）。设计上反复权衡的是三件事：通信能不能按需定制，执行能不能扩展，团队协作够不够工程化。

> **合法使用声明（Disclaimer）**
>
> Iris 是开源风格的内部项目，**只用于已获明确授权的安全评估、红队演练与研究目的**。动手之前，确认目标环境有书面授权，并遵守当地法律法规。滥用造成的后果，作者概不负责。

---

## 组件划分

| 组件 | 语言 / 技术栈 | 角色 |
|---|---|---|
| **TeamServer** | Go（源码未公开，随发布包分发） | 服务端枢纽：Beacon 接入、任务队列、监听器生命周期、payload 生成、审计与通知 |
| **Client** | Wails v3（Go + Vue 3 / Pinia / Vite） | 操作员 GUI：控制台、监听器与 payload 管理、文件浏览器、隧道、插件、内嵌 MCP 自动化接口 |
| **Beacon** | C17，静态 MT 运行库，Win32 仅链接 `kernel32.lib` | implant：异步心跳、任务执行、P2P 级联、BOF / PostEx / Sleepmask 三类扩展入口 |

## 特性总览

**通信与流量**

- **external 传输**有 HTTP/HTTPS 和原生 TCP（可套 TLS）两种；**internal（P2P）传输**有 SMB 命名管道和 TCP bind。DNS、mTLS、ICMP 只有骨架，还在规划中。
- **C2 Profile** 是一份 YAML，Beacon 怎么通信由它说了算：URI、User-Agent、Host 头、伪装响应头，心跳藏在 Cookie、body 还是 query，用什么编码，全都能配。
- 默认配置下，心跳元数据伪装成 `Cookie: SESSIONID=` / `JSESSION=`，响应头伪装成 nginx，API 和 Listener 还有双层 **404 伪装页**。
- 加密用 **AES-256-GCM**，密钥靠 **HKDF**（HMAC-SHA256）分层派生：根密钥保护心跳和配置，会话密钥保护任务和结果。

**执行与 OPSEC**

- payload 有 **16 种模板产物**（x86/x64），涵盖 exe、反射加载 DLL、级联子 Beacon。DLL 自带 `RELoader`；生成 payload 时，TeamServer 把监听器配置加密 patch 进模板里的 **TSCF 占位区**，产物内不留明文 C2 信息。
- 扩展执行有两层：**BOF** 加载 COFF 在 Beacon 进程内跑短任务，跑完清理内存，API 兼容 Cobalt Strike SDK 语义，现成 BOF 基本不用改就能用；**PostEx** 把反射 DLL 注入独立宿主进程跑长任务，命名管道回传结构化帧（文本、错误、进度、工件），带 watchdog 和协作式取消。
- **API 全部动态解析**：PEB 遍历加哈希解析，winhttp、ws2_32、bcrypt 这些敏感库不出现在 IAT 里，注入用的 `Nt*` API 同样不走静态导入。
- **睡眠混淆**：睡眠窗口内按段加密内存。内置掩码器掩非代码页（字符串、密钥、配置所在），加载 Sleepmask COFF 模块（Zilean / Ekko / Gargle）可以掩**整个映像**——模块跑在映像外的私有内存里，不用给执行链让路。
- **内存卫生**：全部分配走**私有堆**，睡眠窗口连堆残留一起掩掉（ABI v4 会把堆区间下发给掩码器）；BOF 跑完立即擦除自身内存；退出时把会话密钥和根密钥从内存里抹掉。
- **Beacon Gate**：BOF 的敏感 API 调用（VirtualAlloc、WriteProcessMemory、SetThreadContext 这类）交给 Sleepmask 模块在**合成帧假栈**上代执行；migrate、PostEx 注入路径的远程内存操作也走同一 Gate，真实调用栈不暴露。掩码窗口期间的 Gate 调用排队等窗口结束。
- **间接 syscall**：宿主解析 SSN（recycled gate → halos gate → 兜底链）下发给 Sleepmask 模块，syscall 由模块在 Gate 代执行时发射，跳板从 ntdll 的 `syscall;ret` gadget 池随机选取。控制台敲 `syscall on|off` 随时切换。
- **PPID 欺骗**统一作用于 shell、PostEx、migrate 的进程创建。假父进程可以指定：C2 Profile 里预设（默认 `explorer.exe`），运行中用 `spawn_ppid` 命令随时改。
- **子进程一律无窗口创建**（CREATE_NO_WINDOW）：shell、powershell、migrate 宿主、PostEx 宿主都不弹控制台，输出走管道回收。
- **产物特征干净**：静态 MT 运行库、无 manifest、无异常处理，只链 `kernel32.lib`；调试日志连格式字符串一起编译剔除，`dumpbin /imports` 里看不到敏感导入。
- **设计上有明确不做的事**：不 patch ETW、不做模块践踏，保持行为可控稳定。规避强度靠运行时开关组合（syscall、sleepmask、spawn_ppid）按目标环境调整，不用重发 payload。

**协作与工程化**

- **多操作员**用统一密码加自定义用户名（Cobalt Strike 风格），JWT 认证，WebSocket 推实时事件，审计记录存 SQLite。
- **写盘很省**：高频心跳合并落库，只有监听器、IP 这类结构性变化才立即写库。
- **任务跟着心跳响应捎带下发**，有单次心跳的**字节预算**（默认 2MB），小命令优先、大块数据分批带，避免响应过大被云函数、API 网关这类中间层拒掉。
- **断连能对上账**：文件传输进度每 5 秒和 TeamServer 对一次账，30 秒无进度才标记失效，进度只增不减；下载分块写 `.partial` 断点续传，完成后做 SHA-256 校验。客户端断线重连，传输面板显示的进度不会错乱。
- **重启不丢状态**：会话（含备注、分组）、监听器、任务、审计都在 SQLite 里。TeamServer 重启后监听器自动拉起；没执行完的 pending 任务有 5 分钟恢复窗口，超期标 expired；Beacon 下次心跳自动重新登记，之前删掉的 Beacon 如果又活过来，也会自动恢复并广播上线。
- **文件传输分块**进行，支持**断点续传**和 SHA-256 校验。截图、**远程文件预览**（2MB 以内，GBK 转 UTF-8）都有。
- **插件系统**把 BOF、PostEx 动作封装成带表单的 GUI 面板，schema v3：capabilities 白名单限权（可省，加载期按命令号推导），工件不再做 SHA-256 校验。
- 客户端内嵌一个只监听回环地址的 **MCP Server**，提供 23 个工具，LLM Agent 可以直接驱动日常操作。

## 一图看懂

```
                 ┌────────────────────────────┐
   REST + WS     │         TeamServer          │
 ┌──────────────►│  (API :8080, TLS)           │
 │               │  Listener Manager           │
 │  ┌────────────┤  Beacon Manager / 任务队列   │
 │  │            │  Payload Stage / TSCF patch │◄──── SQLite teamserver.db
 │  │            │  Tunnel Manager / 审计       │      static/  (payload, 下载,
 │  │            └─────────┬───────────────────┘       截图, stages ...)
 │  │                      │ ① HTTP(S)/TCP Listener（external）
 │  │                      ▼
 │  │            ┌─────────────────────┐   SMB 管道 \pipe\beacon_internal
 │  │            │  Beacon A (gateway)  │═══════════╗  (link)
 │  │            │  HTTP 心跳 + outbox  │           ▼
 │  │            └─────────┬───────────┘   ┌───────────────┐
 │  │                      │ ② TCP bind    │  Beacon C (SMB child)
 │  │                      │   (connect)   │  内网主机，流量不出网
 │  │                      ▼               └───────────────┘
 │  │            ┌─────────────────────┐
 │  └───────────►│  Beacon B (TCP child)│
 │               └─────────────────────┘
 │
 ┌─────────────────────────────┐
 │  Wails Client（操作员 GUI）  │──► 内嵌 MCP Server (127.0.0.1:9333)
 │  控制台 / 浏览器 / 隧道 /插件 │      供自动化 Agent 调用
 └─────────────────────────────┘
```

①② 都是 Beacon 主动发起的连接。internal Beacon 不直接连 TeamServer，任务和结果由父级（gateway）代为转发，这套机制叫 Cascade。

## 下一步

- 第一次上手 → [[快速开始]]
- 想理解整体设计 → [[架构总览]]
- 想查某条命令 → [[命令参考]]
- 想开发 BOF / Sleepmask 模块 → [[BOF 开发指南]] · [[Sleepmask 模块开发指南]]
