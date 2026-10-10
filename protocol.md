# 通信协议与加密

这篇讲 Iris 的线上格式：心跳和任务怎么封包，密钥怎么分层派生（AES-256-GCM 加 HKDF），HTTP transform 怎么工作，任务帧和级联帧长什么样。写给开发者和检测工程师。Beacon 侧的实现在 `src/core/{crypto,packet,agent_common}.c`；TeamServer 源码未公开，协议格式以线上可观察行为为准。

## 密钥体系

```
根密钥 encrypt_key (listener 配置, hex)
   ├─ HKDF(HMAC-SHA256) → HeartbeatKey  (解密心跳)
   └─ HKDF → ConfigKey                  (Beacon 侧解密自身配置等)

session_key (16B 随机种子, 每心跳可轮换, 随心跳明文携带)
   ├─ HKDF → TaskKey    (TeamServer 加密下发任务)
   └─ HKDF → ResultKey  (解密 Beacon 回传结果)
```

几条具体规则。

KDF 用 extract-then-expand，salt 与 purpose 标签都是不透明的 16 字节值（`PURPOSE_HEARTBEAT / TASK / RESULT` 三个用途）。

AEAD 用 AES-256-GCM，envelope 格式是 `version(1B=1) || nonce(12B) || ciphertext || tag(16B)`。

Beacon 侧全部走 BCrypt，运行时哈希解析，不进 IAT。

profile 配置块本体另有一层 32 字节循环 XOR 加 CRC32 保护（TSCF 机制）。这层是反指纹设计，不是机密性设计。

## 心跳格式（明文层）

`beacon_id(u32) || session_key_len(i16) || session_key || metadata`

metadata 各字段按固定顺序排列，都是长度前缀串或整数：

```
os | arch | hostname | username | internal_ip | process_name |
pid(u32) | is_admin(u8) | acp(u32) | sleep 秒(u32) | jitter(u32)
```

`acp` 是目标机的 ANSI 代码页（936 就是 GBK），TeamServer 拿它统一做转码。

## HTTP 传输（transform）

心跳密文按 C2 Profile 的 transform 装进请求。默认 profile（http-default）里各通道的位置：

| 通道 | 默认位置 |
|---|---|
| GET `stage.metadata` | header `Cookie: SESSIONID=<base64>` |
| POST `stage.metadata` | header `Cookie: JSESSION=<base64>` |
| `server.output`（响应/结果） | body |

transform 三要素：**location**（body/header/query）、**encoding**（raw/base64/base64url）、**prefix/suffix**。GET 和 POST 各配各的。带结果的心跳优先走 POST。URI 必须精确匹配，可选校验 Host 和 UA；没匹配上的一律返回伪装 404。响应体是任务密文；**空响应或精确的 `"404 page not found"` 表示没任务**。

## TCP 传输

帧就是 `4 字节大端长度前缀 + 载荷`（上限 10MB）。Beacon 侧 metadata 用 magic `"TCP1"`(0x54435031) 加 version 打包。`ssl=1` 时整帧包在 SChannel TLS（强制 TLS1.2）流里。TeamServer 没任务也回空帧，两端保持同步；连接 30 秒没数据就断。

## 任务帧（Task Packet）

```
[u32 总长][i32 task_id][i32 command_id][u32 len + data]
```

一次心跳响应可以带多个任务块，顺序拼接。TeamServer 打包后整体用 TaskKey 加密，Beacon 收到后逐条 `CommandDispatch`。

## 结果回传（outbox 批处理）

单心跳内的所有回传（命令结果、文件分块、隧道 DATA、级联 RESULT、PostEx 事件）先入 outbox（上限 1024 包 / 64MB），拼成一个明文缓冲，然后**一次加密、一次网络往返**发出去。失败就整批回塞重试，不丢包。TeamServer 收到后按 `[task_id][command_id][data]` 块解析，按命令号分发处理；BOF 回包要先剥掉 1 字节 callback-type 前缀。

## 级联帧（CAS1）

```
[4B BE length][4B magic "CAS1"][2B version][2B cmd][4B body_len][body]
cmd: HELLO=1  TASK=2  RESULT=3  PING=4  CLOSE=5        单帧上限 16MB
```

internal 子 Beacon 连上后先发 HELLO（child_id 加加密心跳），父级据此代它注册。之后 TeamServer 给父级的任务包装成 `CASCADE_ROUTE`（命令 82）逐跳下发，子结果由父级 outbox 中继。最多 16 跳，防环。

## Payload 配置块（TSCF / STG2）

| 块 | 位置 | 格式 |
|---|---|---|
| **TSCF** | Beacon 模板 4096B 配置槽（16B 对齐） | `"TSCF"` + version(u16=2) + flags(u16, XOR 0x0001) + config_len(u32) + CRC32(u32) + key(32B) + XOR(TLV) |
| **STG2** | stager 模板，284B | flags + callback_port + stage_max_size + read_chunk_size + exit_mode + callback_host[128B] + object_path[128B] |

TSCF 的主要 TLV tag：`1-4` 监听器名/类型/协议/格式；`5/6` sleep/jitter；`7` sleep obf 开关；`300` 睡眠混淆映像布局（ABI v2，24B）；`310-312` syscall/PPID/Gate 能力；`100-117` HTTP 参数（URI/重连/encrypt_key/UA/transform 等）；`200-202` TCP internal bind；`210-211` SMB pipe；`220-225` TCP external。

## 检测视角（供蓝队参考）

HTTP 侧可定制的点集中在 URI、UA、Cookie 名和响应头。默认 profile 的 `SESSIONID=`/`JSESSION=` Cookie、`Server: nginx`、Chrome UA 是很强的特征。自定义 profile 会改掉这些值，但 transform 的结构（固定前后缀、base64 定长块）还是可以统计建模。

每个心跳固定带 16 字节的 session_key 种子，Cookie 值长度比较稳定。这是流量分析的高价值锚点。

主机侧的行为特征（无窗口子进程、私有堆、睡眠窗口整映像加密、间接 syscall）在[[Beacon 概述]]的 OPSEC 节和[[已知限制与 FAQ|已知限制]]里有展开。
