# 命令参考

Beacon 命令通过控制台下发，Beacon 侧按命令号查静态表分发。这里列出全部命令的用法和示例。命令号在客户端（前端 `constants/commands.ts`、Go `service/mcp/commands.go`）和 Beacon（`beacon_commands.h`）之间各有镜像，互相对照过，是一致的。

控制台里随时可以敲 `help`（或 `帮助`）看本地帮助。`Tab` 补全会按当前 Beacon 的 OS 过滤命令集，`↑/↓` 翻历史。



## 会话与运行时策略

| 命令 | 用法 | 说明 |
|---|---|---|
| `sleep` | `sleep <ms> [jitter%]` | 设置心跳间隔与抖动。实际间隔 = `sleep + rand%(jitter+1)*sleep/100`。如 `sleep 300000 20`。 |
| `exit` | `exit` | 退出 Beacon。会先关停所有级联子通道并入队 DEAD。 |
| `spawn_ppid` | `spawn_ppid <pid>` | 设置/查询（传 0 关闭）PPID 欺骗目标，影响后续 shell/PostEx/migrate 的进程创建。假父也可以在 C2 Profile 里预设（进程名或 PID，默认 `explorer.exe`）；命令设置的是数字 PID，优先级低于 PostEx/migrate 的单次任务参数。 |
| `syscall` | `syscall on\|off` | 热切换间接 syscall 路由：只改下发给 Sleepmask 模块的能力位掩码，off 时模块当场回退普通 API 调用。 |
| `sleepmask-load` | `sleepmask-load <coff>` | 加载驻留 Sleepmask COFF 模块（掩码窗口接管）。 |
| `sleepmask-unload` | `sleepmask-unload` | 卸载 Sleepmask 模块。 |
| `migrate` | 见[下文](#migrate-进程迁移) | spawnto / spawn / inject 子命令。 |

## 执行命令

| 命令 | 用法 | 说明 |
|---|---|---|
| `shell` | `shell whoami /all` | 经 `cmd /c` 执行并捕获 stdout/stderr（`CREATE_NO_WINDOW`，受 PPID 欺骗影响）。整行原文下发，不做引号拆分。 |
| `powershell` | `powershell Get-Process` | 同上，前缀 `powershell`。 |

> ⚠️ `shell`/`powershell` 会派生 `cmd.exe`/`powershell.exe` 子进程，这是最常被检测的行为之一。能换 BOF 就换 BOF。

## 文件系统

| 命令 | 用法 | 说明 |
|---|---|---|
| `cd` | `cd C:\Users` | 切换当前目录 |
| `pwd` | `pwd` | 查询当前目录 |
| `ls` | `ls C:\Users` | 目录列举 |
| `cat` | `cat file.txt` | 读取文件 |
| `mkdir` / `rm` / `mv` / `cp` | `rm <path>` 等 | 常规文件操作（MoveFileExW/CopyFileW） |
| `setattr` | `setattr <path> ...` | 设置文件属性/时间戳（timestomp 类操作） |
| `zip` | `zip <src> <dst>` | 打包（仅 store，**无压缩**，有意为之） |
| `download` | `download C:\data\db.zip` | 分块下载：SHA-256 预检、断点 `.partial`、逐块 ACK 进度 |
| `upload` | `upload local.zip D:\temp\a.zip` | 本机文件 → TeamServer 暂存 → 分块下发（默认 512KB/块） |
| `filebrowser` | 无 | 文件浏览器分页枚举（客户端文件浏览器弹窗使用） |

## 进程与信息收集

| 命令 | 用法 | 说明 |
|---|---|---|
| `ps` | `ps` | 进程列表（Toolhelp32 快照），客户端以进程浏览器弹窗呈现 |
| `jobs` | `jobs` | 后台任务列表（BOF / PostEx / 隧道任务） |
| `killjob` | `killjob <job_id>` | 终止后台任务。**协作式**：BOF 需自行响应 stop event。 |
| `kill` | `kill <pid>` | 终止进程 |
| `steal_token` | `steal_token <pid>` | 窃取进程令牌并模拟 |
| `whoami` | `whoami` | 当前用户信息 |
| `screenshot` | `screenshot [monitor] [quality]` | GDI 截屏，JPEG 回传，落 `static/screenshot/` |
| `netinfo` | `netinfo` | 网卡与配置信息（GetAdaptersAddresses） |
| `netstat` | `netstat` | TCP/UDP 连接表 |

## 级联（P2P）

| 命令 | 用法 | 说明 |
|---|---|---|
| `connect` | `connect [child_id] <host> <port>` | 连接一个 **TCP internal** 子 Beacon |
| `link` | `link <child_id> [pipe]` | 链接一个 **SMB internal** 子 Beacon（默认管道 `\\.\pipe\beacon_internal`） |
| `cascade close` | `cascade close <channel>` | 关闭子通道（发 CLOSE 帧） |

细节见[[P2P 级联（Cascade）|P2P 级联]]。

## 隧道

命令 60-63（`tunnel start / control / data / close`）是底层通道命令。操作员不需要手敲，在客户端 Proxy/Pivot 页以 SOCKS5 / port_forward / reverse_port_map / http_proxy / udp_proxy 五种模式创建即可。见[[隧道与代理]]。

## BOF 与 PostEx

| 命令 | 用法 | 说明 |
|---|---|---|
| `bof` | 经客户端 **Execute BOF / 插件**入口 | 加载执行 COFF；payload 为 `[coff][args]`，入口 `go`（x64）/`_go`（x86）。控制台的 `exec-bof` 是本地入口（打开执行窗口，不直接下发）。 |
| `postex` | 经插件入口 | PostEx 子协议（5=spawn_dll、6=inject_dll）：反射 DLL 注入 spawnto 进程执行长任务。 |
| `migrate` | 见下 | 进程迁移。 |

## migrate 进程迁移

命令号 100，三个子命令：

| 子命令 | 说明 |
|---|---|
| 1 `spawnto` | 设置迁移宿主进程路径（默认 `C:\Windows\System32\cmd.exe`，x86 为 `SysWOW64`） |
| 2 `spawn` | 以 spawnto 创建挂起进程并注入新 Beacon stage（支持 PPID 欺骗） |
| 3 `inject` | 注入指定 PID 的已有进程 |

注入方法目前只有**反射注入**这一种：校验 PE Machine 防跨架构，然后 `NtAllocateVirtualMemory`、写映像、改保护、`CreateRemoteThread`。

internal Listener 迁移时，TeamServer 会自动分配一次性 TCP 端口（49152 起哈希）或 SMB 管道名 `\\.\pipe\beacon_migrate_<taskID>`，新 Beacon 自动回连。

## 出站/内部事件（非操作员命令）

`CASCADE_OPEN 84 / READ 85 / DEAD 86 / PING 87`、`POSTEX_EVENT 93` 由 Beacon 自动产生，用于级联通道事件和 PostEx 异步回传。控制台不直接调用。

## 完整命令号对照表

| ID | 命令 | ID | 命令 | ID | 命令 |
|---|---|---|---|---|---|
| 1 | sleep | 32 | zip | 81 | link (SMB) |
| 2 | exit | 40 | ps | 82 | cascade_route |
| 10 | shell | 41 | killjob | 83 | cascade_close |
| 11 | powershell | 42 | kill | 84-87 | cascade 事件 |
| 20 | cd | 43 | steal_token | 90 | postex |
| 21 | ls | 44 | jobs | 93 | postex_event |
| 22 | pwd | 50 | whoami | 100 | migrate |
| 23 | cat | 51 | screenshot | 110 | spawn_ppid |
| 24 | mkdir | 52 | netinfo | 111 | syscall |
| 25 | rm | 53 | netstat | 120 | sleepmask-load |
| 26 | mv | 60-63 | tunnel 系列 | 121 | sleepmask-unload |
| 27 | cp | 70 | bof | | |
| 28 | download | 80 | connect (TCP) | | |
| 29 | upload | | | | |
| 30 | filebrowser | | | | |
| 31 | setattr | | | | |

## OPSEC 行为分类

这里借用 Cobalt Strike "Command Behavior and OPSEC Considerations" 的视角，按行为给命令归归类。

会拉起子进程的：`shell`（cmd.exe）、`powershell`（powershell.exe）、`migrate spawn`（spawnto 宿主）、PostEx spawn。它们全受 PPID 欺骗统一控制。

纯 API 调用的：文件系、`ps`、`netstat`、`netinfo`、`screenshot`、`steal_token`、`upload/download`（磁盘 IO 加心跳流量）。

任务内执行的（BOF）：跑完清理内存；取消需要 BOF 自己配合。

网络行为显著的：`upload/download`（分块、高频心跳）、隧道（持续双向流量）、级联（父主机内的管道/bind 端口）。
