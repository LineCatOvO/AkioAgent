# 终端模式分析与设计

## 1. 结论

对资源包、`wmn6r.exe` 与 OpenParrot 源码的分析，以及交互决策结果如下：

1. **MVP 仅启用真实终端**：通过 `teknoparrot.ini` 中的 `TerminalMode=1` 启动第二个 `wmn6r.exe` 实例。`WMMT6RR.xml` 同时声明双可执行文件 `AMCUS/AMAuthd.exe` + `wmn6r.exe`，并要求 `LaunchSecondExecutableFirst=true`，因此真实终端同样依赖先行的认证链路。
2. **资源包内 `MaxiTerminal-6W` 不进入 MVP 运行链路**：它是来源与版本未确认的模拟终端 Node.js 服务，项目不启动它、不编辑其 `config.json`、不将其所需 Node 运行时纳入 MVP 运行时包。它仅作为协议与互斥关系的研究样本保留在资源目录。
3. **模拟终端必须来自已核实的开源仓库**：在找到并验证与 W6W 终端协议/资源兼容的开源仓库、固定提交、构建方式与许可证之前，强制只能使用真实终端。调研发现 `kKsk03/MaxiTerminalX` 是 Tauri + React 的桌面重实现，与资源包内 Node.js 版 `MaxiTerminal-6W` 并非同一实现，也未验证协议兼容，不采用为替代实现；目前没有已核实可用的等价开源仓库。
4. **OpenParrot 内置模拟线程不启用**：`TerminalMode=0` 时若 `[General] TerminalEmulator=1`，OpenParrot 会创建 `SpamMulticast` 线程；它同样使用 UDP 50765 与组播 `225.0.0.1`。MVP 所有实例始终设置 `TerminalEmulator=0`，`TerminalMode=1` 分支也不会创建该线程。
5. **Android/Wine 网络修复只在较新源码中**：源码在 `ANDROID_ALSA_SERVER` 环境下改用临时源端口发送终端包，并在 `NetworkAdapterIP` 为空/`0.0.0.0` 时改用 `127.0.0.1` loopback；资源包预构建 `OpenParrot64.dll` 不含该环境变量字符串，Android 运行时必须优先使用项目源码构建件。
6. **真实终端可与游戏主实例并发并共享认证**：两者共享同一认证链路与 Wine prefix，同时各自隔离工作目录、可变配置、状态与日志。终端提供方之间仍互斥；MVP 中只有一个提供方（真实终端），未来开源模拟终端接入后也须遵守互斥。

## 2. 研究证据

### 2.1 资源包 `MaxiTerminal-6W`（仅研究样本，不在 MVP 运行）

- 根目录 `终端机模拟.bat` 与 `MaxiTerminal-6W/终端机模拟.bat` 均进入目录并执行 `node .` / `node index.js`。
- `MaxiTerminal-6W/package.json` 的 description 为 `A terminal emulator for the Maximum Tune game series.`；依赖为 `express`、`protobufjs`、`nconf`、`express-http-proxy`、`pug` 等纯 JS 包（UDP 使用 Node 内置 `dgram`），无原生插件/编译步骤。
- `MaxiTerminal-6W/index.js`：
  - 使用 Node.js `dgram` 创建 UDP4 socket（`reuseAddr: true`），调用 `server.bind(50765, localIP)` 并 `server.addMembership("225.0.0.1")`。
  - 周期性向 `50765 / 225.0.0.1` 广播终端心跳、批设置、信息与活动状态（protobuf 编码，约 150 ms 间隔）。
  - 通过 HTTPS 监听 50765，加载 `certs/server.crt` 与 `certs/server.key`。
  - `certs/server.crt` 的 SHA-256 与游戏 `W6W10JPN05/data_jp/network/certs/v388-ca-cert.pem` 一致（`40008d1c…e2158`），与 `certs/server.key` 匹配；私钥不得入库或导出。
  - 当前 `index.js` 将所有 HTTPS 请求代理到 `https://tsingtao.wm6rr.plus:9924`（追加 `/wmmt6` 前缀），并设置上游 `rejectUnauthorized = false`。这是该历史版本的外部网络依赖与 TLS 校验风险；由于 MVP 不运行它，该风险不进入当前运行链路，也不得在未审查的情况下被后续实现继承。
- `MaxiTerminal-6W/config.js` 使用 `nconf` 加载 `config.json`，并保留 `adapter_ip`、`online_mode`、`server_uri` 等默认值（`config.js` 中的 `server_uri` 与 `index.js` 代理字面量不是同一路径，不能将其视为当前代理配置）。
- `MaxiTerminal-6W/config.json` 使用 UTF-8 中文键名保存投币、单局花费、免费游玩、活动模式等参数（值为字符串）。MVP 不提供对此文件的编辑入口，资源文件保持原样；后续模拟终端必须作为独立模块来自已核实开源仓库，该未知版本不得直接启用。

### 2.2 `wmn6r.exe` 的真实终端模式与双可执行文件

- `W6W10JPN05/teknoparrot.ini` 存在：

```ini
[General]
NetworkAdapterIP=
ServerHost=tsingtao.wm6rr.plus
TerminalMode=0
WhiteScreenFix=0
```

- `TeknoParrot/GameProfiles/WMMT6RR.xml` 中同时存在：

```xml
<ExecutableName>wmn6r.exe</ExecutableName>
<ExecutableName2>amauthd.exe</ExecutableName2>
<HasTwoExecutables>true</HasTwoExecutables>
<LaunchSecondExecutableFirst>true</LaunchSecondExecutableFirst>
<GamePath2>..\W6W10JPN05\AMCUS\AMAuthd.exe</GamePath2>
```

- 因此真实终端通过同一主程序以 `TerminalMode=1` 启动第二实例即可实现；启动前必须确保认证服务 `AMAuthd.exe` 已先启动，且实例配置显式设置 `TerminalEmulator=0`。

### 2.3 OpenParrot 终端分支与网络修复

- `third_party/OpenParrot/OpenParrot/src/Functions/Games/ES3X/WMMT6R.cpp`：
  - `TerminalMode` 为真时 `isTerminal=true`，`GenerateDongleData(isTerminal)` 使用终端侧 dongle 数据，并跳过普通游戏补丁（`safeJMP(... ReturnTrue)`）。
  - 在 `TerminalMode=0` 分支，只有 `General.TerminalEmulator` 为真时才会 `CreateThread(..., SpamMulticast, ...)`；`TerminalMode=1` 不会创建该线程。
  - `SpamMulticast` 在非 Android 环境下绑定 `NetworkAdapterIP:50765` 并加入组播 `225.0.0.1`；在 `ANDROID_ALSA_SERVER` 环境下为避免占用游戏接收端口，改用临时源端口发送，不绑定 50765。
  - 当 `NetworkAdapterIP` 为空时 `ipaddr` 默认为 `0.0.0.0`；Android 传输在该值下将发送目标改为 `127.0.0.1:50765`（注释说明 Android 不会把组播路由进 Winlator 网络命名空间）。
  - `Hook_bind` 把发往 `192.168.96.20:50765` 的 bind 重定向为 `NetworkAdapterIP:50765`（默认 `0.0.0.0:50765`）。
- 资源包预构建 `OpenParrot64.dll` 中不存在 `ANDROID_ALSA_SERVER` 字符串，说明该预构建件不含 Android/Wine 传输修复；源码构建件才具备上述分支。预构建件仅允许高级调试回退，且必须保持 `TerminalEmulator=0`。

### 2.4 模拟终端开源仓库调研

- 在 GitHub 检索 `MaxiTerminal`、`MaxiTerminal-6W`、`WMMT6`/`wangan terminal` 等关键词，未找到与资源包内 Node.js `MaxiTerminal-6W` 对应、可直接替换的公开仓库。
- 检索到 `https://github.com/kKsk03/MaxiTerminalX`：描述为 “Reimplementation of Wangan Maxi Terminal”，技术栈为 Tauri + React 桌面应用，并非资源包内 Node.js 服务；许可证与 W6W 协议兼容性未完成审查，不能假定可运行于 Android 本地 Node，也不能直接复用其配置/证书/网络行为。
- 因此 MVP 结论保持：**在找到并核实对应开源仓库前，只允许真实终端**。

未来模拟终端提供方准入清单（全部满足后才可接入）：

1. 明确的公开仓库 URL、固定提交哈希、许可证与构建说明。
2. 可复现的构建流程与产物校验（哈希、依赖锁定），不得直接使用来源不明的资源包二进制或脚本。
3. 与 `wmn6r.exe` 终端协议的兼容性验证方案，以及 UDP/HTTPS 50765、组播/loopback 行为说明。
4. 外部 HTTPS 代理、TLS 校验设置、证书与私钥处理方式的显式审查；不得隐藏外部依赖或导出私钥。
5. 独立模块与 Android Node 运行时版本清单，以及 `MulticastLock`、本地网络权限和失败降级行为验证。

## 3. 终端能力对比

| 项目 | 真实终端（MVP 启用） | 资源包 `MaxiTerminal-6W`（研究样本） | OpenParrot 内置 `TerminalEmulator` |
| --- | --- | --- | --- |
| 实现 | 第二个 `wmn6r.exe` 实例 | 历史 Node.js 模拟服务 | OpenParrot `SpamMulticast` 线程 |
| 配置关键项 | 实例 `teknoparrot.ini` → `TerminalMode=1`、`TerminalEmulator=0` | `MaxiTerminal-6W/config.json`（不由 App 编辑） | `[General] TerminalMode=0` + `TerminalEmulator=1` |
| 运行位置 | Wine + Box64 环境中的第二游戏实例 | 不运行 | 不运行 |
| MVP 状态 | 唯一终端提供方，可与游戏主实例并发 | 仅研究证据，不作为运行前置 | 强制关闭 |
| 资源占用 | 高（第二个 Wine/游戏实例，占用 CPU/GPU/内存） | 不适用 | 不适用 |
| 端口/协议 | 由 `wmn6r.exe`/OpenParrot 终端模式实现；与游戏主实例的端口共享需真机验证 | 历史样本使用 TCP/UDP 50765、组播 `225.0.0.1`、外部 HTTPS 代理 | 源码修复后临时源端口/loopback，不绑定 50765；仍禁止启用 |

## 4. 运行模式与互斥策略

MVP 终端提供方状态：

```text
TerminalProvider = Real | Stopped
```

规则：

1. MVP 只允许真实终端启动；启动真实终端需要先确保认证链路就绪，可与游戏主实例同时运行，共享认证链路与共享 Wine prefix。
2. 所有游戏/终端实例的 `teknoparrot.ini` 固定 `TerminalEmulator=0`；即使 `openparrot_build="prebuilt"` 也由校验器强制关闭。
3. 资源包内 `MaxiTerminal-6W` 不被启动、不被修改配置、不参与端口预检之外的流程；模拟终端入口在 UI 中显示未启用，等待开源仓库准入。
4. 同一时间只允许一个真实终端实例与一个游戏主实例；系统不允许通过重复点击或外部脚本额外启动第三个 `wmn6r.exe` 实例。
5. 停止真实终端不影响游戏主实例；共享认证链路只在所有依赖实例停止后关闭。
6. 启动失败时回滚到“已停止”，展示失败原因与日志入口，不自动循环重启。

未来若接入已准入的开源模拟终端，额外规则如下（非 MVP）：

- 终端提供方扩展为 `Simulated | Real | Stopped`，两者互斥。
- 从真实终端切换时先停止真实终端实例并确认配置与端口释放；从模拟终端切换时先停止模拟终端并确认 50765/组播释放，再按需启动真实终端。
- 模拟终端仍使用独立 Node 运行时与源代码构建产物，必须显式记录外部依赖、代理与证书处理，不得复用资源包内未知版本。

## 5. 实例配置与隔离

游戏主实例与真实终端实例来自同一个 `W6W10JPN05` 目录，但运行配置必须隔离；认证链路共享：

| 实例/工作目录 | 关键配置 | 说明 |
| --- | --- | --- |
| 认证实例（`AMCUS` 工作目录） | `AMConfig.ini`、`WritableConfig.ini`、`AMConfig.ini.orig` | OpenParrot `AmAuthD64` 注入后处理；认证服务先于游戏启动，游戏与真实终端共享该实例 |
| 游戏主实例（`W6W10JPN05` 工作目录） | `teknoparrot.ini`：`TerminalMode=0`、`TerminalEmulator=0` | 与游戏主流程配合；可变状态隔离 |
| 真实终端实例 | `teknoparrot.ini`：`TerminalMode=1`、`TerminalEmulator=0` | 第二 `wmn6r.exe`；可与游戏主实例并发，可变状态隔离 |

设计要求：

- 不原地反复修改共享 `teknoparrot.ini` 作为唯一隔离手段；为 `auth`、`game`、`terminal` 准备独立工作目录、配置覆盖或副本。
- 三者共享一个 Wine prefix（共享 DXVK/MSVC/注册表与初始化状态），实例工作目录、可变配置、日志和存档 MUST 隔离。
- 只读游戏数据（`data/`、`data_jp/` 等）尽量共享，避免复制整套 12.64 GiB 资源；`W6W10JPN05/FBK_*.bin`、`F*_W6W.bin*`、`G*_W6W*`、`TP/` 等历史进度/状态与 `teknoparrot.ini` 中的 `[Authentication] NetID` 不得作为共享可变状态或写进日志/导出。
- 可变文件（INI/JSON、`TP/` 设置与存档、状态文件、日志）按实例隔离，避免两实例写冲突。
- **认证配置初始化**：资源包 `AMCUS/AMConfig.ini` 是历史修改过的 6RR 配置（`W6W1`/`05.03`/`W6W`、`auth_server_url=https://0.0.0.0:10082/`），而 OpenParrot 源码 `AmAuthGame64.cpp` 内嵌默认配置是较旧的 WMMT6 值（`WM61`/`03.04`/`WM6` 等）。`prepareWMMT()` 仅在 `AMConfig.ini.orig` 不存在时把现有 `AMConfig.ini` 备份为 `.orig` 并写入内嵌配置；`WritableConfig.ini` 仅在不存在时写入。因此实例准备器必须显式生成/校验 6RR `AMConfig.ini` 并处理 `.orig`（或由源码构建补丁修正内嵌配置），同时不复用资源包内的旧日志（`muchacd.log`、`muchaapp.log` 等）。
- 资源包中的 `AMCUS/iauthdll.dll`、`MuchaBin/muchacd.exe`、证书文件可来自资源或运行时；`iauthdll.dll` 由 `DllRegisterServer` 注册，失败可能导致阻塞式消息框，必须在设备上验证。
- `AMConfig.ini` 中认证与下载相关端口/地址还包括 `10082`、`8765`、`12345` 等，启动预检应记录这些配置与实际监听/连接情况；不得直接照搬配置里的 `E:\` 等 Windows 路径到实例目录。
- 真实终端与游戏主实例并发时，共享认证服务与共享 prefix 的稳定性在 M5 真机验证；如出现写入竞争，优先检查配置/状态隔离是否完整，而不是退回复制整套资源。

## 6. 界面设计

底部导航保留“终端机”一级页面：

- 顶部：当前终端状态卡片（真实终端 / 已停止；模拟终端卡片标注“未启用，等待开源仓库准入”），显示 `TerminalEmulator` 固定关闭状态。
- 操作按钮：真实终端启动、停止、重启、前台/后台查看。
- 状态信息：进程 PID、运行时长、50765/12345 等端口与认证服务状态、最近错误。
- 配置入口：查看真实终端实例的 `TerminalMode=1`、`TerminalEmulator=0` 与相关启动配置；主游戏实例保持 `TerminalMode=0`。MVP 不提供资源包 `MaxiTerminal-6W/config.json` 编辑。
- 日志入口：跳转日志页并预筛选 `terminal`/`auth` 实例来源；不展示或追加资源包内旧日志。
- 安全：证书文件仅作为研究/只读引用，界面不展示 `certs/server.key`，日志与导出不得包含私钥或 `NetID` 等敏感值。

## 7. 启动流程设计

### 7.1 真实终端

1. 确保游戏主实例配置为 `TerminalMode=0`、`TerminalEmulator=0`；若认证链路尚未运行，先通过加载器启动 `AMAuthd.exe`（及 `muchacd.exe`）并确认 `iauthdll.dll` 注册与 TCP 12345 就绪。
2. 检查资源锚点与运行时包；确认共享 Wine prefix 可用，准备真实终端独立工作目录。
3. 写入真实终端实例的隔离配置：`TerminalMode=1`、`TerminalEmulator=0`，不修改游戏主实例配置与可变文件。
4. 通过源码构建的 OpenParrot 加载器与 Wine + Box64 启动第二 `wmn6r.exe` 实例；允许与游戏主实例并发运行并共享认证服务。
5. 在“终端机”页面展示运行状态与日志，允许切换前台/后台；停止后回到“已停止”，游戏主实例继续运行。

### 7.2 停止与切换

1. 停止真实终端时独立结束第二 `wmn6r.exe` 实例，确认其工作目录与日志落盘；不停止游戏主实例。
2. 停止游戏主实例后，若真实终端仍在运行则保留共享认证链路；所有依赖实例停止后再停止 `AMAuthd.exe`/`muchacd.exe`。
3. MVP 不存在模拟/真实终端切换流程。未来模拟终端通过准入后，必须在启动另一方前停止当前终端提供方并验证端口/组播释放。

### 7.3 未来模拟终端接入（非 MVP）

1. 完成第 2.4 节开源仓库准入清单，固定仓库 URL、提交、许可证、构建产物哈希与 Android Node 运行时版本。
2. 以独立模块封装启动、停止、配置和日志；证书/私钥只读管理，不提供私钥导出，配置编辑若开放则须保留 UTF-8 中文键名并做表单/原始校验。
3. 验证 50765 TCP/UDP、Android `MulticastLock`、Wine loopback/命名空间互通、外部 HTTPS 代理与 `rejectUnauthorized=false` 风险；通过后再打开模拟终端入口，并实现与真实终端的互斥切换。

## 8. 验收要点

- MVP 中真实终端可通过 `TerminalMode=1` 启动与停止，且不影响游戏主实例配置与运行状态。
- 游戏主实例与真实终端可并发运行，共享认证链路与 Wine prefix；工作目录、配置、存档与日志互相隔离。
- 所有实例的 `TerminalEmulator` 始终关闭；资源包内未知 `MaxiTerminal-6W` 不被启动、配置编辑或写入运行时依赖。
- 终端页可查看真实终端状态、PID、认证状态、端口与日志，并能在异常时给出明确错误。
- 未来模拟终端在未通过开源仓库准入前不可在 UI 或 TOML 中启用（`terminal.provider` 仅接受 `real`）。

## 9. 待验证项

1. `TerminalMode=1` 第二实例在 Wine + Box64 下的稳定性、性能与资源占用。
2. 两个 `wmn6r.exe` 实例共享同一只读数据目录时，可变文件的精确隔离清单与共享 Wine prefix 的并发稳定性。
3. 游戏主实例与真实终端在 50765 TCP/UDP 上的实际绑定/复用行为；确认不会因 `TerminalEmulator=0` 关闭后仍有意外监听。
4. 游戏主实例与真实终端共享已运行的 `AMAuthd.exe`/`muchacd.exe` 认证链路时的注册、令牌/会话与稳定性；若需额外同步或独立认证再记录证据并调整。
5. 源码构建 OpenParrot 在 `ANDROID_ALSA_SERVER` 与 `NetworkAdapterIP` 不同取值下的行为；预构建件缺少该修复，仅作调试回退。
6. 真实终端的音频输出、窗口焦点、输入归属与前后台切换体验。
7. 未来阶段：开源模拟终端仓库的可用性与兼容性；若接入，再验证 Android Node 组播权限、`MulticastLock`、Wine 命名空间互通、外部代理可达性与 TLS 校验风险收敛。
