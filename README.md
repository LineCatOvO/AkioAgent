# AkioAgent

AkioAgent 是一个**纯 Android 本地运行**的湾岸 6R（W6W）运行壳应用。项目名中的 "Agent" 仅为项目名称，不代表项目内存在独立的 Agent 架构组件或远程控制端。

应用本身负责资源导入、解压与校验、Wine + Box64 兼容层管理、进程编排、终端管理、输入映射、日志查看与配置管理，目标是让 `wmn6r.exe` 在 Android 设备上完成从启动到可玩的完整链路。

## 核心设计决策

| 项目 | 决策 |
| --- | --- |
| 产品形态 | 单一 Android App |
| 运行方式 | 纯 Android 本地运行，应用内集成 Wine + Box64 |
| 兼容层实现 | 项目自建并维护运行时包（Wine + Box64 + DXVK D3D11/WineD3D + proot/容器启动器；VKD3D 非 W6W 必需） |
| Root 要求 | 无需 root，普通 `arm64-v8a` Android 8.0+ 设备即可运行 |
| 技术栈 | Kotlin + Jetpack Compose Material 3 |
| 代码架构 | MVVM + Repository + Hilt + DataStore + TOML 配置文件 + Compose Navigation |
| 最低系统 | Android 8.0（API 26） |
| 目标 ABI | `arm64-v8a`（Box64 运行 x86_64 组件） |
| Android 执行策略 | MVP 初始固定 `targetSdk 28`（`compileSdk` 可较新），在真机验证 Android 10+ 执行限制；若不可行再评估只读 native 库等替代路径 |
| 图形转译 | 主路径 DXVK（Direct3D 11 + DXGI），必要时回退 WineD3D；VKD3D（Direct3D 12）不参与 W6W 必需链路 |
| GPU 适配 | Mali/天玑优先，同时保留通用 Vulkan 回退 |
| 界面 | 全局横屏；深色街机风默认，可切换跟随系统；仪表盘 + 底部导航 |
| 运行时交付 | APK 不内置兼容层；按需导入项目自建运行时 ZIP 包，包内附 TOML 清单与 SHA-256 |
| 资源位置 | 默认使用应用专属外部目录；SAF 目录可选 |
| 资源解压 | APK 内置 `arm64-v8a` 原生 7z 解压模块；可选解压到专属目录，前台服务 + 通知显示进度，临时目录完成后校验锚点并原子切换 |
| 文件级锚点 | `<资源根>/6rr/W6W_Tsingtao/W6W10JPN05/wmn6r.exe` |
| 认证链路 | `W6W10JPN05/AMCUS/AMAuthd.exe` 先于 `wmn6r.exe` 启动；配置指向 `MuchaBin/muchacd.exe`（TCP 12345）与 `iauthdll.dll` |
| 终端模式 | MVP 仅启用真实终端（第二 `wmn6r.exe` 实例，`TerminalMode=1`）；模拟终端须来自已核实的开源仓库，找到前不启用；两种终端互斥并始终设置 OpenParrot `TerminalEmulator=0` |
| 输入方式 | 触控虚拟控件（预设布局 + 拖动/缩放/透明度）、陀螺仪方向盘、外接手柄/键盘；转向来源互斥，其他动作可叠加 |
| 配置与日志 | TOML 配置（常用项表单 + 高级原始编辑）；文本/JSON 可切换；每实例 10 MB × 5 轮转，手动导出脱敏 ZIP |
| OpenParrot | 子模块跟踪源码；Android 运行时优先使用项目源码构建件，旧预构建件仅通过高级原始 TOML 显式启用调试回退 |
| 流水线 | 资源/子模块前置检查 + 文档校验 |

## 仓库结构

```text
.
├── .gitignore          # 忽略 resources/ 下的所有本地资源
├── README.md           # 项目概览
├── docs/
│   ├── DESIGN.md       # 项目详细设计
│   ├── RESOURCES.md    # Android 资源目录、导入方式与锚点
│   ├── TERMINAL.md     # 终端模式分析、真实终端设计与模拟终端开源准入
│   └── PIPELINE.md     # 流水线设计
├── third_party/
│   └── OpenParrot/     # 环境模拟子模块（teknogods/OpenParrot）
└── resources/          # 本地资源目录（Git 忽略，不入库）
    ├── W6W_Tsingtao.7z
    └── 6rr/
        └── W6W_Tsingtao/
            └── W6W10JPN05/
                └── wmn6r.exe   # 6R 主程序 / 文件级锚点
```

`resources/` 仅用于开发机准备与校验资源，不会进入版本控制。在 Android 设备上，默认使用应用专属外部目录；也可通过 SAF 指定已有解压目录。App 提供可选的 7z 解压导入：由 APK 内置的 `arm64-v8a` 原生模块解压到临时目录，经前台服务通知展示进度，完成后校验锚点并原子切换到专属资源目录；取消或失败时清理临时目录，不提供断点续解。

## 资源前置检查

资源根目录下必须存在以下文件：

```text
6rr/W6W_Tsingtao/W6W10JPN05/wmn6r.exe
```

- 压缩包内不存在 `wmnt6rr.exe`，不应再以该文件名作为判断条件。
- TeknoParrot 的 `WMMT6RR.xml` 配置同样指向 `wmn6r.exe`。
- 检查必须使用文件级判断，只有目录存在不算就绪。
- `wmn6r.exe` 为 x64 PE 且使用 Direct3D 11；关键依赖还包括 `d3d11.dll`、`dxgi.dll`、`D3DCOMPILER_43.dll`、`MSVCR100.dll`、`MSVCP100.dll`、游戏自带 DLL，以及 Media Foundation（`MF.dll`、`MFPlat.DLL`、`MFReadWrite.dll`）。缺失的依赖由 Wine 内置或运行时包提供；Media Foundation 是 Wine 下的重点兼容性风险。

开发机在仓库根目录检查：

```bash
test -f resources/6rr/W6W_Tsingtao/W6W10JPN05/wmn6r.exe \
  && echo "resource anchor: OK" \
  || echo "resource anchor: MISSING"
```

资源准备与 Android 目录说明见 [docs/RESOURCES.md](docs/RESOURCES.md)。

## 终端模式说明

- **真实终端（MVP 唯一启用的终端提供方）**：以 `TerminalMode=1` 启动第二个 `wmn6r.exe` 实例。`WMMT6RR.xml` 同时声明双可执行文件，要求先启动 `AMCUS/AMAuthd.exe`，再启动游戏。真实终端可与游戏主实例并发运行并共享同一认证链路；两者使用隔离的工作目录与可变文件，Wine prefix 共享。
- **模拟终端（暂不启用）**：作为独立可选模块后续接入，资源包内 `MaxiTerminal-6W` 来源与版本未确认，不进入 MVP 运行链路。项目要求模拟终端必须来自可核实的开源仓库并固定提交与许可证；在找到与 W6W 终端协议/资源兼容的仓库并通过验证前，强制只能使用真实终端。资源包内的 `MaxiTerminal-6W` 仅作为协议研究样本保留，文件保持原样。
- **OpenParrot 内置模拟线程**：`TerminalMode=0` 时若 `TerminalEmulator=1` 会创建 `SpamMulticast` 线程并占用 UDP 50765 与组播 `225.0.0.1`。所有实例固定 `TerminalEmulator=0`；未来启用开源模拟终端时也必须遵守终端提供方互斥。

## 环境模拟：OpenParrot

- 子模块路径：`third_party/OpenParrot/`
- 上游仓库：`https://github.com/teknogods/OpenParrot.git`
- 固定提交：`fc8ba63`
- 双可执行文件：`TeknoParrot/GameProfiles/WMMT6RR.xml` 声明 `HasTwoExecutables=true`、`LaunchSecondExecutableFirst=true`，启动顺序为 `AMCUS/AMAuthd.exe` → `wmn6r.exe`；同时包含 `AmAuthD64` 与 `WMMT6R` 的 OpenParrot 处理逻辑。
- 加载器接口：源码 `OpenParrotLoader64.exe <core> <exe> [param]`，当前源码会在 `<core>` 后追加 `.dll`（因此传给适配器的是不带扩展名的核心路径，具体以构建件实测为准）；支持 `TP_GAME_WORKING_DIRECTORY`、`TP_LOADER_MANAGED_INIT`、`TP_REMOTETHREAD`、`TP_POSTSTART_REMOTETHREAD_MS`、`TP_ENTRYPOINT_REMOTETHREAD_MS`、`TP_PRELOAD_DLL`。
- **源码构建优先**：源码包含 `ANDROID_ALSA_SERVER` 网络修复、加载器托管初始化与 Wine/Box64 注入流程；资源包内 2024-05-30 的预构建 `OpenParrot64.dll`/`OpenParrotLoader64.exe` 缺少这些字符串与能力。Android 运行时包应由项目从源码构建并在 Windows/MSVC CI 产出、固定哈希；当前仓库尚无 Linux 构建脚本。
- **替换前需解决的版本漂移**：源码 `AmAuthGame64.cpp` 内嵌 `AMConfig` 是较旧的 WMMT6 默认值，而资源包与预构建 DLL 使用 6RR 配置（`W6W1`/`05.03`/`W6W`）；源码 `WMMT6R.cpp` 钩子指向 `hasp_windows_x64_28756.dll`，而 6R 主程序实际导入 `hasp_windows_x64_30382.dll`。源码构建需通过项目补丁与回归验证对齐。
- **调试回退**：旧预构建件只允许在高级原始 TOML 中设置 `openparrot_build = "prebuilt"` 启用，保存时显示警告并强制 `terminal_emulator = false`，运行日志标记“调试回退”。普通界面不提供该开关。

克隆后初始化子模块：

```bash
git submodule update --init --recursive
```

## 文档索引

| 文档 | 内容 |
| --- | --- |
| [docs/DESIGN.md](docs/DESIGN.md) | 产品定位、架构、模块、配置、输入、日志、验收标准、风险与路线图 |
| [docs/RESOURCES.md](docs/RESOURCES.md) | Android 资源准备、专属目录与 SAF、内置解压、锚点、压缩包信息、运行时依赖与资源边界 |
| [docs/TERMINAL.md](docs/TERMINAL.md) | 终端模式证据、真实终端设计、模拟终端开源准入与互斥/隔离策略 |
| [docs/PIPELINE.md](docs/PIPELINE.md) | 流水线阶段、前置检查脚本、文档校验与失败处理 |
