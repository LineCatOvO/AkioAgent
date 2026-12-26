# 流水线设计

## 1. 目标与范围

MVP 流水线聚焦两类任务：

1. **前置检查**：资源文件锚点、子模块与关键伴随文件是否就绪。
2. **文档校验**：Markdown 相对链接、文档结构、`.gitmodules` 与配置示例的基础校验。

Android 构建、真机兼容层测试与完整端到端运行测试不在当前流水线强制范围内，后续按项目阶段补充。

## 2. 运行前置条件

文件级资源锚点：

```text
资源根相对路径：6rr/W6W_Tsingtao/W6W10JPN05/wmn6r.exe
仓库默认路径：  resources/6rr/W6W_Tsingtao/W6W10JPN05/wmn6r.exe
```

要求：

- 必须是普通文件且可读，不能只检查父目录存在。
- 压缩包内不存在 `wmnt6rr.exe`，流水线不使用该文件名。
- 子模块 `third_party/OpenParrot` 必须已初始化，源码入口存在。
- 资源不进入 Git，因此资源检查只在具备资源的本地/自托管 runner 或挂载目录中执行；普通文档 CI 可不挂载资源，但不得伪造通过资源锚点检查。
- 资源包中的旧 `MaxiTerminal-6W` 不属于运行前置条件；流水线不检查其 Node 入口、配置或私钥，也不据此判定资源就绪。

## 3. 流水线阶段

```text
validate-docs
  ├─ Markdown 相对链接存在性
  ├─ .gitmodules 与子模块版本
  ├─ TOML 示例与设计结论一致性检查
  └─ 资源/私钥/运行时包不入库检查
        │
preflight-resources（需要资源环境）
  ├─ 子模块初始化检查
  ├─ wmn6r.exe 锚点检查
  └─ 关键伴随文件检查（可选）
        │
后续阶段（未纳入 MVP 强制项）
  └─ Android 构建 / 单元测试 / 真机冒烟 / 运行时清单校验
```

## 4. 前置检查脚本

### 4.1 子模块

```bash
git submodule update --init --recursive
test -f third_party/OpenParrot/OpenParrot/src/dllmain.cpp
```

### 4.2 资源锚点

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT="${AKIO_RESOURCE_ROOT:-resources}"
ANCHOR="$ROOT/6rr/W6W_Tsingtao/W6W10JPN05/wmn6r.exe"

if [[ ! -f "$ANCHOR" || ! -r "$ANCHOR" ]]; then
  echo "ERROR: missing resource anchor: $ANCHOR" >&2
  echo "Hint: prepare resources/6rr/W6W_Tsingtao/ before running this check." >&2
  exit 2
fi

echo "Resource anchor OK: $ANCHOR"
```

### 4.3 可选关键伴随文件检查

```bash
for rel in \
  "6rr/W6W_Tsingtao/W6W10JPN05/teknoparrot.ini" \
  "6rr/W6W_Tsingtao/W6W10JPN05/hasp_windows_x64_30382.dll" \
  "6rr/W6W_Tsingtao/W6W10JPN05/AMCUS/AMAuthd.exe" \
  "6rr/W6W_Tsingtao/W6W10JPN05/AMCUS/iauthdll.dll" \
  "6rr/W6W_Tsingtao/W6W10JPN05/AMCUS/AMConfig.ini" \
  "6rr/W6W_Tsingtao/W6W10JPN05/AMCUS/WritableConfig.ini" \
  "6rr/W6W_Tsingtao/W6W10JPN05/AMCUS/MuchaBin/muchacd.exe" \
  "6rr/W6W_Tsingtao/TeknoParrot/GameProfiles/WMMT6RR.xml" \
  "6rr/W6W_Tsingtao/TeknoParrot/OpenParrotx64/OpenParrotLoader64.exe" \
  "6rr/W6W_Tsingtao/TeknoParrot/OpenParrotx64/OpenParrot64.dll"
do
  test -f "$ROOT/$rel" || { echo "missing: $rel" >&2; exit 3; }
done
```

> 资源包内的 `MaxiTerminal-6W/certs/server.key` 是历史研究样本私钥，不属于运行前置；不得读取、打印或导出其内容，也不得入库。

### 4.4 设备侧运行时预检（设计）

仓库前端检查不验证二进制运行时环境，以下项目由 App 导入运行时包或执行解压后检查，结果写入日志与仪表盘：

- 运行时 ZIP 包与包根 `runtime-manifest.toml`：格式/版本、ABI `arm64-v8a`、最低 Android 版本、许可证、组件关键文件 SHA-256 与 OpenParrot 源码提交/补丁/构建号。
- OpenParrot 来源校验：默认要求项目源码构建件；`openparrot_build = "prebuilt"` 只能由高级原始 TOML 设置，显示调试回退警告、强制 `terminal_emulator = false` 并写入日志标记。
- 关键依赖解析：`d3d11.dll`/`dxgi.dll`（DXVK 或 WineD3D）、`D3DCOMPILER_43.dll`、`MSVCR100.dll`/`MSVCP100.dll`、`MF.dll`/`MFPlat.DLL`/`MFReadWrite.dll`，以及游戏目录自带 DLL。
- 资源根与锚点：默认应用专属外部目录或可选 SAF；校验 `wmn6r.exe` 与关键伴随文件；若执行内置解压，检查目标空间、临时目录同卷、取消/失败清理以及校验后原子切换。
- 终端策略：MVP 仅允许 `terminal.provider = "real"`；所有实例 `terminal_emulator = false`；资源包内 `MaxiTerminal-6W` 不启动、不编辑配置，模拟终端入口保持禁用直至开源仓库准入。
- 隔离与网络：`auth`/`game`/`terminal` 实例目录独立可写，Wine prefix 共享初始化成功；`AMConfig.ini`/`WritableConfig.ini`/`.orig` 与 `teknoparrot.ini` 初始化正确；端口 50765/12345 等占用状态可观测。

## 5. 文档校验

MVP 文档校验建议检查：

- `README.md`、`docs/*.md` 中的相对 Markdown 链接目标存在。
- `.gitmodules` 包含 `third_party/OpenParrot`，URL 为 `https://github.com/teknogods/OpenParrot.git`。
- `docs/` 中锚点路径一致为 `wmn6r.exe`；仅允许在“压缩包内不存在 `wmnt6rr.exe`”这类说明语境中出现旧文件名。
- 文档内 TOML 代码块语法合法（可用 `toml` 解析器校验）。
- 仓库跟踪文件中不包含 `resources/` 内容。
- 关键设计结论一致性：
  - 图形主路径为 DXVK Direct3D 11 + DXGI，VKD3D 明确标记为非 W6W 必需且默认不启用。
  - 终端文档明确 **MVP 仅启用真实终端**；资源包内 `MaxiTerminal-6W` 是研究样本，模拟终端需等待已核实开源仓库；`TerminalEmulator` 固定关闭。
  - 启动顺序明确为 `AMAuthd.exe` 先于 `wmn6r.exe`；OpenParrot 区分“源码构建优先”与“仅高级调试的旧预构建件回退”。
  - 资源默认应用专属外部目录，SAF 可选；内置 7z 解压为可选能力并使用前台服务、临时目录校验与原子切换。
  - 运行时包为 ZIP + `runtime-manifest.toml`；Wine prefix 共享、实例工作目录隔离；日志按实例 10 MB × 5 轮转并脱敏导出。
  - 资源包旧日志/旧配置/旧进度不被描述为直接复用的运行时状态；`NetID`、`server.key` 等敏感内容不入库、不导出。

示例校验思路（后续实现为脚本）：

```bash
# 1. 基础子模块声明检查
grep -q 'path = third_party/OpenParrot' .gitmodules
grep -q 'url = https://github.com/teknogods/OpenParrot.git' .gitmodules

# 2. 确认资源未被跟踪
if git ls-files resources | grep -q .; then
  echo "ERROR: resources must not be tracked" >&2
  exit 1
fi
```

## 6. 退出码约定

| 退出码 | 含义 |
| --- | --- |
| `0` | 检查通过 |
| `1` | 文档/仓库结构校验失败 |
| `2` | 资源锚点 `wmn6r.exe` 缺失或不可读 |
| `3` | 关键伴随文件缺失 |
| `4` | 子模块未初始化或版本异常 |

## 7. 与 Git 的边界

- `.gitignore` 忽略 `/resources/`，压缩包与解压产物都不会进入提交。
- 流水线不得执行 `git add -f resources/`。
- 文档与脚本只使用仓库相对路径或资源根相对路径。
- 运行时 ZIP 包、证书/私钥、存档、日志与个人配置由本地设备管理，不进入仓库。

## 8. 后续扩展

- 增加 Gradle 构建、Lint 与单元测试任务。
- 在具备 Android 设备/模拟器与运行时包的环境中增加冒烟测试。
- 为 TOML 配置 Schema 与文档链接检查提供独立脚本，供本地与 CI 共用。
- 增加运行时包清单/哈希的 CI 校验，以及 Windows/MSVC 工作流产出并固定 OpenParrot 源码构建件。
- 为内置 7z 解压增加 ARM64 设备上的空间不足、取消、失败清理与原子切换集成测试。
