# 架构总览

Iris 拆成 TeamServer、Client、Beacon 三个独立构建的组件，组件之间靠定义清楚的协议通信。这篇讲清楚每部分内部长什么样、边界在哪，以及一条命令怎么从 GUI 一路走到目标主机。

## 组件拓扑

```
┌──────────────┐   REST (/api/v1, HTTPS)   ┌──────────────────────┐
│ Wails Client │──────────────────────────►│      TeamServer       │
│  (操作员 GUI) │◄──────────────────────────│  Listener Manager     │
└──────┬───────┘  WebSocket (/api/v1/connect) ──── Beacon Manager    │
       │ 23 个 MCP 工具 (127.0.0.1:9333)        Tunnel Manager        │
       ▼                                        Stage (payload 生成) │
┌──────────────┐                         └──────────┬───────────┘
│ LLM Agent    │                                    │
└──────────────┘              ┌─────────────────────┼──────────────────┐
                              │ external Listener   │                  │
                              │  HTTP(S) :port      │  TCP (帧) :port  │
                              └──────────┬──────────┴────────┬─────────┘
                                         ▲ 心跳轮询           ▲ 主动回连
                              ┌──────────┴─────────┐  ┌──────┴────────┐
                              │  Beacon (gateway)  │  │  Beacon (ext) │
                              └──────────┬─────────┘  └───────────────┘
                              SMB pipe │ link       TCP │ connect
                              ┌────────▼─────────┐  ┌──▼────────────┐
                              │ Beacon (SMB child)│  │ Beacon (child)│
                              └──────────────────┘  └───────────────┘
```

有三条边界值得单独说。

第一条是 Client 到 TeamServer。操作员走 REST 做登录、管理和下发命令，实时事件（`COMMAND_EVENT`、`BEACON_REGISTERED`、Tunnel 事件这些）走 WebSocket 推过来。整条链路强制 HTTPS。

第二条是 Beacon 到 TeamServer。Beacon 主动发起连接：HTTP 传输是异步心跳轮询，TCP 传输是长连接帧。载荷先过 AES-GCM 加密，外面再套一层 C2 Profile 定义的流量伪装。

第三条是 Beacon 到 Beacon，也就是 Cascade。子 Beacon 用 SMB 命名管道或者 TCP bind/connect 接到父 Beacon 上，父 Beacon 充当 gateway，替子 Beacon 转发任务和结果。

## TeamServer 内部结构

TeamServer 源码未公开，以发布包形式分发。这里只讲使用者能观察到的一面。

它是一个单进程服务，工作目录下放 `config.yaml`（主配置）、`teamserver.db`（SQLite，存会话、监听器、任务和审计记录）、`c2profile/`（C2 Profile 库）和 `static/`（payload 模板、stager 模板，以及运行期的上传、下载、截图、stage 产物）。日志在 `logs/zap.log`。

启动时读入并校验配置，然后以 HTTPS 监听 API（强制 TLS，没有商量余地），同时挂上 SIGINT/SIGTERM 的优雅关闭。关闭时会依次停掉 API、监听器和隧道，清理内存态。

## Client 内部结构

源码：Client 仓库（版本 0.4.1）。

Go 端有 4 个 Wails Service：`WebSocketService` 负责和 TeamServer 的 WS 长连接加心跳探测，`ProxyService` 转发 REST 请求（顺便绕开 WebView 的 CORS 和自签证书问题），`FileService` 读写本地文件（支持分片），`PluginService` 解析插件 manifest 并派发动作。

前端是 Vue 3 加 Pinia（19 个 store）、vue-router、vue-i18n（中英双语）。页面有登录、会话列表、拓扑图、生成监听器、代理与穿透、屏幕截图、下载文件、插件、事件流、运维、帮助。

客户端里还内嵌了一个 MCP Server（`service/mcp/`），只监听 `127.0.0.1:9333`，提供 23 个工具。它和 GUI 共用同一条 WS 连接（事件扇出），LLM Agent 可以拿它来自动化操作。

## Beacon 内部结构

Beacon 是公开源码的，内部结构看得见。源码：Beacon 仓库。单 vcxproj，57 个 C 文件，配置矩阵（形态 × 传输 × 架构）靠 MSBuild 属性切换。

- **入口**：DLL 形态从 `DllMain` 启动主循环（供反射加载/注入），EXE 形态走 `WinMain`。`AgentRun` 按编译宏路由到对应传输的主循环（`src/core/agent.c`）。
- **上下文** `BeaconContext`：装着 profile、metadata、beacon_id、session_key，外加 outbox（出站批处理）、jobs、transfer、tunnel、cascade、postex、sleepmask 八个子系统管理器。
- **命令分发**：`CommandDispatch` 按命令号查静态表 `g_commands`（`src/commands/dispatcher.c`）。
- **扩展入口三件套**：BOF（COFF 任务内执行）、PostEx（反射 DLL 注入外部进程跑长任务，命名管道回传）、Sleepmask（睡眠窗口掩码模块）。

## 一次命令的生命周期

以操作员在控制台敲 `shell whoami` 为例：

```mermaid
sequenceDiagram
    participant C as Client (GUI)
    participant T as TeamServer
    participant P as Beacon A (gateway)
    participant B as Beacon B (SMB child)

    C->>T: POST /api/v1/beacon/command (beacon B, SHELL)
    T->>T: 参数规范化 + 持久化 task (status=pending)
    T->>T: B 是 internal Beacon → 包装 CASCADE_ROUTE
    Note over T,P: 命令进入 B 的内存队列（经 A 中转）
    B-->>P: 心跳轮询（父级在级联帧上代答）
    P->>B: TASK 帧 (AES-GCM, cascade_cmd=TASK)
    B->>B: 创建无窗口子进程, 捕获 stdout/stderr
    B-->>P: RESULT 帧
    P->>T: 下一次心跳 outbox 批量回传 (含 B 的结果)
    T->>T: 解密 → 按命令号 handler 分发 → 结果落库
    T-->>C: WS COMMAND_EVENT (TEXT)
    C-->>C: 控制台追加输出（GBK→UTF-8）
```

有三个机制值得留意。

internal Beacon 的命令由 TeamServer 自动逐跳打包成 `CASCADE_ROUTE` 经父链转发，最多 16 跳，防环。

Beacon 侧有个 outbox 做出站批处理。一个心跳周期内的所有命令结果、文件分块、隧道数据、级联帧，先入 outbox（上限 1024 包 / 64MB），拼包之后一次加密、一次网络往返发出去。网络失败就整批回塞重试，不丢包。

结果回到 TeamServer 后，按 `[task_id][command_id][data]` 解析，注册表分发到专用处理器：下载、截图、进程列表这类走结构化处理，没注册的命令兜底回写文本。然后经 WebSocket `COMMAND_EVENT` 推给客户端。

## 术语表

**组件与拓扑**

| 术语 | 定义 |
|---|---|
| **Beacon** | 目标主机上的 implant。定期回连取任务、执行、回传结果，纯异步模式。Iris 目前只有 beacon 模式，没有交互式长连接（external TCP 长连接也按心跳帧的语义工作）。 |
| **Listener** | TeamServer（external）或父 Beacon（internal）侧的接入端点。external 占一个物理端口；internal（SMB 管道 / TCP bind）由 Beacon 自己监听，TeamServer 只存元数据（`BeaconListenerProxy`）。 |
| **gateway / parent / child** | 级联拓扑里的角色。gateway（parent）是直接连 TeamServer 的 Beacon，替 internal 子 Beacon（child）中转任务和结果；child 通过 `link`（SMB）或 `connect`（TCP）挂到父级上。 |
| **Cascade** | Beacon 间 P2P 通道（SMB 管道 / TCP）及其任务转发机制的统称，帧格式用 `CAS1` 魔数标识。 |
| **tunnel / channel** | 反向隧道子系统的两个层级：tunnel 是一条逻辑隧道（SOCKS5 等），channel 是它上面的单条 TCP/UDP 连接。 |

**通信与配置**

| 术语 | 定义 |
|---|---|
| **心跳（heartbeat）** | Beacon 周期性的回连动作：上报元数据、取走任务、带回上一轮结果。间隔由 sleep/jitter 控制，也决定了隧道和级联的时延下限。 |
| **C2 Profile** | YAML 描述文件（`c2profile/*.yaml`），定义 Beacon 的通信行为：URI、方法、心跳位置与编码（transform）、sleep/jitter、sleep obfuscation、syscall。创建 Listener 时引用。 |
| **transform** | C2 Profile 里的流量变换规则，三要素：location（body/header/query）、encoding（raw/base64/base64url）、prefix/suffix。GET/POST 分通道配置（`stage.metadata`、`stage.output`、`server.output`）。 |
| **session_key / beacon_id** | Beacon 随心跳携带的 16 字节随机种子和随机 u32 标识。session_key 派生出 TaskKey/ResultKey，分别保护任务下发和结果回传；beacon_id 是会话在 TeamServer 侧的主标识。 |
| **staged / stageless** | stageless：payload 本体就是完整 Beacon（Iris 默认）。staged：小体积 stager 通过 `STG2` 协议从 Listener 的 stager 子服务拉取 DLL stage，注入后执行。 |
| **TSCF** | TeamServer 在 payload 模板 4096 字节配置占位区写入的加密配置块（magic `"TSCF"`）。发布构建的 Beacon 里找不到明文 C2 配置，就靠它。 |

**执行与扩展**

| 术语 | 定义 |
|---|---|
| **BOF** | Beacon Object File，符合特定约定的 COFF，以 Job 形式在 Beacon 进程内跑短任务，跑完清理内存，兼容 Cobalt Strike SDK 语义。 |
| **PostEx** | Iris 的第二类扩展入口：反射 DLL 注入 spawnto 进程执行长任务，经命名管道回传结构化帧（TEXT/ERROR/METADATA/PROGRESS/ARTIFACT/DONE），带 watchdog 和协作式取消。 |
| **Sleepmask** | 睡眠窗口的内存掩码 COFF 模块（ABI v4），掩码代码跑在独立映射里，还能代执行敏感 API 调用。 |
| **Beacon Gate** | 敏感 API 的代执行机制：BOF 的敏感调用和 migrate/PostEx 注入路径的远程内存操作，交给 Sleepmask 模块在合成帧假栈上执行（工作窗口；掩码窗口内排队等窗口结束）；没加载模块时直通。 |
| **间接 syscall** | 宿主解析 SSN（recycled gate → halos gate → 兜底链）并连能力位掩码下发给 Sleepmask 模块，syscall 由模块在 Gate 代执行时发射（x64 走 ntdll 的 `syscall;ret` gadget，x86 走 KUSER_SHARED_DATA）。控制台 `syscall on|off` 热切换。 |
| **反射加载（REFLoader）** | Beacon DLL 自带的加载器导出，在内存里把映像装进目标进程并跑起 DllMain，不落盘。模板准备阶段会在 DOS 头空闲区补一段跳进 RELoader 的引导 stub，文件从第一字节起就能执行。 |
| **PPID 欺骗（spawn_ppid）** | 伪造子进程的父进程指向。作用于 shell、PostEx、migrate 的进程创建，假父可在 C2 Profile 预设或用 `spawn_ppid [pid]` 命令指定。 |

**运行机制**

| 术语 | 定义 |
|---|---|
| **outbox** | Beacon 的出站批处理缓冲：单心跳内所有回传内容合并成一次加密网络往返，失败整批重试，不丢包。 |
| **Job** | Beacon 后台任务的统称，BOF、PostEx、隧道 worker 都以 Job 形式跑。`jobs` 列出、`killjob` 终止（协作式取消）。 |
| **MCP** | 客户端内嵌的 Model Context Protocol 服务，只监听回环地址，提供 23 个工具让 LLM Agent 驱动日常操作。凭据随 GUI 会话同步，登出即失能。 |
