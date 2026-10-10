# P2P 级联（Cascade）

Cascade 让 Beacon 互为通道路由。只和 TeamServer 直连的父 Beacon（gateway）替内网深处的子 Beacon 转发任务和结果。典型场景：子网没法直接出网，或者想把 C2 流量收敛到少量出口。

## 两种通道

| 通道 | 命令 | 子 Beacon 构建 | 机制 |
|---|---|---|---|
| **SMB** | `link <child_id> [pipe]` | `beacon_smb_internal` | 子 Beacon 创建双向命名管道（默认 `\\.\pipe\beacon_internal`，overlapped 字节模式）等着；父级 `CreateFileW`（ANONYMOUS SQOS）连过来。流量不出主机。 |
| **TCP bind** | `connect [child_id] <host> <port>` | `beacon_tcp_internal` | 子 Beacon 监听 `bind_host:bind_port`（profile `tcp_internal` 配置），父级主动 connect。可以跨主机横向。 |

README 里的示例链路：

```
TeamServer <--HTTP--> A(gateway) --TCP connect--> B --SMB link--> C
```

## 工作流程

```mermaid
sequenceDiagram
    participant T as TeamServer
    participant P as Beacon A (gateway)
    participant B as Beacon B (SMB child)

    Note over B: 启动后创建命名管道等待
    P->>B: link: CreateFileW 打开管道
    B->>P: HELLO 帧 (child_id + 加密心跳)
    Note over T: 数据库记录 parent_id/gateway_id/depth/link_protocol
    T->>P: cascade_route(child B, TASK: shell ipconfig)
    P->>B: TASK 帧
    B->>P: RESULT 帧 (结果)
    P->>T: 下一次心跳时 outbox 代为回传
```

建立阶段：父 Beacon 收到 `link`/`connect` 命令后注册子通道，HELLO 握手带 deadline，防止挂死。

下发阶段：TeamServer 发现目标 Beacon 是 internal 类型，就把任务包装成 `CASCADE_ROUTE` 命令发给 gateway（最多 16 跳，防环），gateway 拆包写 TASK 帧。

回传阶段：子 Beacon 的 RESULT 帧由 gateway 经 outbox 批量中继回 TeamServer。结果事件还是用原来的任务号，正常出现在控制台。

保活和断链：PING 帧原样回显，CLOSE 断链。父失联后子 Beacon 回到监听等待，可以通过新的父级重新上线。子 Beacon 收到 `exit` 就退出，不再监听。

## 帧格式（CAS1）

TCP 和 SMB 通道共用同一帧协议（`beacon_cascade.h`）：

```
[4B BE length][4B magic "CAS1"][2B version][2B cmd][4B body_len][body]
                              length = 12 + body_len，单帧上限 16MB

cmd: HELLO=1  TASK=2  RESULT=3  PING=4  CLOSE=5
```

HELLO body：`[len-prefix child_id(hex beacon_id)][len-prefix 加密心跳]`。父级据此替子 Beacon 完成"上线注册"，TeamServer 侧于是掌握整棵拓扑（`depth`、`gateway_id`）。

## 客户端操作

会话列表右键 Beacon，选 **Connect TCP Child** 或 **Link SMB Child**，填管道名或 host:port。拓扑图会实时渲染 beacon 节点和级联边，可以拖拽布局、缩放。子 Beacon 上线、失联会触发事件流提示，配了钉钉的话还有通知。



## 操作实测

完整走一遍"gateway → TCP child → SMB child"的两级链路。

**1. 建 internal 监听器**：internal-tcp（TCP bind，样例 `0.0.0.0:5555`）和 internal-smb（管道名）各一个，外加给 gateway 用的 external HTTP：

![创建 internal-tcp 与 internal-smb 监听器](images/08-01-internal-listeners.png)

**2. connect**：gateway 右键选 **Connect TCP Child**，填子 Beacon 的 host:port（Child ID 留空由服务端自动分配）：

![Connect TCP Child 弹窗，连接 127.0.0.1:5555](images/08-02-connect-tcp-child-dialog.png)

**3. link**：在将成为 SMB 子 Beacon 父级的那台 Beacon 上右键 **Link SMB Child**，填管道名——必须与子 Beacon TSCF 里的 `smb_internal.pipe_name` 一致（样例 `\\.\pipe\beacon_smb`）：

![Link SMB Child 弹窗，管道名与子 Beacon 配置一致](images/08-03-link-smb-child-dialog.png)

**4. 验证**：拓扑图渲染出 TeamServer → external → Cascade Level 1（TCP）→ Cascade Level 2（SMB）两级链路；在二级子 Beacon 的控制台敲 `whoami`，结果经 gateway 的 outbox 中继回显，任务号不变：

![两级级联拓扑与二级 Beacon 的 whoami 回显](images/08-04-cascade-topology-and-echo.png)



## 注意事项

> ⚠️ 级联帧**无多路复用**、无版本协商、pending 队列无背压（见 `docs/KNOWN_LIMITATIONS.md`）。别在同一通道上并发堆积大量大流量任务，比如同时好几个 upload。

子 Beacon 的命令要经过父级心跳的节拍，交互时延等于子任务链加上父级 sleep。给 gateway 临时切小 sleep（或换 `http-interactive` profile）能明显改善体验。

子 Beacon 自己的主循环也是可唤醒的多路等待：上游 IO 事件和 wake event 挂在一起，超时为自己的 sleep + jitter，每轮把 outbox 刷给父级。睡眠混淆开启时，这段等待整个落在掩码窗口里——上游 IO 事件会作为 `wait_handles` 传给掩码器，数据一到就地触发解密处理，不会因为掩码漏帧。所以子 Beacon 平时内存是密文，来活或到点才短暂还原。

`link` 的管道名要和子 Beacon TSCF 配置里的 `smb_internal.pipe_name` 一致。

TCP internal 的 `bind_host:bind_port` 来自子 Beacon 的 payload 配置。`connect` 之前先确认可达性（防火墙、网段路由）。
