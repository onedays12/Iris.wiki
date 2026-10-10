# 隧道与代理

隧道（Tunnel）子系统把 Beacon 变成网络跳板。操作员侧开一个代理端口，流量经 TeamServer 与 Beacon 之间的心跳/帧通道，中转到目标网络。管理入口在客户端 Proxy/Pivot 页，或者 `POST /api/v1/tunnels`。

## 支持的隧道类型

| 类型 | 状态 | 说明 |
|---|---|---|
| `socks5` | 可用 | TeamServer 本地起 SOCKS5 服务（no_auth / 用户名密码认证、UDP associate 开关），Dial 由 Beacon 代为执行 |
| `port_forward` | 可用 | TeamServer 监听 `bind_host:bind_port`，每条连接开一个 channel，Beacon 代连 `remote_host:remote_port` |
| `reverse_port_map` | 与 port_forward 同实现 | 复用同一套 TCP 中继代码（同样是 TeamServer 侧监听、Beacon 代连远端）。"Beacon 侧监听、反向映射到操作员网络"尚未实现，当前它只是 port_forward 的一个独立模式标记 |
| `http_proxy` | 未实现 | 创建请求会被服务端拒绝（`not implemented yet`） |
| `udp_proxy` | 未实现 | 同上。数据层已预留（Beacon 侧支持 udp 通道 proto），但创建入口未开放 |

客户端创建弹窗会列出全部五种模式——选 `http_proxy` / `udp_proxy` 提交会被服务端拒绝。下文的生命周期、channel 管理和数据通路适用于已实现的类型。

## 生命周期

```mermaid
sequenceDiagram
    participant O as 操作员
    participant T as TeamServer
    participant B as Beacon

    O->>T: POST /tunnels {type: socks5, beacon: A}
    T-->>O: TUNNEL_STARTED (本地监听 127.0.0.1:xxxx)
    O->>T: 流量进入本地代理
    T->>B: TunnelStart (命令 60, 通道参数)
    Note over T,B: 每条 TCP/UDP 连接 = 一个 channel
    T-->>O: TUNNEL_CHANNEL_OPEN / STATS (每 2s 字节统计)
    O->>T: POST /tunnels/:id/pause (暂停)
    O->>T: POST /tunnels/:id/stop → TUNNEL_STOPPED
```

**channel** 是隧道上的单条连接。它有 open timeout、pending 上限（全局的和单 Beacon 的各有额度），120 秒无流量会被自动回收（同时通知 Beacon 关闭对端）。终态 channel 可以手动 `channels/recycle` 清掉，历史保留 30 分钟，可分页查询。

**数据通路**：隧道 DATA（命令 62）作为任务下发，但**不落库**，走内存直通。按 channel 公平轮询，受 `Tunnel.batch_max_bytes`（默认 2MB/心跳）字节预算约束，预算的目的和文件分块一样：防止单次心跳响应过大，被云函数、API 网关这类中间层按 body 上限拒掉。Beacon 侧每个通道有独立 worker 和队列背压。

**状态机**：`running / paused / stopped / error`。paused 状态下可以 `PATCH` 更新配置。

## 限制与调优

时延是绕不开的。下行数据要等 Beacon 睡醒才能走，隧道吞吐体验和 Beacon 的 `sleep` 直接挂钩。本地代理侧做了短包合并并关闭 Nagle（TCP_NODELAY），交互延迟已经过一轮优化，但心跳节拍仍是下限。交互式场景建议给承压的 Beacon 用小 sleep profile，或者接受低带宽。

配置项在 config.yaml 的 `Tunnel.*`：`max_total_channels`（64）、`max_pending_channels`（64）、`max_pending_channels_per_beacon`（32）、`connect_timeout_millisecs`（10s）、`write_timeout_secs`（10s）、`idle_channel_timeout_secs`（120s）、`channel_history_retention_secs`（1800s）。

隧道任务默认**不随 TeamServer 重启恢复**（`task.recover_tunnel_tasks: false`）。

监控方面，Proxy/Pivot 页会实时展示每条 tunnel 的 channel 明细和 `bytes_in/out` 统计，2 秒刷新一次。



