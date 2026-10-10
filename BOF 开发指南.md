# BOF 开发指南

Iris 的 BOF 开发框架（`BOF_template/bof`，SDK 版本 3.2.0）有个特点：同一份 C 源码支持三种运行模式。VS 里断点调试跑 Console EXE，bat 编译出 `.x64.o`/`.x86.o`，最后给真实 Beacon 加载执行。这个仓库可以独立发布，不依赖 Beacon 源码树。Beacon 侧的执行模型见[[BOF 与插件系统]]。

## 三种运行模式

| 模式 | 方式 | 产物 |
|---|---|---|
| VS Debug | `TemplateBof.sln` → **DebugExe** 配置 → F5 断点调试 | `bin/<name>_debug.exe`（+ `_x86`） |
| VS 构建 BOF | **BofBuild** 配置 | `bin/<name>.x64.o` + `bin/<name>.x86.o` |
| bat 编译 | `build_bof.bat <name>`（自动过 boflint 门禁） | 同上 |

> `BofBuild` 是构建配置，不是可执行配置。按 F5 只会提示输出文件位置，不会去"运行" `.o`。

新建 BOF：

```cmd
new_bof.bat my_bof                    :: 简单模式：只创建源文件
new_bof.bat my_bof --with-sln         :: 完整模式：独立项目（.sln/.vcxproj/sdk/bat）

:: 参数骨架：生成 go() 参数解析代码 + plugin.json 清单片段（顺序强一致）
new_bof.bat dump_fav --fields "browser:select user_data:string kill:select"
new_bof.bat grab --fields "pid:int:required path:string:required"
```

字段类型：`string|select|path` 对应字符串，`int|number|int32` 对应 int，`short` 对应 short，后面加 `:required` 拒绝空值。生成的 `<name>.plugin.json` 是插件动作片段。注意：模板当前生成的片段还是 **schema v2**（`gen_fields.ps1` 里 `schema_version = 2`），而客户端只接受 v3——粘进插件前需手工把 `schema_version` 改为 3、去掉 `hashes`、按需补 `capabilities`（规则见[[BOF 与插件系统|插件系统]]），或等模板跟进 v3。

## SDK 组成（`sdk/`）

| 文件 | 职责 |
|---|---|
| `beacon.h` | Beacon API 声明（与 Beacon 仓库 `include/beacon_bof.h` 同步，`tools\sync_beacon_api.bat` 校验） |
| `bof_imports.h` | DFR 导入聚合头；`imports/` 按 DLL 分组（kernel32/advapi32/ntdll/ole32/bcrypt/crypt32/user32/shell32） |
| `bof_import_local.h` | `BOF_IMPORT` 宏：单个 BOF 临时声明 WinAPI，不改公共头 |
| `bof_utils.h` | BOF-safe 标准库：`bof_memcpy/bof_strlen/bof_strcmp...` 原语、字符串/路径/格式化/JSON 缓冲/文件读取 |
| `bof_dirwalk.h` | 按层递归目录遍历（无 static 状态） |
| `bof_lockread.h` | 句柄复制读取被锁定文件 |
| `bof_sqlite.h` | 只读 SQLite 文件 walker（不依赖 sqlite3） |
| `bof_debug.h/c` + `bof_pack.h/c` | Debug mock 层与 Debug 参数打包器（EXE 模式用） |

本地导入这么写：

```c
BOF_IMPORT(BOOL, KERNEL32$CreateHardLinkW, CreateHardLinkW,
    (LPCWSTR newFile, LPCWSTR existingFile, LPSECURITY_ATTRIBUTES sa),
    (newFile, existingFile, sa))
BOF_IMPORT_VOID(KERNEL32$Sleep, Sleep, (DWORD ms), (ms))
BOF_IMPORT_CC(LONG, NTAPI, NTDLL$NtClose, NtClose, (HANDLE h), (h))   // 非 WINAPI 约定
```

## Beacon API 面

完整清单在模板的 `docs/BEACON_API_COMPAT.md`。在 Cobalt Strike SDK 语义之上，有几块值得知道。

**Gate API 14 项**（v3.2 起，对齐 Cobalt Strike 4.10+ 官方 bof_template）：`BeaconVirtualAlloc/VirtualProtect/VirtualFree/VirtualQuery`、`BeaconOpenProcess/OpenThread/CloseHandle`、`BeaconRead/WriteProcessMemory`、`BeaconGet/SetThreadContext`、`BeaconResumeThread`、`BeaconEnable/DisableBeaconGate`。

**irisC2 扩展两项**：`BeaconGateSleep` 让 Sleep 经 Gate 分发，模块加载时停驻在合成帧假栈上，可以拿来验证调用栈欺骗的效果。`BeaconGateStatus` 返回位掩码：bit0 模块已加载、bit1 导出了 smGateCall、bit2 bypass。骗栈生效的条件是 bit0+bit1 且无 bit2。

**与 Cobalt Strike 的有意偏离**（接第三方生态时要注意）：

- **D1**：args 数值字段用**小端**，CS 用大端。irisC2 打包端和解析端两端自洽，经 `BeaconDataInt/Short` 读取无感知。
- **D4**：BOF 输出 wire 是 `[1B callback type][payload]`，对 BOF 源码透明。

参数格式：`[4B 总长度头][4B 字符串长度][字符串字节]...`。`BeaconDataParse` 会自动跳过总长度头。

## 编码规范（关键陷阱）

Loader 按 CS BOF 风格加载 COFF，硬性约定有四条：入口必须是 `VOID go(PCHAR args, INT len)`（x86 下符号呈现为 `_go`）；WinAPI 一律走 `DLL$Function` DFR 导入；不依赖 CRT、默认库、security cookie、异常运行时（编译用 `/Zl` `/GS-`）；不要跨架构加载。

下面几个陷阱最容易踩。

**CRT 调用**。`memcpy/strlen/printf/malloc...` 全部禁用，统一换 `bof_utils.h` 的替代品，内存用 `KERNEL32$HeapAlloc/Free`。特别提醒：**不要手写拷贝/填充循环**。`/O1 /Oi` 下 MSVC 会把"长得像 memcpy 的循环"直接优化成 CRT 调用，产物里就多了 UNDEF 符号。`bof_utils.h` 用 `volatile` 指针访问内存，编译器没法做这个改写。

**栈帧超过 4KB**。会触发 `__chkstk` UNDEF 符号，加载直接失败。单函数局部缓冲控制在 4KB 以内，更大的用堆。**`_alloca` 和 VLA 都别用**，动态栈分配躲不掉探测调用。`build_bof.bat` 已经加了 `/Gs99999999` 兜底。

**文件作用域 `static const` 数组**。会进 COMDAT `.rdata`，通过 `__ImageBase`（UNDEF 符号）寻址。编译干净，加载失败。对策：表移进函数内、改成计算函数、或者指针表在函数内逐个赋值。

**全局变量**。Loader 每次执行都会分配 BSS，但别把它当跨任务的持久存储。后台线程也别在 `go()` 返回之后再去碰 BOF 的栈和 BSS。

**x86 relocation addend**。Iris Loader 支持 `REL32/DIR32/DIR32NB` 本地符号 addend，MIDL 生成的 RPC stub 能正常跑。但其他 Loader 不一定。如果 boflint 输出了 `[INFO] relocation addend present`，而目标是 CS 或第三方 Loader，就得实测。

输出用 `BeaconPrintf(CALLBACK_OUTPUT, ...)` 和 `BeaconPrintf(CALLBACK_ERROR, ...)`。callback 常量：`CALLBACK_OUTPUT 0x00`、`CALLBACK_OUTPUT_OEM 0x1e`、`CALLBACK_ERROR 0x0d`、`CALLBACK_OUTPUT_UTF8 0x20`。

## boflint 与构建门禁

`tools/boflint/`（Go 写的，源码加预编译 exe）是 BOF 合规检查器。`build_bof.bat` / `build_examples.bat` 构建后自动运行，**检查不过，构建就算失败**。它查危险 UNDEF 符号（`__security_cookie`、`__chkstk`、`_malloc/_printf/_memcpy` 这些 CRT 符号、`__ImageBase`）、`__imp_Beacon*` 违规导入、入口符号等，报错时还给修复提示。

```cmd
boflint bin\your_bof.x64.o        :: 也可对任意 .o 单独运行
tools\sync_beacon_api.bat         :: 校验 SDK 与 Beacon 主仓库 API 同步
```

Debug EXE 能暴露编译错误和参数打包问题，但**不能**证明目标 Loader 兼容。发布前的动作是固定的：`build_bof.bat`，`boflint`，然后在真实 Beacon 上跑一遍。

## Debug 参数系统

Debug EXE 支持类型化参数，和 Beacon API 一一对应：

```cmd
bin\template_bof_debug.exe --str hello --int 123 --short 7 --hex 414243 --file payload.bin
```

| 标志 | 对应 API |
|---|---|
| `--str` / `--hex` / `--file` | `BeaconDataExtract` |
| `--int` | `BeaconDataInt` |
| `--short` | `BeaconDataShort` |

## 示例集（`examples/`，双架构产物在 `bin/examples/`）

| 示例 | 演示 |
|---|---|
| `hello` | 最小 BOF |
| `args` | string/int/short 参数解析 |
| `format` | BeaconFormat 用法 |
| `file_basic` | CreateFile/ReadFile/WriteFile |
| `registry_read` | ADVAPI32 注册表 API |
| `admin_check` | BeaconIsAdmin |
| `cancel_loop` | BeaconGetStopJobEvent 取消长任务 |
| `com_basic` | CoInitializeEx/CoCreateInstance |
| `std_demo` | SDK 验收：bof_utils/bof_dirwalk/bof_lockread/bof_sqlite（x64 only） |
| `bss_check` | loader BSS/.data/.rdata 语义探针（配 `docs/BSS_SEMANTICS.md`） |
| `gate_demo` | Gate API 全周期（alloc→write→protect→query→read→free 加开关） |
| `gate_spoof_probe` | `BeaconGateSleep` 假栈观察：调试器回溯 BOF 线程栈验证合成帧 |

## VS 项目模板

把 `vs_template/` 打包成 zip，复制到 `%USERPROFILE%\Documents\Visual Studio 2022\Templates\ProjectTemplates\`。之后 VS"新建项目"向导就能创建 BOF 工程。`sync_vs_template.py` 负责同步，`pack_vs_template_bof.ps1` 负责打包。

更多细节在模板仓库 `bof/docs/` 下：`BUILD.md`（编译）、`DEBUG.md`（调试）、`BOF_CODING_GUIDE.md`（编码规范全文）、`BSS_SEMANTICS.md`（loader 存储语义实测）、`TROUBLESHOOTING.md`（常见问题）。
