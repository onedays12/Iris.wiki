# Sleepmask 模块开发指南

Sleepmask Kit（`BOF_template/sleepmask`，版本 4.0.0）是 Iris 的 Sleepmask 模块开发套件，地位对应 Cobalt Strike 的 Sleepmask Kit。模块是个 COFF 构件，在 Beacon 的睡眠窗口里接管整映像的内存掩码/解密循环，用 `sleepmask-load`（命令 120）加载驻留，`sleepmask-unload`（121）卸载后回退内置路径。Beacon 侧的背景见[[Beacon 概述]]的睡眠混淆节。

## 模块契约（ABI v4）

契约头在 `sleepmask-kit/contract/sleepmask_contract.h`。它和 Beacon 仓库的 `include/beacon_sleepmask.h` 是双副本，改 ABI 必须两边同时发。

| 导出 | 角色 |
|---|---|
| `smMask` | **必需**。执行整个"掩码 → 睡眠等待 → 解密"闭环 |
| `smUnmask` | 保留空桩：Beacon 可选解析，运行期不调用（官方模块仍导出，方便阅读） |
| `smGateCall` | 可选。工作窗口内代执行 BOF 的敏感 API（调用栈欺骗） |

契约细节：

- Beacon 按导出全名哈希解析（x86 剥 cdecl `_`），旧的 8 字符名已作废。
- **`smMask` 严格比对 `abi_version`**，旧版本模块直接被拒。ABI 的演进：v2 加了 `.pdata` 范围（`pdata_rva/size`）；v3 加了 syscall 下发四字段（SSN 表/计数/掩码）；v4 加了 Beacon 私有堆区间（`heap_regions/count`），睡眠窗口掩堆，工作窗口恒 0。
- **禁止 `__imp_BeaconXxx`**。loader 扫描符号表，命中就拒绝加载（回执 `beacon api import not allowed`）。Win32 能力一律走 `__imp_<DLL>$<API>` DFR。同样禁止 `go()` 入口、include `beacon.h`、自制节名 `.smstub`（spoof stub 放 `.data$s`）。
- `info.image_size == 0` 或 `SLEEPMASK_FLAG_DRY_RUN` 时跳过加密，只做等待（布局缺失的兜底，也方便联调）。
- `smMask` 返回值的语义：`0` 窗口超时；`1+n` 表示 `wait_handles[n]` 提前触发；`(DWORD)-1` 内部错误，Beacon 会自动 unload 并回退**内置掩码器**。模块内未捕获的异常由 Beacon 侧 SEH 守卫按 `-1` 处理。
- 模块只做掩码循环。不创建监听线程，不消费 gate 槽。调用栈欺骗由 `smGateCall` 在**工作窗口**的当前线程完成（掩码窗口里 `gate_slot == NULL`）。

## 三个官方实现（`sleepmask-kit/`）

掩码对象是 `[[Beacon 概述|image_base, image_base+image_size)` 内所有已提交页，减去 `.pdata` 所在页（保住异常展开）——这是模块相对内置掩码器的优势：内置的执行链困在被掩的映像里，只敢掩非代码页（见[Beacon 概述]]）。ABI 4 起睡眠窗口还会掩 Beacon 的私有堆。切分方式：逐 `VirtualQuery` 自然区域，**每段独立随机 16 字节密钥**。

加解密代码都在映像外的私有分配里跑（`VirtualAlloc` 独立开一块；早先版本把驻留映射践踏进 `FontSub.dll`，后来整套移除，现在一律私有分配），所以不需要"跳出被加密映像"的 `NtContinue` 上下文链，窗口驱动只管按时唤醒。

三个模块只在"窗口驱动"上不同：

| 模块 | 窗口驱动 |
|---|---|
| `gargle_sleepmask` | 当前线程直接跑掩码循环 + 常规 wait 分片（200ms） |
| `ekko_sleepmask` | `RtlCreateTimerQueue/RtlCreateTimer` 定时器窗口，窗口结束 `SetEvent` 唤醒，队列删除即结束 |
| `zilean_sleepmask` | `RtlRegisterWait` 一次性等待对象；首次使用前**预热线程池**（worker 是惰性创建的，若在掩码窗口内首次创建会因解析密文 PE 头而崩） |

> ⚠️ **窗口驱动铁律：掩码窗口内不得创建线程。** 新线程初始化要过 `LdrInitializeThunk`，它会解析主映像 PE 头的 TLS 目录，而掩码之后头是密文，线程创建直接报 `STATUS_INVALID_IMAGE_FORMAT (0xC000007B)`。所以 ekko/zilean 的定时器和等待对象必须在 `SmMaskAll` **之前**、映像还是明文的时候建立。违例的表现是：模块加载成功，第一个睡眠窗口返回 -1，Beacon unload 模块，之后永久明文。

## 加密接口契约（社区替换点）

掩码核心只通过两个接缝碰加密（`common/sm_crypto.h`），换实现**不用改任何掩码代码**：

```c
BOOL SmCryptoKey(BYTE* out, ULONG len);                  /* 生成密钥材料 */
BOOL SmCryptoCrypt(BYTE* data, SIZE_T len,
                   const BYTE* key, ULONG keylen);       /* 原地对称加解密 */
```

默认实现：`SystemFunction036`（RtlGenRandom）出密钥，`SystemFunction032`（RC4 原地对称）加解密。实现者要守五条规矩：

1. **原地对称**：同函数同密钥再跑一遍，必须还原。
2. **纯计算**：不得分配内存。掩码窗口内失败路径没有释放机会。
3. **不新增加载期导入**：每加一条导入，模块的 EDR 可见加载面就多一条。想做到"掩码窗口内零加密 API"（比如内嵌 ChaCha20），把两条 `ADVAPI32$` DFR 删掉就行，之后模块的导入面只剩 `KERNEL32$VirtualProtect` 一条。
4. 禁 Beacon 符号（loader 直接拒载）。
5. **失败语义 fail-open**：返回 FALSE，掩码层回滚本区域、放弃本轮。宁可明文睡眠，不允许崩在掩码窗口里。

替换三步：编辑默认实现区，跑 `build_smoke.bat`（启动即跑 `SmCryptoSelfTest`：对称性、原地、错钥、RNG 活性），再 `build_sleepmask.bat` 重编加 `sleepmask-load` 验证一个睡眠周期。**自测不过的实现禁止上 Beacon**：密文还原不出来，Beacon 直接崩。

## 调用栈欺骗（`common/sm_spoof.h`）

三个模块共用一份合成帧实现，算法对齐 LoudSunRun / SilentMoonwalk / VulcanRaven 这一脉：

1. 从 PEB 解析 `ntdll`/`kernel32` 基址，自行解析 `.pdata`，取 `BaseThreadInitThunk`/`RtlUserThreadStart` 过完 prologue 的地址。
2. 累加 `UNWIND_INFO` 栈帧大小（`PUSH_NONVOL`/`ALLOC_SMALL`/`ALLOC_LARGE`）。
3. 在 ntdll `.text` 扫描带合法 `RUNTIME_FUNCTION`、无帧指针的 `jmp [rbx]` gadget，建候选池。每个 gadget 绑定自己的帧大小，运行时轮询选择。
4. 在当前线程真实栈上铺帧：`sub rsp,0x200` 加 `push 0` 截断 unwind，再铺 `RtlUserThreadStart → BaseThreadInitThunk → gadget`。目标 `ret` 落到 gadget，加回位移跳回原返回地址。

效果：从目标 API 向上做 `RtlVirtualUnwind`，只能看到 `gadget → BaseThreadInitThunk → RtlUserThreadStart`，Beacon、BOF、模块自身都不在链上。睡眠窗口的等待 API 统一经 `SmWaitSpoofed` 执行（栈卫生 P2）。栈指针清零（spoil）由宿主在 `SleepmaskModuleWait` 层做，**不要在模块等待循环里自己扫栈**：扫描起点之上是 smMask 帧的解密账本，清零之后就还原不回来了。

约束：仅 x64（x86 下 Gate 直调，只有宿主侧 spoil 生效）；gadget 池为空这类前置不满足时回退直调，功能不受影响，只是这次没有假栈。stub 放 `.data$s`，首次写入后用 `VirtualProtect` 把所在页提成 RX。

**已知残余（写明，不静默）**：parked 无令牌的 Beacon 线程（比如 tunnel worker）栈上仍有 Beacon 帧；Hunt-Sleeping-Beacons 这类工具对 `jmp [非易失寄存器]` gadget 有模式 IOC；x86 没有合成帧；掩码窗口内异常即致命。

## 构建与契约工具链

```cmd
cd sleepmask-kit
build_sleepmask.bat          :: 双架构构建 gargle/ekko/zilean + boflint(-no-entry) 门禁
build_smoke.bat              :: 调试壳冒烟（DRY_RUN 掩码 + 启动即跑 SmCryptoSelfTest）
tools\check_contract.py      :: ABI 快照自洽（可选 SLEEPMASK_PEER_HEADER 交叉比对 Beacon 头）
tools\check_exports.py       :: 导出面检查（防泄漏非契约导出）
```

新建模块用 **VS 向导**：`vs_template_sleepmask/` 打包 zip 放进 ProjectTemplates（`sync_vs_template_sleepmask.py` 从 kit 同步，`pack_vs_template_sleepmask.ps1` 打包）。注意向导生成的空模块**只 wait、不加密**，只是个骨架，不能当运营产物下发。要下发就编 `reference/gargle_sleepmask`，或者自己实现掩码循环（`#include "../common/sm_common.h"`）。

**改 ABI 的五步同步流程**（Beacon 和 kit 各持副本，源码树互不依赖）：

1. 改 Beacon 头和 Beacon 快照，跑 `python Beacon/tools/check_contract.py`。
2. 同步 kit 副本和 kit 快照，跑 `python sleepmask-kit/tools/check_contract.py`。
3. 可选：`SLEEPMASK_PEER_HEADER` 指向对方头做交叉比对。
4. `python sync_vs_template_sleepmask.py` 同步向导模板。
5. 重新 zip 向导模板到 ProjectTemplates。

## 部署要求

- TeamServer 用命令 120/121 下发和卸载。掩码窗口在下一个睡眠周期生效。
- 前提是 profile 的 `sleep_layout` 已由 TSCF patch 提供（TLV `CFG_SLEEP_IMAGE_LAYOUT(300)`，24 字节布局 blob，含 `.pdata` 范围），见[[通信协议与加密|通信协议]]的 TSCF 一节。
- x86 `.o` 和 x64 一样能加载（x86 Beacon 的睡眠窗口已打开；Gate 假栈仅 x64）。运营 `plugin.json` 目前只挂 amd64（客户端 `sleepmask` 插件一键加载 Zilean/Ekko/Gargle，见[[BOF 与插件系统|插件系统]]）。
