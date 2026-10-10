# 已知限制与 FAQ

这里如实记录 Iris 当前的实现边界（大部分来自 Beacon 仓库 `docs/KNOWN_LIMITATIONS.md` 和各端代码审查结论），外加一些常见问题。

## 已知限制

### 监听器与传输

- DNS / mTLS / ICMP 监听器**只有骨架**，创建即返回 not implemented。
- TCP stager 没实现（staged 模式只走 HTTP；STG2 也不支持自定义 UA/headers）。
- stager 的 `callback_host` 只支持 IPv4 字面量。
- Go beacon 不支持 external TCP。

### Beacon 行为

- `zip` 只 store，不压缩。这是有意的（避免高 CPU 特征），代价是产物更大。
- BOF 取消**只支持协作式**：不配合的 BOF 没法强杀。
- 隧道和级联的**时延受心跳周期约束**：下行数据要等 Beacon 睡醒。
- 级联帧无多路复用、无版本协商、pending 无背压。别在同一通道堆积大量大流量任务。
- `session_key` 是 16 字节种子（HKDF 之后 256 位），每心跳可以轮换，但 Beacon 端目前没有主动轮换策略。
- 无持久化模块、无 kill date、无 payload 签名。
- 没有内置 `mimikatz` / `execute-assembly` / `shinject` 这类命令，由 BOF / PostEx / migrate 承载。能力不缺失，形式不同。
- x86 DLL 反射加载必须在 x86/WOW64 进程内发生。

### TeamServer

- 没有多用户角色/权限体系（统一密码模型）；没有凭据库（credentials vault）表。
- 隧道目前只有 `socks5` / `port_forward` / `reverse_port_map` 能创建；`http_proxy` / `udp_proxy` 会被拒绝（not implemented），`reverse_port_map` 暂与 `port_forward` 同实现，Beacon 侧反向监听未做。
- 服务端没有独立的"离线"状态机：离线判定由前端按 `last_seen` 加上 sleep/jitter 展示。
- 隧道任务默认不随重启恢复。

### 客户端

- 进程浏览器的"窃取令牌"按钮是占位，没接线。
- 控制台没有跨 Beacon 群发命令（多选批量只限删除/备注/分组）。
- 仓库根的 `*.obj` / `ev2.json` 这些是开发期联调遗留，不是运行时组件。

## FAQ

**Q: Beacon 不上线，先查什么？**

按顺序过一遍。Beacon 侧 `callback_host` 是否目标机可达（NAT 环境注意外网 IP 和端口映射）；URI/UA/Host 校验是否和投放环境冲突（中间盒改 UA 会被拒）；`encrypt_key` 是否和监听器一致（payload 由 TeamServer 生成时自动一致，手改 TSCF 会失配）；sleep obfuscation 在很老的系统上是否可用（可以先关掉验证）；x86 payload 是否跑在 WOW64 进程里。

**Q: 控制台命令没反应？**

internal Beacon 的命令要经父级心跳中转，时延等于目标链各跳 sleep 之和。临时把 gateway 的 sleep 调小（比如 100ms），或者换 `http-interactive` profile 的监听器。

**Q: 上传/下载很慢？**

传输分块默认 512KB，单心跳默认 3 块（最多 5 块），还受单次心跳下发的字节预算约束（`Tunnel.batch_max_bytes`，默认 2MB）。任务是通过心跳响应捎带回 Beacon 的，设预算是为了防止一次响应体积过大，被云函数、API 网关、CDN 这类中间层按 body 上限直接拒掉。大文件有三个办法：小 sleep；提高每心跳分块数；或者干脆走隧道直接传。

**Q: 如何最小化流量特征？**

为每次行动定制 C2 Profile：URI、Cookie 名、UA、响应头、GET/POST 分通道 transform 都能改。心跳进 Cookie，结果走 body，配合 sleep obfuscation 和 spawn_ppid 默认值。写完对照[[通信协议与加密|协议页]]的检测视角反向自查一遍。

**Q: BOF 与 PostEx 怎么选？**

短、轻、要输出，用 BOF（进程内，跑完就清）。长、重、要回传大工件，用 PostEx（独立宿主进程，有 watchdog，工件分块回传）。

**Q: 如何参与开发 / 贡献文档？**

Beacon 侧跑 `verify_all.bat` 三道门（重建测试工程、全量测试、sleepmask ABI 快照契约检查），必须全绿；ABI 变更要同步 TeamServer 和 sleepmask 模块。Client 侧前端 vitest 加 Go 测试；命令号表在客户端与 Beacon 之间互为镜像，改动必须全链路同步。TeamServer 源码未公开，问题与需求通过内部渠道反馈。

## Roadmap（根据代码骨架推断，供规划参考）

- DNS / mTLS / ICMP 监听器补全；TCP stager。
- 凭据库（credentials vault）与 loot 管理。
- Beacon 端 session_key 主动轮换策略。
- 服务端离线状态机与 kill date 支持。

---

*本 Wiki 初稿基于 2026-09 的代码状态整理：Beacon 与 Client 仓库源码（Client v1.0.0），TeamServer 以发布版行为为准。源码行号引用以现状为准。*
