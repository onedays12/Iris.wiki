# 操作员客户端

Iris Client 是基于 Wails v3（Go 加 Vue 3）的跨平台桌面客户端，也是操作员和 TeamServer 交互的主要界面。当前版本 1.0.0，Windows 出 NSIS 安装包，Linux 出 AppImage、deb、rpm、arch 包，macOS 出 DMG（含 universal）。

## 连接与登录

服务器地址默认 `https://127.0.0.1:8080`，存在 `localStorage['api_base']`，会自动补全协议。

登录走 `POST /api/v1/login`，统一密码加自定义用户名（1 到 32 字节）。同名单点在线，断线有 60 秒宽限，期内可以重连。

token 存 `sessionStorage`。凭据默认只放在进程内存里，用于断线后静默重登；勾了"记住密码"才落盘。

实时事件走 Go 侧的 WebSocket 长连接，浏览器不直连。拨号超时 10 秒，30s ping / 75s pong 做存活探测。断线后指数退避重连（1 秒起，封顶 30 秒，最多 5 次），重连耗尽就用内存里的凭据静默重登。事件的完整类型定义见[[TeamServer 指南]]的 WebSocket 事件一节。

REST 请求全部经 Go 的 `ProxyService` 转发，这样绕开了 WebView 的 CORS 限制和自签证书问题。TLS 默认跳过校验，设 `IRIS_TLS_SKIP_VERIFY=false` 可以强制校验。

![登录页（中文界面）](images/10-01-login-zh.png)



## 界面盘点

| 页面 | 功能 |
|---|---|
| **会话列表**（代码里叫 Dashboard，路由 `/dashboard`） | 会话表格（主机/用户/IP/OS/状态）、全局搜索、在线统计（全部/在线/级联）、多选批量删除/备注/分组、右键菜单（控制台、文件、进程、网络、BOF、级联、Sleep、迁移、退出……） |
| **拓扑图**（Topology） | 画布渲染级联拓扑（节点+边），拖拽布局、缩放 |
| **生成监听器**（Listener） | 监听器 CRUD、暂停/恢复、编辑；生成 Beacon 弹窗产 payload |
| **代理与穿透**（Proxy/Pivot） | 隧道创建、暂停、恢复、停止（五种模式可选，`http_proxy` / `udp_proxy` 服务端尚未开放创建）；channel 明细与字节统计 |
| **屏幕截图**（Screenshots） | 截图列表、按 Agent 过滤、大图预览、下载、请求新截图 |
| **下载文件**（Downloads） | Beacon 回传文件列表、预览、保存到本地 |
| **插件**（Plugins） | 插件列表（状态 ready/error、能力白名单）、添加/删除/重载、动作执行弹窗 |
| **事件流**（Events） | 跨 Beacon 的全局事件视图，按时间线看上线、命令结果与告警 |
| **运维**（Ops） | 上半是服务端健康卡（版本、运行时长、DB 状态、在线 Beacon/监听器数，每 10 秒静默轮询），下半是操作审计表（时间、操作人、动作、目标、详情，分页；不自动刷新，进页/翻页/手动刷新才拉取） |
| **帮助**（Help） | 命令参考、搜索、按类别过滤 |

会话列表与 BottomDock 的整体观感（external 网关带 TCP / SMB 两级级联，三个控制台标签已开）：

![会话列表与 BottomDock](images/10-02-session-list-dock.png)



**BottomDock**（底部可拖拽面板）按"(Beacon, 功能)"开活动标签：

- **开标签**：双击会话行，或右键选控制台 / 文件目录 / 进程列表 / 网络连接，对应标签直接出现在标签栏，点哪个切哪个，每个标签带关闭按钮；
- **标签生命周期**：一个标签就是一个 Beacon 的一个功能，Beacon 掉线标签随之清理；标签不持久化，重启客户端后不恢复，只记住高度与收起态；高度可拖到视口 80%；
- **控制台**：支持历史（↑/↓）和 `help`，输出贴底跟随——上翻浏览历史时，新输出不会强制滚走；
- **命令补全，分两层**：
  - 弹层补全：输入时弹出候选列表，按前缀过滤（大小写不敏感、同前缀短的排前面），候选集按当前 Beacon 的 OS 过滤；↑/↓ 选择、Enter 选中（只填入不发送，接着敲参数）、Esc 关闭；列表固定 10 行高，超出内部滚动。候选不止信标命令，还有本地命令和插件动作——插件项敲不进输入框，选中是直接打开对应的执行弹窗；
  - Tab 补全：保留老行为，在 OS 过滤后的命令名列表里循环补全；
- **按命令来源区分显示**：进程/网络浏览器发起的刷新命令不进控制台，只有操作员主动下发的命令和结果才出现在这里。

输入 `s` 时控制台的补全弹层——候选混排信标命令与插件动作（右侧 Plugin 标记），右列是 usage 与描述：

![控制台补全弹层](images/10-03-console-completion-popup.png)



## 全局弹窗

弹窗统一由 `GlobalModalHost` 管理：确认/输入、插件动作、生成 Beacon、任务执行、SleepConfig、CascadeConnect、MigrateInject。文件目录、进程列表、网络连接**不再是弹窗**，改在 BottomDock 里按标签打开。

**文件浏览器**（dock 标签）：目录导航，右键有下载、上传、删除、移动、复制、压缩、新建目录、属性、执行，还支持原生拖拽上传（Windows DropTarget 桥接）。首开落在「我的电脑」，Windows 目标的主区直接列盘符，双击进入；目录和盘符列表都有缓存，切走标签再切回不重新枚举，侧栏刷新按钮才重新同步。上传走"本机、TeamServer 暂存、Beacon UPLOAD"三段管线，底部内嵌传输进度面板。文本和图片可以用 **FilePreviewModal** 在线预览（2MB 以内，编码可选 UTF-8/UTF-16LE/GBK/ASCII，图片支持滚轮缩放）。

「我的电脑」视图，主区直接列盘符卡片：

![文件浏览器「我的电脑」盘符视图](images/10-04-file-browser-drives.png)

**传输对账**：fileTransfer store 每 5 秒和服务端 `/transfers/active` 对一次账，30 秒没进度且查不到任务的标记 stale。进度计数只增不减，防止回退。

**进程浏览器 / 网络浏览器**（dock 标签）：进程列表、搜索、终止进程；网络连接列表。两边的数据同样有缓存，切标签回来直接用上次结果，不重复下发刷新命令。"窃取令牌"按钮目前是占位，没接线。

进程浏览器（列 PID / PPID / 架构 / 会话 / 用户 / 进程名 / 路径，右上角显示同步时间）：

![进程浏览器](images/10-05-process-browser.png)

网络浏览器（网络接口 / 网络连接两个标签，连接表支持按协议、地址、PID 过滤）：

![网络浏览器，TCP 连接表](images/10-06-network-browser.png)

## 主题与多语言

四套主题：**liquid / dark / paper / sketch**，`localStorage` 持久化。UI 层近期做了一轮系统性重构（审计与决策记录见 `docs/ui-style-audit.md` 和 `docs/design/`）：

- **深色覆写收敛进 token**：原来散在各组件里的深色覆写块（代理与穿透、文件浏览器、网络面板、截图页等十余处，累计两百余条规则）合并回主题 token，组件内不再各写各的深色；
- **alpha 三级档位**：透明度不再随手写，按主色派生收敛到三个档位，并加了门禁防回潮；
- **配色语义修复**：一批"遮罩色当浮层底、边框色当悬停底、描边色当填充"的错配已修，拓扑页深色主题从未生效的问题也已修复；
- **图标门禁**：菜单图标 key 写错导致静默不渲染的坑已修，文件菜单"执行"改线性图标，新增门禁防 emoji 回潮。

**UI 演进方向**（来自 `docs/ui-style-audit.md` 的待办，尚未实施）：字号收敛到少数档位（现状 10/11/15/17px 零散混用）、emoji 图标替换为 Lucide 线性图标、动效按用途语义化并补 `prefers-reduced-motion`、面板高度由内容决定并给空态引导。

中英双语（zh-CN / en-US 各 1298 个 key），CI 里有 i18n key 完整性校验。语言在首帧渲染前同步确定，不会闪烁。



暗色 + 中文：

![暗色主题中文界面](images/10-07-theme-dark-zh.png)

浅色 + 英文：

![浅色主题英文界面](images/10-08-theme-light-en.png)



## 内嵌 MCP Server

客户端内置一个只监听回环地址的 MCP（Model Context Protocol）HTTP 服务（`127.0.0.1:9333`，可用 `IRIS_MCP_LISTEN` 改端口），23 个工具。覆盖面：会话状态、事件查询/等待（5000 条环形缓冲）、监听器 CRUD、Beacon 列表与命令下发、payload 生成、文件上传下载、截图、隧道、远程预览。

凭据经 WebSocket 连接钩子从 GUI 同步，MCP 自己不存账密。**GUI 登出，MCP 就失能。**

用途是让 Claude 这类 LLM Agent 驱动日常操作，配 `mcp_call.py` / `mcp_fire_bof.py` 这些脚本就能脚本化。更多细节见[[BOF 与插件系统]]的 MCP 节。



## 构建与运行

```bash
wails3 task setup          # 依赖安装 + bindings 生成
wails3 task dev            # 开发模式（Vite :9245）
wails3 task build          # 平台产物 bin/client.exe
wails3 task package        # Windows NSIS 安装包 / Linux 包 / DMG
```

**浏览器预览环境**（调 UI 不用装 Wails 运行时）：三个开发专用文件把前端从 Wails 壳里剥出来，直接在真实浏览器里跑：

- `frontend/vite.preview.config.ts`：预览专用 Vite 配置；
- `frontend/dev/runtime-shim.ts`：用浏览器原生 fetch/WebSocket 顶替 Wails 的 Go 侧能力，前端代码零改动；
- `frontend/dev/preview-proxy.mjs`：把 TeamServer 的自签 HTTPS 转成本地可信 HTTP（顺带放行 CORS），浏览器才肯连。

用法：先起代理，再起预览前端，浏览器里直接连真实 TeamServer 调 UI。这三个文件只服务开发评审，不进生产构建。

Windows 侧用 `-H windowsgui` 加 WebView2。Linux 侧设了 `WEBKIT_DISABLE_DMABUF_RENDERER=1` 和 `GSK_RENDERER=cairo`，规避 WebKitGTK 的渲染坑。macOS 出 `.app`/DMG。

CI 的规则：push 到 dev 跑测试（gofmt/vet/test 加 eslint 和 vitest）；打 `v*` tag 三端并行构建，发 GitHub Release。

版本号单一源头在 `build/config.yml` 的 `info.version`，`scripts/bump-version.mjs` 一次同步侧栏、帮助页、MCP、打包元数据。
