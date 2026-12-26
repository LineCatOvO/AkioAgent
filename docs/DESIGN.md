# AkioAgent 项目设计

## 1. 项目定位

AkioAgent 是面向湾岸 6R（W6W）资源的**纯 Android 本地运行壳应用**。它把资源导入、解压与校验、Windows 兼容层、进程编排、终端管理、输入控制和日志查看整合在一个 Android App 中，使用户可以在 Android 设备上完整运行 `wmn6r.exe` 并完成游玩链路。

命名说明：

- "AkioAgent" 只是项目名称。
- 项目内不存在名为 Agent 的独立组件；不得据此把系统设计成远程控制端、PC 端或 Agent 服务架构。
- 所有实际运行均发生在 Android 设备本地。

## 2. 设计目标

1. 在无需 root 的普通 `arm64-v8a` Android 8.0+ 设备上启动并运行 `wmn6r.exe`，完成从资源检查到可玩的链路。
2. 由项目自建并维护 Wine + Box64 运行时包，应用内管理兼容层容器与进程；图形主路径为 DXVK（Direct3D 11 + DXGI），必要时回退 WineD3D。`wmn6r.exe` 未导入 Direct3D 12 运行库，VKD3D 不是 W6W 的必需组件。
3. 图形适配优先面向 Mali/天玑设备，同时保留通用 Vulkan 与 WineD3D 回退路径。
4. 终端策略：MVP **仅启用真实终端**（`TerminalMode=1` 的第二 `wmn6r.exe` 实例）。模拟终端必须来自可核实的开源仓库并固定提交、构建与许可证；在找到并验证兼容仓库前，强制只能使用真实终端，资源包内来源/版本未知的 `MaxiTerminal-6W` 不进入运行链路。所有实例始终关闭 OpenParrot 内置 `TerminalEmulator`。
5. 支持触控虚拟控件、陀螺仪方向盘、外接手柄/键盘与自定义按键映射；触控控件提供预设布局以及位置、大小、透明度自定义。
6. 提供可选的内置 7z 解压：由 APK 内的 `arm64-v8a` 原生模块解压到专属目录，前台服务展示进度，完成后校验锚点并原子切换。
7. 以文件级锚点 `wmn6r.exe` 作为资源就绪与流水线运行的前置条件。
8. 资源、运行时包、证书、日志与个人配置不进入版本控制。
9. 流水线覆盖前置检查与文档校验。
10. 界面采用全局横屏、深色街机风默认主题与仪表盘 + 底部导航；配置编辑同时提供常用项表单与高级原始 TOML。

非目标：

- 不提供 Windows 主机端或远程 PC 控制架构。
- 不提交游戏压缩包、解压产物、运行时包二进制与个人存档。
- 不把资源包内的旧 `MaxiTerminal-6W`、Windows 安装脚本或 x64 Node MSI 作为 MVP 运行依赖。
- 不保证在非 `arm64-v8a` 设备上运行兼容层。

## 3. 技术栈与平台约束

| 项目 | 方案 |
| --- | --- |
| 平台 | Android |
| 语言与 UI | Kotlin、Jetpack Compose、Material 3 |
| 代码架构 | MVVM + Repository、Hilt 依赖注入、Compose Navigation、DataStore |
| 最低版本 | API 26（Android 8.0） |
| 目标 ABI | `arm64-v8a`（使用 Box64 转译 x86_64 Windows 程序） |
| Root 要求 | 无需 root |
| Android 执行策略 | MVP 初始固定 `targetSdk 28`（`compileSdk` 可较新），参考 Winlator/Termux 做法，在 M1/M2 真机验证 Android 10+ 执行限制；不可行时再评估只读 native 库等替代路径 |
| 界面主题 | 全局横屏；深色街机风默认，设置中可切换跟随系统；不依赖动态取色 |
| 兼容层 | 应用内集成自建运行时包：Wine + Box64 + DXVK D3D11/WineD3D + proot/容器启动器 |
| Wine prefix | 认证、游戏主实例与真实终端实例共享一个 Wine prefix，工作目录、可变配置、存档与日志按实例隔离 |
| 图形转译 | 主路径 DXVK（Direct3D 11 + DXGI），必要时回退 WineD3D；VKD3D（D3D12）不参与 W6W 必需链路 |
| GPU 适配 | Mali/天玑优先，同时保留通用 Vulkan 回退 |
| 运行时交付 | APK 不内置兼容层；按需导入项目自建运行时 ZIP 包，包根附 TOML 清单与校验信息 |
| 资源访问 | 默认应用专属外部目录；SAF 选择已有目录为可选项 |
| 资源解压 | APK 内置 `arm64-v8a` 原生 7z 解压模块，可选解压到专属目录；前台服务 + 通知，临时目录完成后校验并原子切换，不支持断点续解 |
| 配置格式 | TOML（常用项表单 + 高级原始编辑） |
| 终端模式 | MVP 仅真实终端（第二 `wmn6r.exe`、`TerminalMode=1`）；模拟终端等待已核实开源仓库，`TerminalEmulator` 固定为 `false` |
| 输入方式 | 触控虚拟控件、陀螺仪方向盘、外接手柄/键盘与按键映射；转向来源互斥，其他动作可叠加 |
| 日志 | 文本/JSON 可切换，按模块/级别过滤；每实例 10 MB × 5 轮转，手动导出脱敏 ZIP |
| 依赖版本控制 | Git submodule（OpenParrot 源码；Android 运行时优先使用项目源码构建件） |

运行时包由项目自行组装和维护，采用 ZIP 封装，根目录包含 `runtime-manifest.toml` 清单。内容至少包括：Wine、Box64、DXVK 的 Direct3D 11 组件（`d3d11.dll`、`dxgi.dll`）、`D3DCOMPILER_43.dll` 等 Direct3D 编译/系统依赖、游戏所需的 MSVC 运行时与 Media Foundation 依赖、项目从源码构建的 OpenParrot DLL/加载器、proot/容器启动器，以及组件版本、许可证和 SHA-256 清单。VKD3D 仅作为可选附加项，不放入 W6W 必需链路；Vulkan 驱动相关组件按设备需要附带。APK 不内置运行时二进制，运行时包不入库，由用户首次使用或开发阶段通过文件选择/ADB 导入。由于不走 root 路线，不依赖替换系统分区或系统驱动。

MVP 运行时包不包含 Android Node.js；仅在未来引入通过准入的开源模拟终端提供方时，才为该模块增加独立 Node 运行时组件并在清单中声明来源与版本。

## 4. 总体架构

```text
┌───────────────────────────────────────────────────┐
│              Compose UI / 导航                     │
│  仪表盘 · 游戏 · 终端机 · 日志 · 设置               │
└──────────────────────┬────────────────────────────┘
                       │ StateFlow / UseCase
┌──────────────────────▼────────────────────────────┐
│                应用核心层                          │
│  资源定位/解压/校验 · 配置仓库 · 运行时管理          │
│  进程编排 · 终端管理 · 输入管理 · 日志总线            │
└───┬──────────┬──────────┬──────────┬──────────────┘
    │          │          │          │
┌───▼────┐ ┌───▼─────┐ ┌──▼──────┐ ┌─▼──────────────┐
│资源访问 │ │兼容层    │ │终端服务  │ │输入与传感器     │
│专属目录 │ │Wine     │ │真实终端  │ │触控/陀螺仪/手柄 │
│SAF可选 │ │Box64    │ │模拟终端  │ │布局/按键映射    │
│原生7z  │ │DXVK D3D11│ │(待准入)  │ │                │
└────────┘ │WineD3D  │ └─────────┘ └────────────────┘
           └─────────┘
```

所有模块运行在 Android App 进程及其启动的本地子进程中，不依赖外部主机。

## 5. 界面与导航

采用**全局横屏**与“仪表盘 + 底部导航”，共 5 个一级页面。所有页面固定横屏，不随系统旋转切换方向；游戏与终端页面的横屏布局为触控控件、陀螺仪方向盘和终端状态留出足够空间。

视觉主题默认采用深色街机风 Material 3 配色；设置页可切换“跟随系统”明暗模式。MVP 不依赖 Material You 动态取色，保证不同设备上的视觉一致性。

| 页面 | 主要内容 |
| --- | --- |
| 仪表盘 | 整体状态卡片、资源锚点与解压进度、运行时包状态、组件运行状态、一键启动/停止游戏链入口 |
| 游戏 | 游戏画面/窗口状态、触控虚拟控件叠层（可编辑布局）、陀螺仪与手柄状态、投币/刷卡快捷操作 |
| 终端机 | 真实终端启动/停止、运行状态与日志入口；模拟终端显示“未启用/等待开源准入”，不提供未知资源包配置编辑 |
| 日志 | 实时日志流、模块过滤、级别过滤、文本/JSON 切换、当前轮转占用、手动导出 ZIP |
| 设置 | 资源根（默认专属目录/可选 SAF）、内置解压入口、运行时 ZIP 包导入、TOML 配置编辑与校验、主题、输入布局与映射、日志设置 |

仪表盘状态卡片包括：

- 资源：`wmn6r.exe` 存在/缺失、资源根类型、内置解压任务进度与失败原因。
- 运行时：运行时包版本、Wine/Box64/DXVK Direct3D 11/`D3DCOMPILER_43` 等关键依赖就绪状态（VKD3D 非必需）。
- 认证链路：`AMAuthd.exe`/`muchacd.exe`/`iauthdll.dll` 注册状态。
- 终端：当前终端提供方（MVP 为真实终端）、`TerminalEmulator` 已关闭状态、运行状态与端口提示（重点 50765 与 12345）。
- 游戏进程：游戏与真实终端实例的运行状态、PID、运行时长。
- 日志：文本/JSON 当前模式、每实例轮转占用与导出入口。

## 6. 模块设计

### 6.1 ResourceManager（资源定位、解压与校验）

职责：

- 维护资源根目录：
  1. **默认：应用专属外部目录** `Android/data/<applicationId>/files/resources/`。
  2. **可选：SAF 目录**，用户通过系统目录选择器指定已有资源根，App 持久化 URI 授权。
- 在资源根下解析文件级锚点：

```text
6rr/W6W_Tsingtao/W6W10JPN05/wmn6r.exe
```

- 校验锚点为可读普通文件，而不是只检查 `6rr` 目录存在。
- 可选检查关键伴随文件：`W6W10JPN05/teknoparrot.ini`、`AMCUS/AMAuthd.exe`、`AMCUS/iauthdll.dll`、`AMCUS/AMConfig.ini`、`AMCUS/WritableConfig.ini`、`AMCUS/MuchaBin/muchacd.exe`、`W6W10JPN05/hasp_windows_x64_30382.dll`、`TeknoParrot/GameProfiles/WMMT6RR.xml`、`TeknoParrot/OpenParrotx64/OpenParrotLoader64.exe` 与 `OpenParrot64.dll`。
- 对 SAF 目录通过 `DocumentFile`/`ContentResolver` 解析相同相对路径；对专属目录使用直接路径访问。
- 资源包内的旧日志、旧 `AMConfig.ini`/`WritableConfig.ini` 状态不作为运行时状态直接复用；启动前在实例隔离目录中按需重建或初始化。
- 资源包内旧 `MaxiTerminal-6W` 仅作为研究样本，不作为资源就绪前置条件，也不由 App 启动或编辑其配置；`certs/server.key` 不得复制、展示或导出。

内置 7z 解压（MVP 可选能力）：

- 在“设置”或首次引导中提供“解压 `W6W_Tsingtao.7z` 到专属目录”。压缩包由用户选择或放在专属存储中，目标为默认专属资源目录；解压前检查剩余空间（覆盖压缩包、临时目录、解压产物与安全余量）。
- APK 集成 `arm64-v8a` 原生 7z 兼容解压模块并通过统一 `Extractor` 接口调用，不依赖运行时包或 Node。解压任务由前台服务执行，通知栏显示进度，支持取消与失败重试，不提供断点续解。
- 解压写入与应用专属资源目录同卷的临时目录；完成后校验 `wmn6r.exe` 锚点与关键伴随文件，再原子重命名切换到目标目录。取消或失败时清理临时目录，不破坏已有有效资源；目标已存在时先提示替换或改选其他入口。
- 解压事件、进度与错误写入应用日志；SAF 模式只读访问用户选定目录，不向 SAF 目录写入解压临时文件。

### 6.2 RuntimeManager（兼容层与运行时包）

运行时包路线：

- 使用项目自建并维护的运行时包，不依赖用户另行安装 Winlator 等应用。
- 运行时包格式固定为 **ZIP + 包根 `runtime-manifest.toml`**。清单记录格式版本、运行时包版本、目标 ABI（`arm64-v8a`）、最低 Android 版本、包含组件及版本、许可证、关键文件 SHA-256，以及 OpenParrot 的“源码提交 + 项目补丁 + 构建号 + 产物 SHA-256”。
- 运行时包内容至少包括：Wine、Box64、DXVK Direct3D 11 组件（`d3d11.dll`、`dxgi.dll`）、`D3DCOMPILER_43.dll` 与 MSVC 运行时等系统依赖、Media Foundation 相关兼容组件、项目源码构建的 OpenParrot 产物、proot/容器启动器及清单文件，按设备需要附带 Vulkan 驱动相关组件。VKD3D 属可选项，不参与 W6W 必需链路。
- 不使用 root：容器、Wine prefix、运行时文件与启动器均运行在 App 可访问的用户空间目录，不修改系统分区或系统驱动。
- 针对 Android 10+ 的应用目录执行限制，MVP 初始构建固定 `targetSdk 28`（`compileSdk` 可较新），在 M1/M2 通过真机验证运行时文件放置与启动方式；若不可行再评估将可执行文件放入只读 native 库路径等替代方案。
- Wine prefix 采用**共享 prefix + 隔离工作目录**：`auth`、`game`、`terminal` 共享同一套 DXVK/MSVC/注册表配置以减少磁盘占用与初始化开销，各自使用独立实例目录保存可变配置、存档与日志。

职责：

- 首次使用或运行时包缺失时，引导导入运行时 ZIP 包（文件选择或 ADB 放置到 App 可访问目录）。
- 导入时先在临时目录解压并校验 `runtime-manifest.toml`：包版本、ABI、最低系统版本、组件哈希、许可证与 OpenParrot 来源；校验通过后再切换到运行时目录，失败清理临时文件并保留旧版本。
- 管理 proot/容器生命周期、共享 Wine prefix、Box64 配置、图形后端开关与回退策略；为认证服务、游戏主实例和真实终端准备隔离的运行目录。
- 向界面、日志和其他模块提供运行时健康状态、版本信息、依赖完整性与图形后端当前状态。

图形策略：

- `wmn6r.exe` 为 x64 PE，实际导入 `d3d11.dll`（`D3D11CreateDeviceAndSwapChain`）、`dxgi.dll`（`CreateDXGIFactory`）和 `D3DCOMPILER_43.dll`（`D3DCompile`/`D3DReflect`），未导入 Direct3D 12；默认图形主路径为 **DXVK Direct3D 11 + DXGI**，VKD3D 默认关闭或不打包。`D3DCOMPILER_43.dll` 必须能够解析（Wine 内置或运行时提供），不能只替换 `d3d11.dll`/`dxgi.dll`。
- 优先面向 Mali/天玑（MediaTek）设备适配，同时保持通用 Vulkan 设备可用；无 root 条件下采用用户空间可配置的驱动/环境覆盖方式。
- 当 DXVK 在设备/驱动上初始化失败、黑屏或崩溃时，回退到 WineD3D；允许用户显式覆盖自动选择结果，并在日志中记录实际生效的后端、适配器和驱动信息。
- 运行时预检覆盖关键依赖：`lua5.1.dll`、`hasp_windows_x64_30382.dll`、`bngrw.dll`、`nuSound2_win64.dll`、`Wg6Enma_Release_IDL0.dll`、`Nbam_QR_Code.dll`、`MSVCR100.dll`、`MSVCP100.dll`、Media Foundation（`MF.dll`、`MFPlat.DLL`、`MFReadWrite.dll`）以及 `AMAuthd`/`MuchaBin` 所需组件。资源包缺少的 DLL 由 Wine 内置或运行时包提供，并在清单中声明来源与验证结果。
- Media Foundation 是 Wine 下的明确风险点：`wmn6r.exe` 导入 `MFStartup`、`MFShutdown`、`MFCreateMediaType`、`MFCreateSourceReaderFromURL`、`MFEnumDeviceSources` 等函数，初始化失败可能导致启动或媒体功能异常。运行时需记录 MF 相关 DLL 的实际来源（内置/原生覆盖）与阶段日志，并提供可诊断的失败信息。

### 6.3 ProcessOrchestrator（全链路进程编排）

负责按依赖顺序启动、停止、重启并监控以下组件：

1. 认证链路：先启动 `W6W10JPN05/AMCUS/AMAuthd.exe`（工作目录 `AMCUS`，经 OpenParrot 加载器注入），确保 `iauthdll.dll` 注册成功，并确认配置声明的 `MuchaBin/muchacd.exe` 守护进程（`tcp:0.0.0.0:12345`、客户端 `tcp:127.0.0.1:12345`）就绪。
2. 游戏主程序：`W6W10JPN05/wmn6r.exe`（工作目录 `W6W10JPN05`，经 OpenParrot 加载器注入，`TerminalMode=0`、`TerminalEmulator=0`），晚于 `AMAuthd.exe` 启动。
3. 真实终端：第二个 `wmn6r.exe` 实例（独立工作目录，`TerminalMode=1`、`TerminalEmulator=0`），按需由“终端机”页面启动；与游戏主实例并发时共享先运行的认证链路。

说明：`WMMT6RR.xml` 声明 `HasTwoExecutables=true`、`LaunchSecondExecutableFirst=true`（`wmn6r.exe` + `AMCUS/AMAuthd.exe`），因此编排顺序必须遵循“先认证、后游戏”。OpenParrot 是注入到每个目标进程的 DLL/加载器，不是单独常驻后台服务；`AMAuthd`、游戏与真实终端分别通过加载器启动，并分别准备各自工作目录与配置。

MVP 终端提供方仅包含真实终端。OpenParrot 内置模拟线程（`TerminalEmulator=1`）和资源包内 `MaxiTerminal-6W` 均不启动；即使使用高级调试回退 `openparrot_build="prebuilt"`，也必须强制 `TerminalEmulator=0`。

职责细节：

- 提供“一键启动游戏链”与“停止游戏链”：一键启动依次执行认证链路检查/启动、游戏主实例启动；真实终端不自动混入，由终端页独立启动。
- 启动前强制执行资源锚点、运行时包、OpenParrot 构建件、关键依赖与端口预检，任一失败则不启动子进程；重点检查 TCP/UDP 50765 与 TCP 12345，并记录 `AMCUS/AMConfig.ini` 中 10082、8765 等配置项的实际监听/连接行为。
- 为 `AMAuthd`（`AMCUS` 工作目录）、游戏主实例和真实终端实例准备隔离的运行目录；不直接复用资源包中的旧日志与旧生成配置。
- `AMAuthd` 注入后 OpenParrot 会处理 `AMConfig.ini`/`WritableConfig.ini`、尝试注册 `iauthdll.dll` 并 hook `SetSystemTime`、`ws2_32!getaddrinfo`、`ws2_32!htons`、`iphlpapi!GetRTTAndHopCount`。若 `iauthdll.dll` 注册失败可能出现阻塞式消息框，适配器需监控进程/日志并给出可读错误。
- 记录每个组件的状态、PID、启动时间、退出码与日志来源。
- 停止时按依赖逆序优雅结束，超时后强杀并记录原因；一般为游戏主实例/真实终端实例 → 认证链路。共享认证链路需在所有依赖实例停止后再关闭。
- 对重复点击、端口占用、实例已运行等情况做幂等处理。
- 允许游戏主实例与一个真实终端实例并发运行；同一时间只允许一个游戏主实例和一个终端提供方。未来启用开源模拟终端后，终端提供方之间互斥，切换时先停止另一方并确认端口/组播释放。

### 6.4 TerminalManager（终端管理）

详细原理、证据与准入规则见 [TERMINAL.md](TERMINAL.md)。摘要：

- **真实终端（MVP 唯一提供方）**：准备独立实例配置并将 `teknoparrot.ini` 中 `TerminalMode` 设为 `1`、`TerminalEmulator` 设为 `0`，经 OpenParrot 加载器启动第二个 `wmn6r.exe` 实例；依赖先行的认证链路，可与游戏主实例并发运行并共享认证服务与 Wine prefix。
- **模拟终端（MVP 禁用，等待准入）**：资源包内 `MaxiTerminal-6W` 来源与版本未知，不启动、不编辑其 `config.json`、不纳入运行时包。模拟终端必须来自可核实的 GitHub 等开源仓库，固定仓库 URL、提交、构建方式与许可证，并完成协议/资源兼容与安全审查后才能作为独立模块接入。调研到的 `MaxiTerminalX` 为 Tauri 桌面重实现，不是资源包内 Node 版 `MaxiTerminal-6W` 的可替代实现，未通过准入。
- **OpenParrot 内置模拟线程**：`TerminalMode=0` 时若 `TerminalEmulator=1` 会创建 `SpamMulticast` 线程，使用 UDP 50765 与组播 `225.0.0.1`；MVP 所有实例固定 `TerminalEmulator=0`，不启用该线程。
- **Android/Wine 网络修复**：源码在 `ANDROID_ALSA_SERVER` 环境变量存在时改用临时源端口发送终端包，且 `NetworkAdapterIP` 为空/`0.0.0.0` 时走 `127.0.0.1` loopback；资源包旧预构建 DLL 缺少该修复，因此运行时必须优先使用源码构建件。
- **实例隔离**：真实终端与游戏主实例隔离工作目录、配置、可变写入文件、日志与端口占用；只读游戏数据尽量共享；Wine prefix 共享。
- **界面**：“终端机”页面提供真实终端启动/停止、状态、日志入口与 `TerminalMode`/`TerminalEmulator` 状态展示；模拟终端显示“未启用（等待已核实开源仓库）”，不提供启动按钮。

### 6.5 InputManager（输入与传感器）

输入能力（均为 MVP 范围）：

- **触控虚拟控件**：屏幕叠层方向盘、油门/刹车踏板、换挡/功能键、投币与刷卡操作按钮。提供默认横屏预设布局，并在编辑模式支持拖动位置、缩放大小与调整透明度；布局持久化保存，可恢复默认。
- **陀螺仪方向盘**：使用 Android 旋转矢量/陀螺仪传感器，提供灵敏度、死区、反向、回中与校准设置。
- **外接手柄/键盘**：蓝牙或 USB 手柄、实体键盘事件映射。
- **按键自定义映射**：按动作定义映射（方向、踏板、投币、刷卡、菜单键等），支持配置持久化与多套方案切换。

设计约束：

- 输入映射统一抽象为动作（Action），触控、陀螺仪、手柄、键盘都产出动作事件，避免各输入源直接耦合游戏逻辑。
- **转向来源互斥**：触控方向盘、陀螺仪和外接手柄/键盘中的转向轴同一时间只允许一个来源生效；在设置或游戏叠层中选定，避免方向和转向量互相覆盖。
- **其他动作可叠加**：投币、刷卡、油门/刹车、换挡、菜单等动作可由任意已启用来源触发；同一动作多源同时触发按配置优先级或去重策略处理。
- 输入叠层仅在游戏/终端页面处于前台时激活，退出页面或后台时停止传感器监听与触控采集。
- 投币/刷卡保留屏幕按钮与映射动作两种入口，方便不同操作习惯。

### 6.6 ConfigRepository（TOML 配置）

- 用户配置以 TOML 文件作为唯一配置源，App 内提供查看、编辑与保存前校验。
- 编辑方式采用**常用项表单 + 高级原始 TOML 编辑**：
  - 常用项表单覆盖资源根模式（默认专属目录/可选 SAF）、图形后端与回退、终端提供方（MVP 仅真实终端）、日志级别/格式、主题、输入布局与转向来源等高频配置。
  - 高级编辑提供原始 TOML 文本修改，适合调整未在表单中暴露的字段；`openparrot_build = "prebuilt"` 仅在此入口允许设置，并在保存/运行时显示“调试回退”警告。
  - 表单与原始编辑共享同一解析与校验流程；格式错误、字段非法或跨字段约束冲突时给出字段级/行级错误，不覆盖有效旧配置。
- 启动配置约束由校验器强制执行：
  - `resource.root_mode` 默认 `app_dir`，可切换为 `saf` 且需提供 `saf_uri`。
  - `terminal.provider` 在 MVP 仅接受 `real`；模拟终端模块未通过准入前拒绝 `simulated`。
  - `game.terminal_emulator` 只能为 `false`；若 `game.openparrot_build = "prebuilt"`，保存与启动时强制 `terminal_emulator = false` 并记录警告。
  - `runtime.graphics` 仅接受 `dxvk` 或 `wined3d`；`runtime.vkd3d_enabled` 默认 `false`。
- 实例级 INI（`teknoparrot.ini`、`AMConfig.ini`、`WritableConfig.ini`）由实例准备器与编排器管理，不在 TOML 中重复保存全部字段；资源包内未知 `MaxiTerminal-6W/config.json` 不由 App 管理或编辑。
- 敏感/机器相关字段与示例配置分离；`teknoparrot.ini` 中 `[Authentication] NetID` 等值不得写入示例、日志或导出，实际配置、证书与日志留在本地。
- 轻量 UI 运行状态（如上次页面、临时开关）使用 DataStore 保存，业务配置仍以 TOML 为准，避免双写冲突。

参考结构（草案）：

```toml
[app]
locale = "zh-CN"

[ui]
theme = "arcade_dark"        # arcade_dark | system

[resource]
root_mode = "app_dir"        # app_dir（默认） | saf
saf_uri = ""                 # root_mode = "saf" 时使用
anchor = "6rr/W6W_Tsingtao/W6W10JPN05/wmn6r.exe"

[runtime]
pack_version = ""
prefix_mode = "shared"       # 共享 Wine prefix + 隔离实例工作目录
graphics = "dxvk"            # dxvk（D3D11+DXGI） | wined3d
dxvk_enabled = true
vkd3d_enabled = false        # 可选；W6W 使用 D3D11，不依赖 VKD3D/D3D12

[terminal]
provider = "real"            # MVP 仅 real；simulated 需先通过开源仓库准入

[game]
profile = "W6W10JPN05"
openparrot_enabled = true
openparrot_build = "source"  # source（默认）；prebuilt 仅高级原始编辑可设并显示调试警告
terminal_emulator = false    # 强制 false；必须关闭 OpenParrot 内置模拟线程
network_adapter_ip = ""      # 对应 OpenParrot NetworkAdapterIP；空表示自动/0.0.0.0

[logging]
format = "text"              # text | json
level = "info"
max_file_mb = 10             # 每实例每文件 10 MB
max_files = 5                # 5 轮转，约 50 MB/实例
export_format = "zip"

[input.controls]
preset = "default_landscape"
steering_source = "touch"    # touch | gyro | gamepad；三者互斥
opacity = 0.85
# 自定义控件位置与尺寸随输入布局配置持久化

[input.gyro]
enabled = true
sensitivity = 1.0
deadzone = 0.05
invert = false
```

字段在实现阶段可调整，但 TOML、资源锚点、真实终端唯一启用、`TerminalEmulator=false` 与实例隔离策略属于稳定约定。

### 6.7 Android 代码架构

采用 MVVM + Repository + Hilt + DataStore + Compose Navigation：

```text
app/                    # Application、Hilt 入口、MainActivity、Compose 导航、主题
core/
  model/                # 资源、运行时、进程、终端、日志等领域模型
  config/               # TOML 解析/校验、DataStore 封装
  logging/              # 文本/JSON 日志、轮转、脱敏导出
  common/               # 结果类型、协程工具、错误模型
data/
  resource/             # 默认专属目录与 SAF 资源访问实现
  extraction/           # arm64-v8a 原生 7z 解压封装、解压任务与前台服务
  runtime/              # 运行时 ZIP/TOML 清单导入、Wine/Box64 进程、共享 prefix
  terminal/             # 真实终端实例管理；未来开源模拟终端适配器
  input/                # 触控/陀螺仪/手柄/键盘映射与布局存档
feature/
  dashboard/            # 仪表盘
  game/                 # 游戏与输入叠层
  terminal/             # 终端机
  logs/                 # 日志
  settings/             # 设置、TOML 编辑、主题与输入布局
```

约束：

- ViewModel 只暴露 UI 状态与意图（StateFlow/事件），不直接操作进程与文件。
- Repository 封装资源、运行时、终端与配置访问，便于单元测试时替换。
- Hilt 管理依赖注入；DataStore 保存轻量 UI 设置；业务配置读写走 TOML 配置仓库。
- 页面导航使用 Compose Navigation；全局横屏在 Activity/Manifest 层面固定；主题由 Compose Material 3 主题控制。
- 长耗时操作（运行时导入、7z 解压、进程启动、日志读取与导出）运行在协程/I/O 调度器或前台服务中，并通过状态流回报进度；原生解压库通过 JNI 接口封装并保持可取消。

### 6.8 Logging（日志）

- 支持文本与 JSON 两种输出格式，可在设置中切换；切换只影响后续写入的日志，已有文件保持原格式。
- 统一字段：时间、级别、模块、实例（game/terminal/auth/runtime/extract）、事件、消息、进程 ID、可选附加字段。
- 日志来源：应用核心、内置解压服务、OpenParrot 加载器/适配器输出、Wine/Box64 进程输出、`wmn6r.exe`、`AMAuthd.exe`、`MuchaBin/muchacd.exe`（`muchacd.log`/`muchaapp.log`）；未来获得准入的模拟终端模块再增加独立来源。
- 运行日志写入 App 私有目录并按实例区分；资源包内附带的旧日志不直接作为本次运行日志展示或追加。
- **轮转策略**：每实例每个文件 10 MB、保留 5 个轮转文件（约 50 MB/实例），超限时清理最旧文件；磁盘不足时记录警告并优先保留最近日志。
- **过滤与导出**：支持模块与级别过滤；手动导出为 ZIP（包含当前实例/所选实例的当前日志与轮转文件及简单元信息），导出过程不包含 `certs/server.key`、令牌、`NetID` 等敏感字段，导出前执行脱敏/排除检查。
- 避免记录证书私钥、令牌或敏感个人数据；错误与崩溃保留足够上下文，但不自动无限重启。

### 6.9 OpenParrot 集成

- 源码通过子模块 `third_party/OpenParrot/` 跟踪，固定提交 `fc8ba63`。
- 资源包中带有旧预构建 `OpenParrot64.dll`、`OpenParrotLoader64.exe`（PE 时间戳为 2024-05-30 前后）与 `iDmacDrv64.dll`。
- `WMMT6RR.xml` 确认双可执行文件：`ExecutableName=wmn6r.exe`、`ExecutableName2=amauthd.exe`、`GamePath2=..\W6W10JPN05\AMCUS\AMAuthd.exe`、`HasTwoExecutables=true`、`LaunchSecondExecutableFirst=true`。编排器必须先用加载器启动 `AMAuthd.exe`，再启动 `wmn6r.exe`。
- OpenParrot 源码包含 `GameID::WMMT6R`（hasp/终端模拟/网络 hook）与 `GameID::AmAuthD64`（`prepareWMMT`、`iauthdll.dll` 注册、`SetSystemTime`/`getaddrinfo`/`htons`/`GetRTTAndHopCount` hook）。
- 加载器接口：`OpenParrotLoader64.exe <core> <exe> [param]`。当前源码会对第一个参数追加 `.dll`，因此适配器应传入不带扩展名的核心路径（例如指向 `OpenParrot64`），并在构建件更新时做一次契约回归。
- 加载器/注入兼容开关（源码能力，具体启用组合由任务验证决定）：
  - `TP_GAME_WORKING_DIRECTORY`：覆盖目标进程工作目录，用于 `AMCUS`、游戏实例、真实终端实例的目录隔离。
  - `TP_LOADER_MANAGED_INIT`：让 DLL 的 `DllMain` 保持惰性，由加载器在 loader lock 释放后调用 `PrepareSafeInit`/`InitializeASI`，适配 Wine/Box64 远程线程注入。
  - `TP_REMOTETHREAD`、`TP_POSTSTART_REMOTETHREAD_MS`、`TP_ENTRYPOINT_REMOTETHREAD_MS`：选择/延迟远程线程注入方式。
  - `TP_PRELOAD_DLL`：在核心 DLL 之后、目标主线程恢复前加载额外兼容 DLL。
- **构建策略**：Android 运行时默认使用项目从子模块源码构建的 DLL/加载器，由 Windows/MSVC CI 或专用构建机产出，运行时包清单固定“提交 + 项目补丁 + 构建号 + SHA-256”。当前仓库尚无 Linux 构建脚本；构建产物不入库，随运行时包分发，适配器接口保持可替换。
- **调试回退（仅高级/调试）**：`openparrot_build = "prebuilt"` 只能在高级原始 TOML 编辑中设置；保存时提示版本漂移与能力缺失警告，启动时强制 `terminal_emulator = false`、禁用模拟终端，并在日志中标记“OpenParrot 调试回退（prebuilt）”。普通设置表单不提供该开关。
- **源码与预构建件的漂移（替换前必须处理并回归）**：
  1. 预构建 `OpenParrot64.dll`/`OpenParrotLoader64.exe` 不含 `ANDROID_ALSA_SERVER`、`TP_LOADER_MANAGED_INIT`、`TP_PRELOAD_DLL`、`TP_REMOTETHREAD` 等字符串，无法提供源码中的 Android 临时源端口/loopback 传输修复和 Wine/Box64 托管注入流程。
  2. 源码 `AmAuthGame64.cpp` 内嵌的 `AMConfig` 仍是较旧的 WMMT6 默认值（如 `WM61`/`03.04`/`WM6`、`167.71.63.61:10082`），而资源包 `AMCUS/AMConfig.ini` 与预构建 DLL 内嵌配置为 6RR 值（`W6W1`/`05.03`/`W6W`、`0.0.0.0:10082`）。`prepareWMMT` 在缺少 `AMConfig.ini.orig` 时会把现有 `AMConfig.ini` 备份为 `.orig` 并写入内嵌配置；因此源码构建必须通过项目补丁修正内嵌 6RR 配置，或在实例目录预置正确配置与 `AMConfig.ini.orig` 并在启动日志中校验。
  3. 源码 `WMMT6R.cpp` 仍 hook `hasp_windows_x64_28756.dll`，而 6R 主程序实际导入 `hasp_windows_x64_30382.dll`；源码构建需核对/适配该 DLL 名称并验证模拟 dongle 数据生效。
- 不修改子模块内跟踪文件；项目补丁、构建脚本与清单保存在主仓库，二进制产物仅进入本地运行时包。

## 7. 本地目录规划（Android）

```text
App 私有目录（filesDir）
├── config/akio.toml
├── runtime/                 # 运行时 ZIP 解压与校验后的 Wine/Box64/OpenParrot 等
├── logs/                    # 按实例/模块写入；每实例 10 MB × 5 轮转
└── state/
    ├── instances/
    │   ├── auth/            # AMCUS 工作目录：AMConfig/WritableConfig/日志等
    │   ├── game/            # 游戏主实例的可变配置、状态与日志
    │   └── terminal/        # 真实终端第二实例的可变配置、状态与日志
    └── prefixes/
        └── wine/            # auth/game/terminal 共享的 Wine prefix

应用专属外部目录（共享存储）
└── Android/data/<applicationId>/files/
    ├── resources/           # 默认资源根
    │   ├── W6W_Tsingtao.7z  # 可选，保留原始压缩包
    │   └── 6rr/W6W_Tsingtao/...
    └── .extract-tmp/        # 与 resources 同卷的内置解压临时目录，完成后原子切换

SAF 可选目录
└── 用户选择的已有解压目录（同样包含 6rr/W6W_Tsingtao/...）
```

运行时隔离：

- 认证服务、游戏主实例与真实终端实例共享一个 Wine prefix，但分别使用独立工作目录/配置覆盖；`AMCUS` 体量较小（约 13 MiB），可优先复制到私有实例目录后再启动，避免污染资源目录。
- 资源大文件共享只读访问，避免复制 12.64 GiB 解压数据；具体采用复制少量可变文件、链接/覆盖还是挂载方式，在 M2/M5 验证。
- 可变文件（INI/JSON 配置、存档、状态文件、日志）与只读资源分离；不直接复用资源包内旧日志与旧生成配置，启动前由实例准备器生成/校验。
- `teknoparrot.ini` 的 `TerminalMode`、`TerminalEmulator`、`NetworkAdapterIP` 按实例配置；`AMConfig.ini`/`WritableConfig.ini` 由认证实例配置器管理，并显式处理 `AMConfig.ini.orig` 以避免被旧内嵌默认值覆盖。
- 资源包 `teknoparrot.ini` 带 `[Authentication] NetID` 等机器/个人标识，旧 `W6W10JPN05` 状态文件也可能记录历史进度；这些值不得写入示例配置、日志或导出文件，实例初始化时应使用占位/用户输入并隔离可变存档。

## 8. 关键流程

### 8.1 首次启动

1. 展示隐私/本地运行说明与权限说明。
2. 选择资源根：默认应用专属外部目录，或通过 SAF 选择已有解压目录。
3. 若使用专属目录且尚无有效资源，引导放入 `W6W_Tsingtao.7z` 后使用内置 7z 解压（前台服务显示进度，可选跳过并在电脑/ADB 准备）；完成后自动执行锚点与关键伴随文件预检。
4. 导入运行时 ZIP 包（文件选择或 ADB 预置），校验 `runtime-manifest.toml`、关键依赖与 OpenParrot 源码构建来源并解压到私有目录。
5. 预检：运行时版本/关键 DLL、`wmn6r.exe` 锚点与关键伴随文件、实例目录可写性、共享 prefix 初始化与端口占用。
6. 进入仪表盘。

### 8.2 启动游戏链

1. 预检资源锚点、运行时包（DXVK D3D11 或配置的 WineD3D、`D3DCOMPILER_43.dll`、MSVC、Media Foundation）、OpenParrot 源码构建件与端口（TCP/UDP 50765、TCP 12345 等）。
2. 准备隔离实例目录：初始化 `auth` 的 `AMConfig.ini`/`WritableConfig.ini`（处理 `.orig` 与 6RR 配置），写入 `game` 的 `teknoparrot.ini`（`TerminalMode=0`、`TerminalEmulator=0`，按需设置 `NetworkAdapterIP`）；使用共享 Wine prefix。
3. 通过 `OpenParrotLoader64` 与源码构建的 `OpenParrot64` 启动 `AMAuthd.exe`（工作目录 `auth`/`AMCUS`）；检查进程存活、`iauthdll.dll` 注册结果与 `MuchaBin/muchacd.exe`（TCP 12345）就绪，失败则终止并上报日志。
4. 通过 `OpenParrotLoader64` 启动 `wmn6r.exe`（工作目录 `game`/`W6W10JPN05`，加载 OpenParrot 6R 逻辑）；默认使用 DXVK D3D11，失败时按配置回退 WineD3D。
5. 进入游戏页面，启用触控/陀螺仪/手柄输入叠层；启动失败时按依赖逆序清理并保留日志。

### 8.3 启动真实终端

1. 在“终端机”页面选择真实终端；若认证链路尚未运行，先按 8.2 的认证步骤启动 `AMAuthd.exe`/`muchacd.exe` 并确认就绪；若已在运行则共享该认证链路。
2. 预检端口与实例目录，准备真实终端独立实例目录，写入 `TerminalMode=1`、`TerminalEmulator=0` 的实例配置，保留游戏主实例 `TerminalMode=0`；共享 Wine prefix。
3. 通过 OpenParrot 加载器启动第二 `wmn6r.exe` 实例（Wine + Box64）；允许与游戏主实例并发运行。
4. 可切换前后台查看游戏或终端画面；真实终端停止后回到“已停止”，不影响游戏与共享认证服务（认证服务在最后一个依赖实例停止后关闭）。
5. 未来引入通过准入的开源模拟终端时，终端提供方之间仍严格互斥：启动另一方前必须停止当前提供方并确认 50765/组播释放；MVP 不包含该流程。

### 8.4 停止与异常处理

- 停止顺序：先停止游戏主实例与真实终端实例，再在无依赖实例时停止 `AMAuthd.exe`（及其 `muchacd.exe` 守护进程）；共享认证时确保在最后一个依赖实例停止后再关闭认证链路。
- 内置解压取消/失败时停止前台服务并清理临时目录；已有有效资源保持不变，界面给出空间不足、压缩包损坏、锚点校验失败等可读原因。
- 锚点缺失、运行时缺失、关键 DLL 缺失、`iauthdll.dll` 注册失败、Media Foundation 初始化异常、端口冲突、实例崩溃分别给出可读错误与日志入口。
- 崩溃后保留日志与最后一次配置，不自动无限重启。

## 9. MVP 验收标准

MVP 以“全链路完整可玩”为目标，至少满足：

1. 运行时 ZIP 包可导入并通过 `runtime-manifest.toml` 完整性校验；清单记录 OpenParrot 源码构建来源、补丁、构建号与关键依赖 SHA-256；预构建旧件只能通过高级原始 TOML 启用并强制 `TerminalEmulator=false`。
2. 默认使用应用专属外部目录，同时支持 SAF 作为可选资源根；文件级锚点检查正确。
3. 可选内置 7z 解压可在 `arm64-v8a` 设备上通过前台服务/通知执行，支持进度与取消，临时目录校验后原子切换，失败能清理且不破坏已有资源。
4. 通过 Wine + Box64 与 DXVK Direct3D 11（`d3d11.dll`/`dxgi.dll` + `D3DCOMPILER_43.dll` 可解析）启动 `wmn6r.exe`，进入游戏并响应输入；可配置回退 WineD3D 并记录实际后端。
5. 认证链路按“先 `AMAuthd.exe`、后 `wmn6r.exe`”启动，`iauthdll.dll` 注册与 `MuchaBin/muchacd.exe`（TCP 12345）状态可观测；Media Foundation 等关键依赖状态在日志中可诊断。
6. MVP 仅启用真实终端（`TerminalMode=1` 第二实例），默认配置中不存在可用的模拟终端入口；资源包内未知 `MaxiTerminal-6W` 不被启动或编辑。
7. 真实终端可从“终端机”页面启动，能与游戏主实例并发运行并共享认证链路与 Wine prefix，同时各自隔离工作目录、配置、状态与日志。
8. 触控虚拟控件支持预设布局及位置/大小/透明度自定义；陀螺仪方向盘、外接手柄/键盘、按键自定义映射均可用；转向来源互斥且其他动作可叠加。
9. TOML 配置可编辑并校验，深色街机风默认主题与跟随系统切换可用；日志支持文本/JSON 切换、模块/级别过滤、每实例 10 MB × 5 轮转与脱敏 ZIP 导出。
10. 流水线可执行资源锚点与子模块前置检查、文档校验。
11. 资源、运行时包、证书与日志不会被提交到 Git；导出与日志不包含私钥、`NetID` 等敏感信息。

## 10. 风险与待验证项

| 风险/待验证项 | 影响 | 应对方向 |
| --- | --- | --- |
| Mali/天玑设备的 Vulkan 驱动差异与性能波动 | 可能出现渲染异常、黑屏或帧率不足 | 以 Mali/天玑为主测试机型，DXVK D3D11 (+DXGI) 为主、回退 WineD3D，双档图形配置与日志记录实际驱动 |
| 无 root 环境下 proot/容器、Wine 与 Box64 的兼容性限制 | 部分能力不可用或进程启动失败 | 运行时包清单中明确限制，优先验证无 root 路径，不依赖系统分区修改 |
| Android 10+ 应用目录执行限制（W^X）与 `targetSdk 28` 策略 | proot/Box64/Wine 可执行文件无法从应用私有目录启动 | M1/M2 真机验证固定 `targetSdk 28` 方案；不可行时评估只读 native 库等替代路径并记录版本差异 |
| 内置 7z 解压模块的 ARM64 兼容、许可证、存储与中断清理 | 解压慢、空间不足、原生崩溃或切换失败 | 固定解压库版本与许可证，剩余空间预检，临时目录同卷原子切换，前台服务可取消并清理，失败保留旧资源 |
| Media Foundation（`MF.dll`/`MFPlat.DLL`/`MFReadWrite.dll`）在 Wine 下的实现覆盖不足 | 启动、媒体或设备枚举失败/崩溃 | 预检并记录 MF DLL 来源与加载日志；评估运行时原生组件或兼容设置，明确不支持边界 |
| AMAuthd 配置覆盖、`iauthdll.dll` 注册失败与网络 hook 偏差 | 认证失败、消息框阻塞、无法连接认证服务 | 隔离目录重建配置、预置 `.orig`/修正内嵌 6RR 配置、监控注册与 TCP 12345、非交互式错误上报 |
| OpenParrot 源码与资源包预构建件能力/6RR 适配漂移 | 缺少 Android 网络修复、`AMConfig` 回退为 WMMT6 配置、hasp 钩子未命中 | 通过 Windows/MSVC CI 源码构建并应用项目补丁，固定提交/补丁/哈希；真机回归通过后再替换预构建件 |
| 真实终端与游戏主实例并发时的共享 prefix/认证、端口、音频与 GPU 资源竞争 | 真实终端不稳定或互相干扰 | 共享认证链路与 prefix 先按决策验证；实例工作目录、配置与日志隔离；启动前检测端口与内存，异常时可串行排障 |
| 未来模拟终端开源仓库准入与外部依赖 | 找不到兼容仓库或外部 HTTPS 代理/组播在 Android 受限 | MVP 强制仅真实终端；后续按仓库提交/许可证/兼容性审查，明确外部代理与 `rejectUnauthorized=false` 风险并验证 `MulticastLock`/loopback |
| 陀螺仪手感与设备方向差异 | 操作体验差 | 提供校准、死区、灵敏度、反向与多映射配置，并允许自定义控件布局 |

## 11. 实施路线

| 阶段 | 内容 |
| --- | --- |
| M0（当前） | 仓库、文档、资源目录、OpenParrot 子模块、设计决策 |
| M1 | Android 工程骨架（MVVM + Hilt + Compose Navigation + DataStore）、全局横屏、深色街机风/跟随系统主题与 5 个页面导航、TOML 配置（表单 + 高级编辑）、默认专属资源目录 + 可选 SAF、文件锚点预检、可选内置 ARM64 7z 解压与前台服务；验证 `targetSdk 28`/Android 10+ 执行限制 |
| M2 | 运行时 ZIP + TOML 清单格式与导入校验、共享 Wine prefix、无 root proot/容器启动、Wine + Box64 最小启动链路、DXVK D3D11 + WineD3D 回退、`D3DCOMPILER_43`/MSVC/Media Foundation 依赖探测、OpenParrot 源码构建与加载器注入 |
| M3 | 进程编排（先认证后游戏）、认证链路（`AMAuthd`/`muchacd`/`iauthdll`）与游戏完整启动；真实终端第二实例启动（`TerminalMode=1`、`TerminalEmulator=0`） |
| M4 | 触控虚拟控件（预设布局、拖动/缩放/透明度）、陀螺仪方向盘、外接手柄/键盘与自定义映射、转向来源互斥与动作叠加 |
| M5 | 游戏与真实终端并发、共享认证与共享 prefix 真机验证、日志文本/JSON、10 MB × 5 轮转与脱敏 ZIP 导出、配置编辑完善、OpenParrot 调试回退保护与流水线校验完善 |

开源模拟终端提供方不在 MVP 路线内；仅在找到并验证兼容的开源仓库、固定提交与许可证后作为后续独立模块评估接入。
