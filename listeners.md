# 监听器与 C2 Profile

Listener 是 Beacon 的接入端点。C2 Profile 是一份 YAML，描述 Beacon 该怎么通信。创建 external Listener 时引用一个 profile，TeamServer 把它展开成 resolved 配置，生成 payload 时加密写进 Beacon 的 TSCF 槽。

## 监听器类型总览

| 类型 | listener_type | 监听位置 | 协议实现 | 典型用途 |
|---|---|---|---|---|
| HTTP/HTTPS | `external` | TeamServer 物理端口 | ✅ 完整 | 出网入口，流量伪装最强 |
| TCP | `external` | TeamServer 物理端口 | ✅ 完整（4B 长度帧，可 TLS） | 非 HTTP 出口 |
| TCP bind | `internal` | Beacon 内 | ✅（随 Beacon tcp_internal 构建） | 内网横向（`connect`） |
| SMB 管道 | `internal` | Beacon 内 | ✅（随 Beacon smb_internal 构建） | 内网横向（`link`），流量不出主机 |
| DNS / mTLS / ICMP | `external` | 无 | ❌ 骨架（not implemented） | 规划中 |

external 监听器创建时会做端口冲突预检（含通配地址语义）。internal 监听器不在 TeamServer 起端口，由 `BeaconListenerProxy` 承载元数据。

## HTTP/HTTPS Listener

处理链一共五步。

第一步，流量筛选。URI 必须和 profile `http.uri` 完全匹配，可选校验 Host 头和 User-Agent。没匹配上的请求一律返回伪装的 404 页（默认 Apache 风格）。

第二步，transform 解码。按 GET/POST 分别从 `http_get` / `http_post` 定义的位置（body/header/query）、前后缀和编码（raw/base64/base64url）还原出心跳和结果。

第三步，心跳解密。用根密钥（listener 的 `encrypt_key`）派生 HeartbeatKey，AES-256-GCM 解出 `beacon_id + session_key + agent_info`。

第四步，Beacon 生命周期。存在检查、创建或更新、最近心跳时间（write-behind）、结果包处理、取任务队列。

第五步，任务下发。任务批加密后按 `server.output` transform 编码放进响应；没任务就返回空 200。

默认伪装：心跳元数据藏在 `Cookie: SESSIONID=`（GET）和 `Cookie: JSESSION=`（POST）里，响应头是 `Server: nginx`，UA 用 Chrome/120。TLS 强制 1.2-1.3；不配证书的话按监听器自动生成 RSA-2048 自签证书（有效期 10 年），存 `static/listeners/<name>/`。

`x_forwarded_for: true` 时信任 XFF 头来记 Beacon 的外网 IP。放在反代后面时注意它的真实性。

## TCP Listener

帧格式是 4 字节大端长度前缀加载荷（上限 10MB）。空任务也回空帧，保持两端同步。

载荷是心跳 envelope（根密钥派生），Beacon 侧 metadata 用 magic `"TCP1"` 打包。连接 30 秒没数据就断开（空闲超时）。`ssl=1` 时整帧包在 SChannel TLS 流里（Beacon 侧强制 TLS1.2，兼容自签证书）。

## Stager 子服务

profile 里 `stager.enabled: true` 时（比如 `http-stager`），HTTP Listener 会另起一个独立端口的 stager 子服务：

- 路径 `<base_uri>/<stg_id>/stage.bin`，`stg_id` 长这样：`stg_` 加 32 位 hex；
- stage 文件存 `static/stages/<stg_id>/stage.bin`（上限 `stage_max_size`，默认 4MB）；
- payload 生成时选 staged 模式，TeamServer 先落盘 DLL stage，再把 `STG2` 配置块（284 字节：callback_host/port、stage_max_size、read_chunk_size、exit_mode 等）patch 进 stager 模板，返回 stage_url。

> ⚠️ stager 子服务目前**不校验 UA/Host**，谁知道 URL 谁就能下载 stage。这和 Cobalt Strike `host_stage` 的 OPSEC 建议是一个道理：必要的时候才开，用完就关。

## C2 Profile 详解

profile 文件放在 TeamServer 工作目录的 `c2profile/*.yaml`，随发布包一起维护。名称白名单 `[A-Za-z0-9_-]{1,64}`，且必须和文件名一致。内置四个：

| Profile | sleep / jitter | 特点 |
|---|---|---|
| `http-default` | 3000ms / 20 | sleep obfuscation **默认开启**；syscall 开启；spawn_ppid `explorer.exe`；Cookie 伪装 |
| `http-interactive` | 100ms / 0 | 交互操作用，低时延 |
| `http-stager` | 无 | 开启 stager 子服务（base_uri `/assets`） |
| `tcp-default` | 5000ms / 20 | external TCP，sleep 5s |

字段结构：

```yaml
name: http-default
description: ...
protocol: https            # 必填；method 仅 GET/POST

beacon:
  sleep_time: 3000         # >0，毫秒
  jitter: 20               # 0-100
  reconnect_count: 5       # 心跳失败重连次数
  reconnect_time: 5000     # 重连间隔
  sleep_obf_enabled: true  # 睡眠混淆（需配套映像布局 TLV）
  syscall_enabled: true    # 间接 syscall 总开关（SSN 表+能力位随 TSCF 下发给 sleepmask 模块）
  spawn_ppid: "explorer.exe"
  gate_syscall_group: all  # comms/core/cleanup/none/all → Gate 能力位掩码

http:
  uri: /index.php          # 必填
  method: POST
  host_header: ""
  user_agent: "Mozilla/5.0 ... Chrome/120"
  x_forwarded_for: false
  response_headers:        # 伪装响应头
    Server: nginx
  http_get:                # GET 通道 transform（心跳元数据）
    stage.metadata:
      location: header     # body | header | query
      name: Cookie
      prefix: "SESSIONID="
      encoding: base64     # raw | base64 | base64url
  http_post:               # POST 通道（结果回传）
    stage.metadata: { ... }
    server.output:  { ... }

stager:
  enabled: false
  base_uri: /assets
  https: true
  stage_max_size: 4MB
  read_chunk_size: 8192
```

### Gate 能力位掩码：gate_syscall_group / gate_syscall_mask

决定 sleepmask 模块代执行 BOF 敏感 API 时，哪些 API 允许由模块直接发射间接 syscall（不碰 ntdll 导出函数），其余回退普通 API 调用。掩码按 `beacon_gate.h` 的 GateApi 枚举取位（bit i 对应第 i 个，共 27 个 Win32 档 API）。分组名大小写不敏感：

| 分组 | 覆盖的 API |
|---|---|
| `none` | 不路由，全部走普通调用 |
| `comms` | InternetOpenA、InternetConnectA |
| `core` | 注入/内存/线程/句柄 12 个：VirtualAlloc、VirtualProtect、VirtualFree、GetThreadContext、SetThreadContext、ResumeThread、OpenProcess、CloseHandle、VirtualQuery、ReadProcessMemory、WriteProcessMemory、Sleep |
| `cleanup` | ExitThread |
| `all` | 以上全部 |

要更细的粒度给 `gate_syscall_mask`（u32，按 GateApi 序号取位），显式掩码优先于分组名；两个都不配等同 `none`。`syscall_enabled` 是总闸，关掉时掩码强制清零，配什么都不路由。

校验规则：`http.uri` 必填；三个 transform（`stage.metadata` / `stage.output` / `server.output`）必填；`sleep_time` 要大于 0；`jitter` 在 0 到 100 之间。

> **提示**：带结果的心跳优先走 POST（`server.output` 放 body），别把 base64 或二进制数据塞进 query，容易被网关丢弃或者被记录下来。

## Listener 生命周期

创建、启动，然后 `LISTENER_STATE_CHANGED` 广播。pause 只停物理端口（状态变 paused），resume 会先校验状态再恢复。

编辑不允许改 `protocol` 和 `listener_type`。更新走"停旧、建新、启新、登记"的流程，失败就逐级回滚。

删除是硬删除（Unscoped）。历史 Beacon 记录不受影响，但它们再也回不来了。
