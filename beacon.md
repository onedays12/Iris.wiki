# Beacon 概述

Beacon 是 Iris 的 implant：一个无 CRT 依赖、纯 C17 写的异步代理，在目标主机上执行任务、维持通信、承载扩展。这篇讲它的形态、运行模型和 OPSEC 能力。想查某条命令的用法，去[[命令参考]]。

## 形态与构建产物

同一个 vcxproj 通过配置矩阵产出 16 种模板（x86/x64 × exe/dll × 4 种传输），MSBuild 属性 `InternalTransport` / `ExternalTransport` 负责切换：

| 产物 | 传输 | 场景 |
|---|---|---|
| `beacon_http_external_windows_*` | HTTP(S) 回连 TeamServer | 主通道 |
| `beacon_tcp_external_windows_*` | TCP 帧回连（可 TLS） | 非 HTTP 出口 |
| `beacon_tcp_internal_windows_*` | TCP bind，等父级 `connect` | 内网横向 |
| `beacon_smb_internal_windows_*` | SMB 管道，等父级 `link` | 内网横向、流量不出主机 |

形态上有两种。**DLL** 的主循环从 `DllMain` 启动；反射加载靠 `RELoader` 导出函数，模板准备阶段的 PatchBeacon 工具（Beacon 仓库 `tools/patch_reflective_stub/`）还会在 DOS 头空闲区补一段跳进 `RELoader` 的引导 stub，所以文件从第一字节起就能执行。x86 DLL 必须在 x86/WOW64 进程里加载。**EXE** 可以独立进程运行，也能当 migrate / PostEx 的 spawnto 宿主。

编译上的特点：C17、`/utf-8`、静态 MT 运行库、`MinSpace` 优化、无异常处理、无 manifest，只链 `kernel32.lib`。

## 运行模型

```
初始化: 解析 TSCF 配置槽 → 构建 profile
       ↓
主循环（按传输路由 AgentRunExternalHttp / ... / InternalSmb）:
  1. 心跳构造: beacon_id + session_key + metadata(os/arch/host/user/ip/pid/is_admin/acp/sleep/jitter)
  2. AES-256-GCM 加密 → 按 transform 装入 HTTP Cookie 或 TCP 帧
  3. 响应 → 解密任务批 → 逐条 CommandDispatch
  4. outbox 批量收集结果/文件块/隧道数据 → 下一次心跳一次发出
  5. 等待 sleep_ms + rand%(jitter+1)*sleep_ms/100（SleepCalculateWithJitter）
     多路可唤醒: external 挂 wake_event；internal 子 beacon 还挂上游 IO 事件，
     父级/子通道一来数据立即醒
     ≥1000ms 且开启 sleep obfuscation 时，整段等待进入掩码窗口——子 beacon 同样如此:
     等待句柄原样传给掩码器，内存密文状态下事件照样触发提前解密还原
```

心跳之间的等待不是死睡，是可唤醒的多路等待：BOF 调 `BeaconWakeup` 能立刻要一次心跳把结果交上去，级联通道的 IO 事件也挂在等待列表里，子通道一来数据主循环马上醒。internal 子 beacon 走的是同一套等待与掩码路径——掩码窗口覆盖它的整段等待，上游 IO 事件作为 `wait_handles` 传给掩码器，平时内存同样是密文，来活或到点才短暂还原。但操作员的命令不在唤醒源里——命令只能搭下一次心跳响应下来，交互延迟跟着 sleep 周期走（级联链上还要叠加父级的 sleep）。要跟手就把 sleep 调小，或者换 `http-interactive` profile（sleep 100ms）。

## OPSEC 能力

### API 隐匿

API 全部动态解析：PEB 遍历加 Seeded FNV-1a 哈希。`winhttp / ws2_32 / iphlpapi / bcrypt / secur32 / user32 / gdi32 / ole32` 都不进 IAT。BCrypt 调用运行时哈希解析，进程注入相关的 `Nt*` API 同样动态解析。

发布构建的 `.rdata` 里没有 IP、URI、密钥、Cookie 前缀这些残留（TSCF 运行时解密）；调试日志连格式字符串一起编译剔除。

### 内存卫生

全部分配走私有堆 `BcHeap`：分配归因明确，睡眠掩码可以精确覆盖堆残留（ABI v4 把堆区间下发给掩码器，睡眠窗口掩堆、工作窗口恒 0）。BOF 跑完立即用 `BOFSECUREFREE` 擦除自身内存；Beacon 退出时 `ContextFree` 把 session_key 和根密钥从内存里抹掉。

进程创建方面，shell、powershell、migrate 宿主、PostEx 宿主一律 `CREATE_NO_WINDOW`（migrate/PostEx 的宿主还挂 `CREATE_SUSPENDED`），不弹控制台窗口，输出走管道回收。

### 睡眠混淆（Sleep Obfuscation）

睡眠超过 1000ms 且开启混淆时，Beacon 进入掩码窗口：把内存按连续段加密（每段独立随机密钥，走 `SystemFunction032`），睡完再解密恢复。加密范围按实现路径分两档：

1. **内置掩码器（默认）**：只掩非代码页——`.data`/`.rdata` 这些，敏感字符串、会话密钥和配置正落在上面。`.text` 整段和 `.pdata` 保持明文原保护：掩码窗口内调用链还要在代码页上取指，密了任何一页就取指崩。
2. 可加载的 Sleepmask COFF 模块：`sleepmask-load` / `sleepmask-unload`。客户端的 `sleepmask` 插件可以一键加载 Zilean / Ekko / Gargle。模块本体跑在映像外的私有内存里，不用给执行链让路，掩的是**整个映像**（减 `.pdata`，保住 SEH 展开），代码页也在内，覆盖面比内置大。
3. **Beacon Gate**：模块加载后，BOF 和注入路径的敏感 API 由模块代执行并垫合成调用栈——它独立于掩码窗口工作，详见下文[堆栈欺骗](#堆栈欺骗)一节。

堆残留每条路径都覆盖：所有分配走私有堆 `BcHeap`，堆区间由 payload 下发给掩码器（ABI v4）；掩码窗口期间私有堆整个被 `HeapLock` 冻结，免得其它线程在掩堆期间写堆、读到密文元数据——掩码窗口期间的堆在 VMMap 里已经是整片密文：

![掩码窗口期间的私有堆（VMMap + hex，整片密文）](images/06-01-mask-window-heap-encrypted.png)

掩码窗口和后台任务互斥：BOF 这类作业持令牌时窗口推迟，普通等待按 1 秒切片重试，任务一结束剩余睡眠时间立即交给掩码器，不用等下一个心跳周期。

> 模块开发者（ABI 契约、掩码策略、调用栈欺骗、加密替换点）→ [[Sleepmask 模块开发指南]]。

#### 内存视图实测

内置睡眠混淆后的 beacon 内存视图——代码页与 PE 头保持明文，正是"内置只掩非代码页"：

![内置掩码开启后的内存视图，PE 头与代码页明文](images/06-02-builtin-mask-header-plain.png)

对照，不开启内置睡眠混淆：

![未开启混淆，整映像明文](images/06-03-no-obf-memory-view.png)

动态加载 Sleepmask 模块后的 beacon 内存视图：

![加载 Sleepmask 模块后的内存视图](images/06-04-module-mask-memory-view.png)

即使通过反射加载的 Beacon，也能正确定位映像基址并加密自身。为了观察方便，使用 `sleep` 命令时 Beacon 会输出自身基址：

```text
17:04:27 ❯ sleep 5000 10
17:04:27 [*] 正在下发 SleepTime 配置...
17:04:27 [*] SleepTime 已下发。
17:04:28 [*] Sleep policy updated: Interval=5000ms, Jitter=10%, hInstance=0000021EA5910000
```

stager 样例，不启用内置混淆（整映像明文）：

![stager 未启用混淆，整映像明文](images/06-05-stager-no-obf.png)

动态加载 Sleepmask 模块后——整映像连 MZ 头一起加密：

![stager 加载 Sleepmask 模块后整映像密文](images/06-06-stager-module-mask.png)



### 堆栈欺骗

- **动机**：EDR 栈回溯看的是返回链，BOF 直接调 API 时栈上全是 Beacon 帧。堆栈欺骗把当前线程的真实栈垫成一串合法的系统帧，回溯只能看到系统起源；
- **两个消费点**（都在 Sleepmask 模块侧）：Beacon Gate 代执行（`smGateCall` 在当前线程垫帧）和掩码窗口的等待（`SmWaitSpoofed`）。内置掩码器路径没有合成帧——宿主不带 stub 发射器（保持 kit / 宿主源码树边界），只做宿主侧裸栈清理：把栈上落在 Beacon 映像范围内的指针 save+zero，睡眠期间扫描器在栈上找不到 Beacon 指针，窗口结束前还原；
- **算法**（对齐 LoudSunRun / SilentMoonwalk 一脉）：PEB 解析系统模块、取 `BaseThreadInitThunk` / `RtlUserThreadStart` 过完 prologue 的地址 → 累加 `UNWIND_INFO` 帧大小 → ntdll `.text` 扫 `jmp [rbx]` gadget 建候选池（每个绑定帧大小，运行时轮换）→ 真实栈铺 `RtlUserThreadStart → BaseThreadInitThunk → gadget` 三级帧，`sub rsp,0x200` 加 `push 0` 截断 unwind；
- **效果**：从目标 API 向上做 `RtlVirtualUnwind`，只看得到 `gadget → BaseThreadInitThunk → RtlUserThreadStart`，Beacon、BOF、模块自身都不在链上；
- **边界与残余**：仅 x64（x86 Gate 直调，只有宿主侧 spoil 生效）；gadget 池为空等前置不满足时回退直调，功能不受影响，只是这次没有假栈；parked 无令牌的 Beacon 线程（如 tunnel worker）栈上仍有 Beacon 帧；Hunt-Sleeping-Beacons 这类工具对 `jmp [非易失寄存器]` gadget 有模式 IOC；spoil 生效期间本线程没有 SEH 展开路径，掩码窗口内异常即致命。代执行时是否由模块发射间接 syscall，由 `gate_syscall_group` / `gate_syscall_mask` 决定（见[[监听器与 C2 Profile]]的 Gate 能力位掩码一节）。



两个消费点的实测：写了一个把 sleep 纳入 Gate 代理执行的调试 BOF（gate_spoof_probe），加载/卸载模块对比调用栈。

**第一个消费点：Beacon Gate 代执行。** 加载 Sleepmask 模块后，BOF 线程停在 SleepEx 上时栈上只剩 4 帧——`SleepEx` 之上直接是 ntdll 里的 gadget（回溯在此截断），Beacon、BOF、模块的帧全部消失：

![加载模块后 SleepEx 调用栈，假栈生效](images/06-07-gate-spoofed-stack-loaded.png)

卸载 Sleepmask 模块后，同一位置真实栈原形毕露，`GateInvoke → SleepmaskExecute → GateExecute → BofGateDispatch → BeaconGateSleep` 一路可见：

![卸载模块后 SleepEx 调用栈，Beacon 帧全暴露](images/06-08-gate-real-stack-unloaded.png)

**第二个消费点：掩码窗口的等待。** 主循环的等待线程同理。未加载模块时，整条 `BeaconSleep → AgentRun → WinMain` 链一目了然：

![未启用模块，主循环等待栈全帧可见](images/06-09-wait-real-stack-no-module.png)

加载 Sleepmask 模块后，等待线程只剩 `NtWaitForSingleObject → gadget → BaseThreadInitThunk → RtlUserThreadStart` 五帧：

![加载模块后，等待线程只剩合成帧](images/06-10-wait-spoofed-stack-loaded.png)

模块侧实现细节与完整残余清单见[[Sleepmask 模块开发指南]]的调用栈欺骗一节。



### 间接 Syscall（宿主解析，模块发射）

分工是"宿主解析，模块执行"：Beacon 负责 SSN 解析——`recycled_gate → halos_gate → x86_ssn → native` 逐级兜底，解析出的 SSN 表经 `SleepmaskInfo`（ABI v3）连同能力位掩码下发给 Sleepmask 模块；宿主自身的 NT 槽位保持真实 ntdll 导出，不做 stub 注入。发射在模块侧：首次进入导出时把 SSN 表拷进自身映射（掩码窗口内宿主映像是密文，读不了全局），按 GateApi 组 thunk——x64 用 ntdll `.text` 里随机选的 `syscall;ret` gadget（发射时选一次，之后整页只读），x86 走 `KUSER_SHARED_DATA.SystemCall` 的 WOW64 同款机制；Win32→NT 翻译 wrapper（VirtualAlloc→NtAllocate 这套）保持 Win32 返回值语义。合成假栈仅 x64，x86 Gate 直调；没加载 Sleepmask 模块时敏感调用直通真实 API。

哪些 API 允许发射 syscall，由 C2 Profile 的 `gate_syscall_group` / `gate_syscall_mask` 决定，详见[[监听器与 C2 Profile]]的 Gate 能力位掩码一节。控制台 `syscall on|off` 热切换的也是这条路：开关只改下发的能力位掩码（模块每次 Gate 调用重读），off 时当场回退普通 API 调用，不用重载模块。

### PPID 欺骗

shell、PostEx、migrate 的进程创建统一走 `STARTUPINFOEX + PROC_THREAD_ATTRIBUTE_PARENT_PROCESS`，把子进程的父进程指向指定目标。进程树、任务管理器、Sysmon 用户态视角看到的父进程都是假的；失败自动回退普通创建。

假父进程可以指定，有三种方式，单次请求的优先级高于全局：

| 方式 | 时机 | 取值 |
|---|---|---|
| C2 Profile 的 `spawn_ppid` 字段 | 生成 payload 时预设 | 进程名（默认 `explorer.exe`）或数字 PID。写进程名时，Beacon 启动后按名查一次 PID |
| `spawn_ppid [pid]` 命令（命令 110） | 运行中随时改 | 数字 PID；不带参数查询当前值，传 0 关闭欺骗 |
| PostEx / migrate 的单次任务参数 | 单个任务临时生效 | 协议层为单个迁移/PostEx 请求单独指定，优先级最高 |

实测：`shell ping 192.168.18.1 -t` 派生的 cmd.exe，属性框里主进程显示的是 explorer.exe（红框）：

![PPID 欺骗实测，cmd.exe 主进程为 explorer.exe](images/06-11-ppid-spoof-cmd-parent.png)

边界：只伪造血缘，不伪造 token，把父设成 winlogon 不会因此拿到 SYSTEM。profile 里写进程名时只在启动时解析一次，目标进程退出后欺骗即失效，用 `spawn_ppid` 重新指定一个活着的 PID 即可。



### 设计取舍（明确不做的事）

**不 patch ETW**，不做模块践踏。理由是保持行为可控和稳定，规避能力交给操作员和扩展模块（Havoc 也是类似立场）。

## 扩展入口

| 入口 | 载荷 | 进程内 | 典型用途 |
|---|---|---|---|
| **BOF**（命令 70） | COFF | 是（任务线程） | 凭据、信息收集、提权这类短任务 |
| **PostEx**（命令 90） | 反射 DLL | 否（注入 spawnto 进程） | 长任务：monitor、截图流、大工件回传 |
| **Sleepmask**（命令 120/121） | COFF 驻留 | 是（睡眠窗口） | 内存掩码 + Gate 代执行 |

BOF 兼容 Cobalt Strike SDK 语义（`BeaconOutput / BeaconDataParse / BeaconFormat* / BeaconAddValue ...`），另有 Iris 扩展的 Gate API。PostEx 经命名管道回传结构化帧（TEXT/ERROR/METADATA/PROGRESS/ARTIFACT/DONE，ABI v2.1），支持协作式取消和 watchdog（max_runtime / idle_timeout）。

## 已知行为边界

没有内置 `mimikatz` / `execute-assembly` / `inject` 这类独立命令。凭据和注入能力由 BOF、PostEx、`migrate` 承载，能力不缺，形式和 Cobalt Strike 不同。

没有持久化机制、没有 kill date、没有代码签名。

隧道时延受心跳周期约束；级联帧无多路复用；BOF 取消只支持协作式。细节见[[已知限制与 FAQ|已知限制]]。
