# BOF 与插件系统

Iris 的扩展有三层：BOF 跑进程内短任务，PostEx 跑注入式长任务，客户端插件把这两者封装成带表单的 GUI 动作。另外还有一个内嵌 MCP Server 支持自动化。Iris 的 BOF API 兼容 Cobalt Strike SDK 语义，绝大多数现成 BOF 不用改代码就能跑。想自己写 BOF，去[[BOF 开发指南]]。

## BOF 执行模型

- **载荷**：`[4B coffLen][coff][4B argsLen][args]`，入口符号 `go`（x64）/ `_go`（x86）。
- **加载器**（`src/bof/bof_loader.c`）：COFF 解析、节映射、GOT/BSS 处理、x64/x86 全套重定位；识别 `__ImageBase` 防止误判 BSS；跑完用 `BOFSECUREFREE` 擦掉内存。
- **执行模型**：每个 BOF 是一个 Job，有独立工作线程和 TLS runtime 注册表。**取消只支持协作式**：BOF 得自己轮询 `BeaconGetStopJobEvent`，没法硬杀。
- **输出**：回包统一带 `[1B type][payload]` 前缀。type 取值：`0x00 OUTPUT`、`0x1e OUTPUT_OEM`、`0x0d ERROR`、`0x20 OUTPUT_UTF8`。

### Beacon API（兼容层）

`BeaconOutput / BeaconPrintf / BeaconDataParse / BeaconDataInt / BeaconDataShort / BeaconDataLength / BeaconDataExtract / BeaconFormatAlloc / BeaconFormatPrintf / BeaconFormatInt / BeaconFormatToString / BeaconFormatFree / BeaconFormatAppend / BeaconFormatReset / BeaconIsAdmin / BeaconAddValue / BeaconGetValue / BeaconRemoveValue / BeaconGetStopJobEvent / BeaconWakeup`

### Beacon Gate API（Iris 扩展）

`BeaconVirtualAlloc / VirtualProtect / OpenProcess / OpenThread / ReadProcessMemory / WriteProcessMemory / GetThreadContext / SetThreadContext / ResumeThread / BeaconGateSleep / BeaconGateStatus / Enable|DisableBeaconGate`

这些调用经 `BofGateDispatch` 路由：模块带 Gate 导出时交给 Sleepmask 模块代执行（可选合成调用栈，仅 x64），掩码窗口内排队等窗口结束，没加载模块就直通真实 API。Linux 侧另有 ELF BOF（CGO，入口 `go`，仅 x64）。

> 要自己写 BOF 或 Sleepmask 模块 → [[BOF 开发指南]] 与 [[Sleepmask 模块开发指南]]（开发套件仓库 `BOF_template/`，可独立发布）。

## 插件系统（schema v3）

插件是客户端 `plugins/` 下的目录，里面放 `plugin.json`（`schema_version: 3`，未知字段直接报错，旧格式拒绝加载并提示迁移）、工件（`.o/.obj` BOF、PostEx DLL），可选 PostEx module manifest。

```jsonc
{
  "schema_version": 3,
  "id": "nanodump",
  "kind": "bof",                     // bof | postex
  "arch": "amd64",
  "label": { "zh": "内存转储", "en": "Nano Dump" },
  "os": ["windows"],
  "artifacts": { "amd64": "nanodump.x64.o" },
  "capabilities": {                  // 可省：省略时加载期按各 action 的 command_id 推导
    "command_ids": [70]              // 显式声明作为上限（收紧语义）
  },
  "actions": [{
    "name": "dump",
    "fields": [                      // 声明式表单 → typed args
      { "name": "pid", "type": "int32" },
      { "name": "dump_path", "type": "string" }
    ]
  }]
}
```

v3 相对 v2 只动两处。**去掉了 hashes**：不再做工件 sha256 校验（v2 时代 8 个插件要手抄 45 条 sha256，反而容易抄错），安全边界改由 capabilities 白名单加"插件目录来源可信"承担。**capabilities 可省**：省略时在加载期按各 action 的 command_id 推导补齐（BOF 默认 70、PostEx 固定 90）；显式声明仍作为上限。推导必须发生在加载期——派发时的越权判定依赖 Capabilities 非 nil 做 fail-closed，留空会把"加载失败"降级成"无限制命令通道"。

其余字段（id/kind/label/os/arch/requires_input）不做静默推导，必须显式声明——省几个字符的代价是出错时难以定位。

安全约束：工件路径不能逃出插件目录（路径逃逸检查）；只有 `ready` 状态的插件可以派发；PostEx 动作引用的 module 要过 manifest lint。

批量生成声明用脚手架：`npm run plugin:init`（扫 `bin/` 按文件名生成；对已有 manifest 只补新工件，不覆盖已有 action）。

## 内置示例插件

| 插件 | 功能 |
|---|---|
| `abe` | 浏览器取证 BOF（bookmark / extract / history / key） |
| `adduser` | SAMR / ADSI 添加用户 BOF |
| `execution-injection` | COM 文件操作、COM 任务、Askcreds、whoami 等 |
| `linux-elf-bof` | Linux x64 ELF BOF（支持 Beacon* API 全集） |
| `poolparty` | 线程池注入变体 2-8（TP_WORK/TP_WAIT/TP_IO/TP_ALPC/TP_JOB/TP_DIRECT/TP_TIMER） |
| `postex-template` | 反射 DLL spawn/inject 模板（postex ABI 2.1，named-pipe 传输） |
| `sctask` | 计划任务（wmi / rpc / com / shadow 五种 BOF） |
| `sleepmask` | 一键加载 Zilean / Ekko / Gargle 驻留 Sleepmask（命令 120/121） |

## MCP Server（自动化接口）

客户端内嵌一个 MCP HTTP 服务，只监听回环地址 `127.0.0.1:9333`，让 LLM Agent 或脚本驱动 Iris。23 个工具分 10 组：

| 组 | 工具 |
|---|---|
| 会话 | `get_client_status` |
| 事件 | `list_recent_events`（5000 条环形缓冲）、`wait_for_event`（since_seq / type_prefix / beacon_id / command_id 过滤） |
| 监听器 | create / list / edit / pause / resume / remove |
| Beacon | `list_beacons`、`send_beacon_command` |
| Payload | `generate_beacon` |
| 文件 | `upload_local_file`、`list_downloads`、`download_file` |
| 截图 | list / preview / download |
| 隧道 | 4 个管理工具 |
| 预览 | `preview_remote_file` |

几个设计要点。

GUI 和 MCP **共用一条 WebSocket**：FanoutEmitter 把每帧同时扇出到前端事件总线和 MCP EventSink。凭据随 GUI 会话同步，GUI 登出 MCP 就失能，MCP 不持久化账密。

命令号表和前端 `commands.ts` 做了机械互校（快照测试），防止多仓漂移。

配套脚本：`mcp_call.py`（极简 MCP 客户端）、`mcp_fire_bof.py`（发 BOF）、`mcp_fire_collect.py`（事件差集采集），还有 E2E 剧本 `mcp-e2e-chain.mjs`。
