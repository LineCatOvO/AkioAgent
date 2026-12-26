# 资源目录与锚点说明

## 1. 总体约定

资源压缩包与解压产物不进入版本控制。开发机上的 `resources/` 已被 `.gitignore` 忽略：

```gitignore
# 本地资源目录（压缩包及其解压结果，不纳入版本管理）
/resources/
```

在 Android 设备上，资源根目录支持以下模式：

1. **默认：应用专属外部目录**
   `Android/data/<applicationId>/files/resources/`
2. **可选：SAF 目录**
   用户通过系统文件选择器选择一个已解压的目录作为资源根。

无论使用哪种根目录，其内部结构都应包含：

```text
<资源根>/
├── W6W_Tsingtao.7z                         # 可选，仅用于保留原始压缩包
└── 6rr/
    └── W6W_Tsingtao/
        ├── W6W10JPN05/
        │   └── wmn6r.exe                   # 文件级锚点
        ├── MaxiTerminal-6W/                # 历史研究样本；MVP 不启动、不编辑配置
        ├── TeknoParrot/
        └── ...
```

> 开发机仓库中的 `resources/` 相当于一个资源根目录，因此锚点完整路径为 `resources/6rr/W6W_Tsingtao/W6W10JPN05/wmn6r.exe`。

资源包内的 `MaxiTerminal-6W` 仅作为历史协议研究样本保留，不属于资源就绪前置条件，也不进入 MVP 运行时依赖。

## 2. 压缩包信息

| 项目 | 值 |
| --- | --- |
| 文件名 | `W6W_Tsingtao.7z` |
| 仓库本地路径 | `resources/W6W_Tsingtao.7z` |
| 压缩后大小 | 8,431,349,162 bytes（约 7.85 GiB） |
| 解压后大小 | 13,568,825,162 bytes（约 12.64 GiB） |
| 文件数 | 26,293 |
| 文件夹数 | 2,912 |
| 顶层目录 | `W6W_Tsingtao/` |
| 应用内解压 | 可选；APK 内置 `arm64-v8a` 原生 7z 兼容模块，前台服务 + 通知，临时目录校验后原子切换，不支持断点续解 |

Android 设备上需要同时考虑原始压缩包、解压产物、解压临时目录与运行时包占用，建议至少预留 25 GiB 以上可用空间；App 在启动解压前会按实际任务重新计算所需空间并给出不足提示。

## 3. 文件级锚点

唯一正式锚点（相对资源根）：

```text
6rr/W6W_Tsingtao/W6W10JPN05/wmn6r.exe
```

注意事项：

- 这是 6R 主程序，也是资源就绪与流水线运行前置检查的锚点。
- 压缩包内不存在 `wmnt6rr.exe`，不要再使用该文件名作为锚点。
- `TeknoParrot/GameProfiles/WMMT6RR.xml` 中的配置同样为：
  - `<ExecutableName>wmn6r.exe</ExecutableName>`
  - `<GamePath>..\W6W10JPN05\wmn6r.exe</GamePath>`

运行时建议检查的关键伴随文件：

```text
6rr/W6W_Tsingtao/W6W10JPN05/teknoparrot.ini
6rr/W6W_Tsingtao/W6W10JPN05/hasp_windows_x64_30382.dll
6rr/W6W_Tsingtao/W6W10JPN05/AMCUS/AMAuthd.exe
6rr/W6W_Tsingtao/W6W10JPN05/AMCUS/iauthdll.dll
6rr/W6W_Tsingtao/W6W10JPN05/AMCUS/AMConfig.ini
6rr/W6W_Tsingtao/W6W10JPN05/AMCUS/WritableConfig.ini
6rr/W6W_Tsingtao/W6W10JPN05/AMCUS/MuchaBin/muchacd.exe
6rr/W6W_Tsingtao/TeknoParrot/GameProfiles/WMMT6RR.xml
6rr/W6W_Tsingtao/TeknoParrot/OpenParrotx64/OpenParrotLoader64.exe
6rr/W6W_Tsingtao/TeknoParrot/OpenParrotx64/OpenParrot64.dll
```

> 资源包中的 `MaxiTerminal-6W/index.js`、`config.json`、`certs/server.crt` 与 `certs/server.key` 仅作为历史研究样本存在，不属于 MVP 运行前置。`certs/server.key` 是敏感私钥，仅保留在本地资源目录，禁止提交、导出或显示其内容；App 不启动该目录、不编辑其配置，导出日志时也不得包含私钥。

### 3.1 关键运行时依赖与资源边界

`wmn6r.exe` 为 x64 PE，实际导入 Direct3D 11 运行库（`d3d11.dll`/`dxgi.dll`/`D3DCOMPILER_43.dll`）且未导入 Direct3D 12 运行库；VKD3D 不是 W6W 必需组件。资源目录之外或需由 Wine/运行时包确保解析的关键依赖如下：

| 依赖 | 说明/现状 | 运行时要求 |
| --- | --- | --- |
| `d3d11.dll`、`dxgi.dll` | `wmn6r.exe` 导入（`D3D11CreateDeviceAndSwapChain`、`CreateDXGIFactory`） | 主路径由 DXVK 提供；不兼容时回退 WineD3D |
| `D3DCOMPILER_43.dll` | `wmn6r.exe` 导入（`D3DCompile`、`D3DReflect`）；资源解压目录中未提供 | 由 Wine 内置或运行时包提供并验证可解析 |
| `MSVCR100.dll`、`MSVCP100.dll` | `wmn6r.exe` 与 `AMAuthd.exe` 均导入；资源解压目录中未提供 | 由运行时包提供 MSVC 2010 x64 运行库或经 Wine 覆盖验证 |
| `MF.dll`、`MFPlat.DLL`、`MFReadWrite.dll` | `wmn6r.exe` 导入 Media Foundation（`MFStartup`、`MFEnumDeviceSources`、`MFCreateSourceReaderFromURL` 等）；资源中未提供 | 由 Wine 实现或运行时原生组件提供；属于重点兼容性风险，需记录来源与日志 |
| `lua5.1.dll`、`hasp_windows_x64_30382.dll`、`bngrw.dll`、`nuSound2_win64.dll`、`Wg6Enma_Release_IDL0.dll`、`Nbam_QR_Code.dll` 等 | 游戏自带本地 DLL，位于 `W6W10JPN05/` | 保持游戏目录内可用；在运行时清单中记录哈希与检查结果 |
| `iauthdll.dll`、`MuchaBin/muchacd.exe`、证书 | 位于 `AMCUS/`，用于认证注册、`muchacd` 守护进程与 TLS | 认证实例工作目录需包含并校验；旧日志不复用 |
| OpenParrot 运行件 | 资源包含 2024-05-30 旧预构建件；源码子模块较新 | 默认使用项目源码构建的 DLL/加载器并固定哈希；旧件仅允许高级调试回退，且强制 `TerminalEmulator=0` |
| Android Node.js（ARM64） | 非 MVP 依赖；资源包 `MaxiTerminal-6W` 不运行 | 仅在未来模拟终端开源仓库通过准入后，作为独立模块由运行时包提供固定版本并做启动冒烟 |

运行时包采用 ZIP 封装并在包根附带 `runtime-manifest.toml` 清单，记录 ABI、最低系统版本、组件版本、许可证、关键文件哈希与 OpenParrot 源码构建信息；兼容层与 APK 分离。

资源包中 `(安装后可删除)运行补丁/node-v16.16.0-x64.msi`、`REG.bat` 等是原 Windows 安装/调试辅助，不属于 Android 运行时方案；不得直接照搬 x64 MSI 或 Windows 注册表脚本。

## 4. 开发机准备压缩包

```bash
mkdir -p resources/6rr
cd resources
LANG=C.UTF-8 LC_ALL=C.UTF-8 7za x W6W_Tsingtao.7z -o6rr -y
cd ..
```

说明：

- 使用 `C.UTF-8` locale 可正确保留中文文件名。
- 解压后得到 `resources/6rr/W6W_Tsingtao/`。
- 完整解压结束时 `7za` 应输出 `Everything is Ok`。
- 开发机解压用于资源研究与 ADB 推送准备；Android 设备也可使用 App 内置的可选 7z 解压能力。

## 5. Android 端资源导入

### 5.1 应用专属外部目录（默认）

推荐在开发机先解压，再通过 ADB 推送到设备：

```bash
# 示例：先获取应用包名对应的目录（需应用已安装）
adb push resources/6rr /sdcard/Android/data/<applicationId>/files/resources/
```

注意：

- Android 11+ 对第三方文件管理器访问 `Android/data` 有限制，ADB 推送更可靠。
- 也可以在应用首次启动或设置页使用内置 7z 解压到专属目录。
- 目录不存在时需先创建对应父目录并确认存储权限/剩余空间。
- 应用默认使用该专属目录作为资源根；无需 root。

### 5.2 SAF 目录（可选）

- 用户在设置页通过系统目录选择器选择已有的资源根目录。
- App 持久化 URI 授权，使用 `DocumentFile`/`ContentResolver` 按相对路径解析锚点与关键文件。
- SAF 模式下 App 只读取所需文件；日志、运行时、内置解压临时目录与配置仍写入 App 私有/专属目录，不向 SAF 目录写入临时解压文件。
- 若用户选择的目录不包含 `6rr/.../wmn6r.exe`，预检查返回缺失路径并提示重新选择。

### 5.3 应用内可选 7z 解压

- 入口：首次使用引导或“设置 → 资源”；将 `W6W_Tsingtao.7z` 放入 App 可访问位置后选择解压到默认专属资源目录（`files/resources/`）。
- 解压引擎：APK 内置 `arm64-v8a` 原生 7z 兼容解压模块，不依赖运行时包、不依赖 Node；通过统一接口封装并固定库版本与许可证。
- 交互：以前台服务 + 通知显示进度，支持取消与失败重试，不支持断点续解；离开页面或切换应用不中断已经开始的解压。
- 一致性：解压前检查剩余空间；解压写入与目标目录同卷的临时目录；完成后校验 `wmn6r.exe` 锚点与关键伴随文件，再原子重命名切换到 `resources/` 下的目标结构。取消或失败时清理临时目录，保留已有有效资源。
- 若目标目录已存在有效资源，先提示替换或改用 ADB/SAF；不得在不提示的情况下覆盖。

## 6. 关键文件参考

| 路径（相对资源根） | 用途 |
| --- | --- |
| `6rr/W6W_Tsingtao/W6W10JPN05/wmn6r.exe` | 6R 主程序，文件级锚点；`TerminalMode=1` 时也作为真实终端实例 |
| `6rr/W6W_Tsingtao/W6W10JPN05/teknoparrot.ini` | 含 `TerminalMode`、`TerminalEmulator`、`NetworkAdapterIP` 等启动配置 |
| `6rr/W6W_Tsingtao/W6W10JPN05/hasp_windows_x64_30382.dll` | 6R 主程序实际导入的 HASP DLL |
| `6rr/W6W_Tsingtao/W6W10JPN05/AMCUS/AMAuthd.exe` | 认证服务，双可执行文件中需先于游戏启动 |
| `6rr/W6W_Tsingtao/W6W10JPN05/AMCUS/iauthdll.dll` | AMAuthd 注册的认证 DLL（`DllRegisterServer`） |
| `6rr/W6W_Tsingtao/W6W10JPN05/AMCUS/AMConfig.ini` | 历史修改的 6RR 认证配置；OpenParrot 可能按 `.orig` 状态备份/重写，实例需受控生成 |
| `6rr/W6W_Tsingtao/W6W10JPN05/AMCUS/WritableConfig.ini` | 认证可写配置，随实例状态隔离 |
| `6rr/W6W_Tsingtao/W6W10JPN05/AMCUS/MuchaBin/muchacd.exe` | 认证守护进程（配置声明 TCP `0.0.0.0:12345`，客户端 `127.0.0.1:12345`） |
| `6rr/W6W_Tsingtao/MaxiTerminal-6W/` | 历史模拟终端研究样本（Node、UDP/HTTPS 50765、组播 `225.0.0.1`、证书与外部代理证据）；MVP 不启动、不编辑配置、不作为运行前置 |
| `6rr/W6W_Tsingtao/MaxiTerminal-6W/certs/server.key` | 研究样本私钥；仅本地保留，禁止入库、导出或显示 |
| `6rr/W6W_Tsingtao/TeknoParrot/GameProfiles/WMMT6RR.xml` | TeknoParrot 双可执行文件与终端模式配置模板 |
| `6rr/W6W_Tsingtao/TeknoParrot/OpenParrotx64/OpenParrot64.dll` | 2024-05-30 旧预构建运行时，仅高级调试回退；优先源码构建替换 |
| `6rr/W6W_Tsingtao/TeknoParrot/OpenParrotx64/OpenParrotLoader64.exe` | 旧预构建加载器；优先源码构建替换 |
| `6rr/W6W_Tsingtao/TeknoParrot/OpenParrotx64/iDmacDrv64.dll` | 环境模拟配套 DLL |

OpenParrot 源码通过子模块 `third_party/OpenParrot/` 跟踪，不放入 `resources/`：

```bash
git submodule update --init --recursive
```

### 6.1 不建议直接复用的资源内运行产物

资源包中带有部分旧运行生成物，Android 运行时不应把它们当作当前状态：

- `AMCUS/muchacd.log`、`AMCUS/muchaapp.log`、`AMCUS/MuchaBin/muchacd.log` 等旧日志。
- 旧 `AMConfig.ini`/`WritableConfig.ini` 状态及其历史路径（如 `E:\`、`0.0.0.0:10082`）；应按隔离实例重新生成/校验，并显式处理 `AMConfig.ini.orig`。
- `W6W10JPN05/FBK_*.bin`、`F*.lua.gz`、`F*_W6W.bin*`、`G*_W6W*` 等历史运行/进度文件，以及 `W6W10JPN05/TP/setting.lua.gz`、旧 `TP/` 配置/存档与资源目录中的临时配置；真实终端与游戏主实例需各自隔离，不能把资源目录当作共享可写存档。
- 旧 `teknoparrot.ini` 中的 `[Authentication] NetID` 属于机器/个人标识，不应复制到示例、日志、导出或跨实例配置；实例准备器应使用占位值或用户输入，并保留 UTF-8 中文配置值（如 `RES=原生分辨率`）的编码。
- `MaxiTerminal-6W` 的 `index.js`、`config.json`、证书与私钥、外部代理与组播逻辑仅作为研究证据保留；MVP 不运行、不编辑配置、不纳入运行时包，也不导出私钥。
- `(安装后可删除)运行补丁`、`(安装后可删除)W6W安装.pdf`、x64 Node MSI、`.lnk` 等 Windows 安装/说明辅助。

这些文件可以作为研究依据或只读参考，但不得成为 APK 默认配置或跨实例共享状态。

## 7. 忽略与安全规则

- 不提交 `resources/` 下的任何文件。
- 不提交运行时 ZIP 包、证书私钥 `certs/server.key`、个人存档、日志与真实配置。
- `.gitignore` 修改后确认资源仍被忽略：

```bash
git status --short --ignored
git check-ignore -v resources/6rr/W6W_Tsingtao/W6W10JPN05/wmn6r.exe
```

预期命中 `/resources/` 规则。

## 8. 故障排查

| 现象 | 处理方式 |
| --- | --- |
| 中文文件名乱码 | 在 PC 上用 `LANG=C.UTF-8 LC_ALL=C.UTF-8` 重新解压 |
| Android 端提示锚点缺失 | 确认资源根下存在 `6rr/W6W_Tsingtao/W6W10JPN05/wmn6r.exe` |
| SAF 目录无法读取 | 重新授权目录；检查目录选择是否选到了上一级或子目录 |
| `Android/data` 文件管理器不可见 | 使用 ADB 推送，或改用 SAF 目录 |
| 应用内解压提示空间不足或失败 | 确认可用空间覆盖压缩包、临时目录与解压产物；失败/取消后可重试，App 会清理临时目录且不覆盖已有有效资源 |
| 资源未出现在 `git status` | 预期行为，`resources/` 已被忽略 |
| `7za` 不存在 | 在准备资源的电脑上安装 p7zip/7zip 后重试，或使用 App 内置的 ARM64 7z 解压 |
| 提示缺少 `D3DCOMPILER_43.dll`/`MSVCR100.dll`/`MFPlat.DLL` 等 | 运行时包不完整或 Wine 覆盖未生效；检查 `runtime-manifest.toml`、运行时 ZIP 来源与日志 |
| `AMAuthd.exe` 弹出 `iauthdll.dll` 注册失败或认证无响应 | 检查实例工作目录的 `AMConfig.ini`/`WritableConfig.ini`/`.orig`、`iauthdll.dll` 与 `MuchaBin/muchacd.exe`，查看认证实例日志与 TCP 12345 |
| 终端机页显示“模拟终端未启用” | 预期行为：MVP 只启用真实终端，模拟终端等待已核实开源仓库 |
| 真实终端与游戏主实例互相影响 | 检查两者配置/工作目录/日志是否隔离、是否共享认证链路与 prefix，以及 50765/12345 端口占用 |
