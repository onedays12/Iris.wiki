# Payload 生成

TeamServer 生成 payload 的过程，说白了就是把监听器的 resolved 配置加密 patch 进 Beacon 模板的占位区，产出能直接用的 exe、dll 或 shellcode。入口有两个：客户端的 GenerateBeaconModal，或者 `POST /api/v1/payload/generate`。

产物的形态由两个参数决定：`stage_mode` 选 stagerless（一段式）还是 stager（两段式），`format` 选 exe / dll / bin 这类输出格式。本章按 stager、stage、stagerless、shellcode 四个概念展开。

## 请求参数

| 参数 | 取值 | 说明 |
|---|---|---|
| `listener_id` | 无 | 目标监听器（决定传输与 C2 配置） |
| `os` / `arch` | `windows` / `amd64`,`x86` | 客户端生成弹窗提供 Windows 与 Linux 两个目标选项；C-Beacon 仅支持 Windows（UI 注释），Linux 目标走 `Go-Beacon` 模板 |
| `format` | `exe` / `dll` / `bin` / `shellcode` / `c` | 输出形态 |
| `stage_mode` | `stagerless` / `stager` | staged 需监听器开启 stager 子服务 |
| `beacon_type` | `c`（默认）/ `go` | 模板族 |
| `ollvm` | bool | 仅 Windows amd64 C beacon，改用 `C-Beacon-Obf` 模板 |

## Stager

stager 是两段式投放里的先头投递物：一个小可执行文件，只做两件事——读自己身上 patch 进去的 STG2 配置块，然后去拉取真正的 Beacon（stage）并注入执行。

- 模板在 TeamServer 的 `static/stager_templates/`：`stager_windows_{amd64|32}.{exe|bin}`。TCP stager 没实现，staged 目前只走 HTTP、只支持 Windows 目标。
- 选 staged 模式生成时，TeamServer 把 STG2 配置块（284 字节：flags、callback_port、stage_max_size、read_chunk_size、exit_mode、callback_host[128B]、object_path[128B]）patch 进 stager 模板，stager 同时拿到 Stage URL。
- stager 拉取 stage 的地址是 `<base_uri>/<stg_id>/stage.bin`，`stg_id` 形如 `stg_` 加 32 位 hex。
- 条件不满足客户端当场拦：Listener 的 C2 Profile 没启用 HTTP Stager，选 Stager 模式就直接给警告（截图提示条）。此模式下 `format` 另有含义：exe 返回 PE stager、bin 返回 shellcode stager、c 返回 C 数组源码。

![生成弹窗选择 Stager 模式](images/05-01-stager-mode.png)

## Stage

stage 是等着被下载的完整 Beacon DLL，两段式的第二段：

1. TeamServer 按普通流程生成 DLL stage（TSCF 配置注入一样不少，见[下文](#tscf-配置注入)），落盘 `static/stages/<stg_id>/stage.bin`，带 manifest。
2. stager 子服务（监听器 profile 里 `stager.enabled: true` 才有）把文件挂在 `<base_uri>/<stg_id>/stage.bin`，等 stager 来取。
3. stager 执行时拉取 stage 并注入。

子服务不鉴权（详见[[监听器与 C2 Profile]]的警告），stage 还实实在在占着服务端磁盘——投放完成后记得删 stage，或者直接关掉 stager 监听器。

## Stagerless

一段式：payload 本身就是完整 Beacon，没有下载环节，默认推荐。配置注入同样走 TSCF（见[下文](#tscf-配置注入)）。对照 staged 的两段流量加落盘环节，stagerless 的投递面更干净：一个文件，落地即跑。

![生成弹窗选择 Stagerless 模式](images/05-02-stagerless-mode.png)

## Shellcode

PE 到 shellcode 的转换由自研开源库 [Convert2Shellcode](https://github.com/onedays12/Convert2Shellcode)（Go，MIT）完成，sRDI 思路：把 RDI loader stub 与 PE 拼成一段位置无关的字节。两条生成路径都走它：Beacon 生成弹窗里 `format` 选 `bin` / `shellcode`，TeamServer 把模板 PE 转成 shellcode 随 payload 返回；或者生成类型切"生成 Shellcode"，上传本地 PE（.exe/.dll）走 `POST /api/v1/payload/shellcode`：

- **loader 能力**：自己解析导入表、重定位、TLS callback 和节保护，可选抹掉映射后的 PE 头特征；
- **架构**：x64 / x86，arch 自动探测，但必须与输入 PE 一致；
- **布局**：`front` / `post` 两种，功能等价——front 把 bootstrap 和 RDI shellcode 拼在 PE 前面，post 把 bootstrap 写进 PE 起始位置、RDI shellcode 追加在后；
- **DLL 入口**：默认走 DllMain，也可以按导出名（自动算 ROR13 hash）或 hash 直调导出，导出名优先；
- **user_data**：hex 或文件二选一，原样传给 `Export(image_base, user_ptr, user_len)`；
- **限制**：.NET 程序集不支持；输入 PE 上限 20MB。

![生成 Shellcode 弹窗](images/05-03-shellcode-dialog.png)

## 模板矩阵

`static/beacon_templates/` 下有三套：

| 目录 | 产物 |
|---|---|
| `C-Beacon/` | `beacon_{http,tcp,smb}_{external,internal}_windows_{amd64,x86}.{exe,dll}` 共 16 个（http 仅 external，smb 仅 internal） |
| `C-Beacon-Obf/` | OLLVM 混淆的 amd64 模板 ×8 |
| `Go-Beacon/` | Go beacon 模板（不支持 external TCP） |

## TSCF 配置注入

发布构建的 Beacon 二进制里**找不到明文 C2 配置**：连接参数在生成 payload 时才写入，且是加密形态。三步：

1. 监听器 resolved 配置逐项 TLV 编码——URI、encrypt_key、sleep/jitter、sleep obfuscation、syscall 与 Gate 能力位、spawn_ppid、HTTP transform、SMB 管道名、TCP bind 参数等，每项一个 type-length-value；
2. 明文 TLV 用随机 32 字节 key 逐字节 XOR，封成 TSCF 配置块，头部带版本号和明文 CRC32；
3. 写进模板内 4096 字节、16 字节对齐的占位区 `g_BeaconProfilePatchSlot`，剩余空间补零。

结构大致长这样：

```text
监听器 resolved 配置
   │ ① 逐项 TLV 编码（每项一个 type-length-value）
   ▼
明文 TLV ────────────► 先算好 CRC32(明文)
   │ ② 随机 32B key 逐字节 XOR
   ▼
+--------+-------+------------+--------+---------+-----------------+
| "TSCF" | ver=2 | config_len | CRC32  | XOR key | 密文 TLV        |
| 4B     | 4B    | 4B         | 4B     | 32B     | config_len 字节 |
+--------+-------+------------+--------+---------+-----------------+
   │ ③ 原地写进模板
   ▼
Beacon PE 模板
+----------------------------------------------------+
| .text / .data / ...                                |
| .rdata: g_BeaconProfilePatchSlot（4096B，16 对齐）  |
|         └─ TSCF 配置块，剩余补零                    |
+----------------------------------------------------+
```

Beacon 启动后在 `.rdata` 定位占位区：XOR 解密、CRC 校验通过后重建 profile。没被 patch 过（调试构建）的话连接字段就是空的，Beacon 不会上线，同时也**不暴露任何 C2 指纹**。sleep obfuscation 开启时额外写一项 `CfgSleepImageLayout`（映像/`.text`/`.pdata` 布局，24 字节 ABI v2），PE 头被清理后掩码器也能定位映像。

## OLLVM 混淆

`build_obf_x64.bat` / `build_obf_templates_x64.bat`（ClangCL）启用 `-sub`（指令替换）和 `-split`（基本块拆分）。**实测 `-fla` 控制流扁平化必崩，`-bcf` 虚假分支不可靠**，所以默认不开。可以在函数上用 annotate 粒度控制（`annotate("sub"/"split"/"nosub")`）。环境里没有 OLLVM 就回退普通构建，不冒充混淆产物。

## OPSEC 建议

1. **投放方式**：首选 stageless——payload 本身就是完整 Beacon，不用像 staged 那样先投 stager 再下载完整体，exe、dll 都是 stageless。exe 直接执行，最省事；dll 自带 `RELoader` 加 DOS 头引导跳板，第一字节就是入口，整个文件当 shellcode 用，任何通用 reflective loader 都能接。
2. **构建保证**：静态链 kernel32 加 MT 运行库、无 manifest，winhttp、ws2_32 这些敏感库不进导入表；调试日志连格式字符串一起编译剔除。
3. **签名与 stage 清理**：payload 和 stager 都没有代码签名，投放时的签名与伪装由操作员自己负责。staging URL 的 `stg_id` 是一次性的，但子服务不鉴权，用完记得删 stage（关掉 stager 监听器）。