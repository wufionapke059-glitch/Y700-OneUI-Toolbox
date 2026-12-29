# Y700 OneUI Toolbox

面向联想拯救者 Y700 第四代（TB322FC）One UI 9 移植环境的 Windows x64 桌面工具箱，由渐云科技（JIAN YUN TECHNOLOGY）独立开发。本仓库用于公开项目说明、版本状态、使用文档和贡献规范。

**简体中文** | [English](#english)

> [!IMPORTANT]
> 本仓库当前是文档仓库，不包含可执行文件、完整源码、安装包或第三方资源。v1.1.0 与 v1.2.0 均未在此公开发布；请勿从非授权渠道获取或转发 Full 版、私人源码归档或含设备图片的截图。

## 简体中文

### 项目简介

Y700 OneUI Toolbox 是一个单机运行的 Windows x64 工具，采用 .NET 10、WPF 和自包含单文件发布形式，通过 ADB 与已授权的 USB 调试连接读取设备信息，并在满足版本、应用摘要、资源及 Root 条件时提供有限的修复能力。

项目与联想、三星及 ROM 原作者均无官方隶属关系，也未获得其官方背书。所有功能免费，工具不会通过打赏解锁功能或改变兼容范围。

### 支持设备

- **设备：** Lenovo Legion Y700 第四代，型号 **TB322FC**。
- **系统环境：** Android 17、One UI 9.0 的 One UI 9 移植版。实际可用能力由构建标识、设备身份、系统应用与资源校验、Root 授权和备份状态共同决定。
- 仅显示 `SM-X840` 或相近的系统属性不足以判断兼容性；不匹配的硬件、构建或未知 ROM 只提供只读诊断。
- 基础监控可在无 Root 时使用；修复功能需要已授权的 Root 及匹配的受支持环境。

#### ROM 兼容性边界

| One UI 9 移植版 | 外观修复（VisualFix） | 键盘修复（KeyboardFix） |
| --- | --- | --- |
| Release v1.6 | 保留已验收的配色切换 | 保留既有操作；同内容重装经真机验收 |
| Release v1.10 | 仅允许权限为 0600、哈希匹配的碳晶黑与冰魄白图片互切 | 仅检查三项词库，不写入 |
| Release v1.13 | v1.2.0 测试构建仅做只读识别；外观写入禁用 | 仅只读；状态未确认，写入禁用 |
| Release v1.2、v1.4、v1.5、v1.9 及未知版本 | 只读 | 只读 |

> v1.10 不支持从缺失或未知图片开始安装，也不开放恢复未修复状态。“切回已知配色”和“恢复首次修复前状态”是两种不同的操作。v1.2.0 没有把 v1.10 的写入策略扩展到 v1.13，也没有新增其他版本的写入授权。

### 主要功能

| 模块 | 功能说明 |
| --- | --- |
| 首页与设备信息 | 展示连接状态、设备与移植版本、模块状态，以及电池、内存、存储、处理器、温度等读数。基础监控无需 Root；受限节点可能缺失。 |
| 外观修复（VisualFix） | 为“关于平板电脑”补充或切换设备图片。仅在匹配的 ROM、应用摘要、资源与权限条件满足时开放，并受版本兼容策略限制。 |
| 键盘修复（KeyboardFix） | 面向三星键盘简体中文词库进行状态检查和适用时的安装、重装或恢复。Release v1.10 仅检查，Release v1.13 只读。 |
| 备份与恢复 | 查看 KeyboardFix 设备记录、VisualFix 首次备份与操作索引，复核中断事务并保留回退依据。 |
| 工具与诊断 | 只读的蓝牙媒体／音频编码诊断、策略文件摘要、ADB 与模块状态、操作日志及诊断报告导出。AudioFix 当前仅提供诊断，不执行写入。 |
| 设置与外观 | 跟随系统／浅色／深色主题，查看日志与备份目录，检查资源完整性；Lite 在此导入自行取得且有权使用的平台工具和修复资源。 |

读数限制：电池健康度为基于电量计数据的估算值；电流与电池侧功率显示绝对值，方向限制以界面说明为准；电池侧功率不能代表充电器输出。蓝牙诊断与配置摘要匹配不能证明耳机实际播放正常。

### 界面语言与国际化

- **v1.1.0 稳定版：** 简体中文界面。
- **v1.2.0 国际化测试版：** 支持 **简体中文（zh-CN）**、**English（en-US）**、**한국어（ko-KR）**。
- 首次启动或保存值缺失、无效时，按 Windows 当前用户界面语言自动选择：`zh-CN`、`zh-SG`、`zh-Hans*` 使用简体中文，`ko-*` 使用韩语，其余使用英语。
- 可在左侧导航栏底部切换语言，当前页面即时重绘，并按 Full／Lite 渠道分别保存。切换界面语言不会触发设备写入，也不会清除监控缓存；操作繁忙时选择器暂不可用。
- 三份语言资源覆盖八个主页面、监控图表、修复与恢复提示、警告、支持窗口和诊断标签。缺失条目回退到英文，再回退到源文本；设备原始输出、技术日志、命令、文件名、链接和标识不翻译，系统文件选择框由 Windows 提供。
- 测试记录显示三份语言资源各 375 个键且键集一致；英文和韩文仍待母语审校，详见 [CHANGELOG.md](CHANGELOG.md)。

### 当前开发状态

| 版本 | 定位 | 当前状态与分发边界 |
| --- | --- | --- |
| **v1.1.0** | 稳定版（本地封版） | 已形成 Full、Lite、说明与许可文件；Full 和私人源码归档仅供个人保留。Lite 为公开发布候选，仍需完成第三方组件、图片及其他素材的公开使用与再分发许可复核，尚未公开发布。 |
| **v1.2.0** | 国际化测试版（内部测试） | 从 v1.1.0 私人源码归档分支开发，新增三语界面与测试期只读适配；已通过资源完整性、WPF 布局、Full／Lite 启动及隔离事务测试。仅供人工审阅和内部测试，尚未发布，英韩文本待母语审校。 |

**仓库状态：** 目前仅建立文档和目录占位；未上传 EXE、完整源码或语言资源包；未开启 GitHub Actions 或其他自动化工作流；未添加 LICENSE，也未选择开源许可证。

### 使用说明（概要）

1. 确认使用场景与版本：Full 仅限个人使用并内置匹配资源；Lite 需自行提供有权使用的资源。v1.2.0 使用独立的资源缓存，升级后可能需要重新导入。
2. 仅使用维护者提供的完整且来源可信的构建；运行前核对随附的 SHA-256 校验值。Windows x64 自包含单文件发布无需另装 .NET。详细步骤见 [安装说明](docs/Installation.md)。
3. 使用数据线连接平板，开启 USB 调试，并在平板上授权受信任的电脑。多设备时选择目标设备并刷新，核对型号、Android、One UI 与移植版本。
4. 修复前备份重要数据并保持供电和连接。确认当前状态、目标模块及确认框内容；进入事务后不要拔线、退出或重复提交；等待完成复核。异常中断时保留备份和记录，不要自行删除。
5. 建议先阅读 [使用手册](docs/UserGuide.md) 和 [故障排查](docs/Troubleshooting.md)。若设备为只读状态或写入按钮不可用，不要尝试绕过校验。

### 文档导航

- [CHANGELOG.md](CHANGELOG.md) — v1.1.0 稳定版与 v1.2.0 国际化测试版变更记录
- [CONTRIBUTING.md](CONTRIBUTING.md) — Issue、Bug 反馈与 Pull Request 规范
- [docs/Installation.md](docs/Installation.md) — 准备、安装、首次运行与更新注意事项
- [docs/UserGuide.md](docs/UserGuide.md) — 页面功能、修复边界、备份恢复与语言设置
- [docs/Troubleshooting.md](docs/Troubleshooting.md) — 常见提示、只读原因、诊断与安全处理

### 仓库结构

```text
.
├── .github/
│   └── .gitkeep          # 仅占位；未配置任何工作流
├── Languages/
│   └── .gitkeep          # 仅占位；公开仓库暂不含语言资源
├── Resources/
│   └── .gitkeep          # 仅占位；公开仓库暂不含修复资源或品牌素材
├── docs/
│   ├── Installation.md
│   ├── UserGuide.md
│   └── Troubleshooting.md
├── src/
│   └── .gitkeep          # 仅占位；公开仓库暂不含源码
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
└── README.md
```

Git 不跟踪空目录，因此 `src/`、`Languages/`、`Resources/` 和 `.github/` 使用 `.gitkeep` 保留结构；占位不等于其中已有可用模块。实际私人工程与这些公开占位分开管理：v1.1.0 源码位于其 `app/` 目录，采用 C# 单项目、WPF 局部类页面与内嵌资源；v1.2.0 的对应工程新增 `app/Language.cs` 与 `app/Locales/{zh-CN,en-US,ko-KR}.json`，并保留 `docs/`、构建脚本及内部验收资料。源码、语言 JSON、资源文件与内部资料均未上传到本仓库。

### 安全与分发边界

- Full 版与私人源码归档包含预编译 Android 平台工具、第三方图片、词库及配置等仅适宜个人保留的内容，未取得可确认的公开再分发授权；不得将其提交到本仓库或公开分发。
- v1.2.0 测试版中的截图含设备或品牌图片，内部资料亦可能包含设备输出与本地路径；外发前须完成权利与隐私复核。
- 本项目不要求也不应在仓库中保存 API Key、Token、密码、私钥、个人配置、设备序列号或可用的备份内容。
- 当前公开仓库不授予任何源码或素材的开源许可。未另行取得书面授权时，请勿复制、修改或再分发相应材料。

### 贡献与许可

欢迎提交文档纠正、去标识化的问题报告和兼容性建议，请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。不要上传二进制、完整源码、私人日志、截图或未获授权的第三方资源。

**许可状态：** 尚未选择开源许可证，仓库未添加 `LICENSE`。如未来选择许可证，将另行公开说明；在此之前保留所有权利，不因本仓库公开文档而默示授权任何源代码、安装包、图片、词库或其他第三方素材。

---

## English

### Overview

Y700 OneUI Toolbox is an independently developed Windows x64 desktop utility for Lenovo Legion Y700 Gen 4 (**TB322FC**) tablets running a One UI 9 port. It uses .NET 10, WPF, ADB, and self-contained single-file publishing. This GitHub repository is a **documentation repository only**: it currently contains no executables, full source code, private builds, or third-party assets.

The project is not affiliated with, sponsored by, or endorsed by Lenovo, Samsung, or the original ROM developer. All features are free; donations do not unlock features or alter compatibility.

### Supported Device and ROM Scope

- **Device:** Lenovo Legion Y700 Gen 4, model **TB322FC**, on an Android 17 / One UI 9.0 port.
- Compatibility is evaluated per module using device identity, build identifier, system-app hashes, resource hashes, root authorization, and backup state. A reported model such as `SM-X840` alone is not sufficient.
- Basic monitoring works without root. Repairs require authorized root, a supported and verified environment, and valid resources.

| One UI 9 port | VisualFix | KeyboardFix |
| --- | --- | --- |
| Release v1.6 | Retained device-validated color switching | Retained operation set; same-content reinstall validated on device |
| Release v1.10 | Only switching between hash-verified Carbon Black and Ice White images with mode 0600 | Read-only inspection of three lexicon items |
| Release v1.13 | Read-only resource inspection in the v1.2.0 test build; appearance writes disabled | Read-only; state unconfirmed and writes disabled |
| Releases v1.2, v1.4, v1.5, v1.9, and unknown builds | Read-only | Read-only |

Release v1.10 does not support installing from a missing or unknown image, nor restoring an unfixed original state. Restoring a known color is not equivalent to restoring the first pre-repair state.

### Main Capabilities

- **Dashboard and device information:** connection, device and port version, module readiness, battery, memory, storage, CPU, and temperature readings where available.
- **VisualFix:** inspect and, only when policy checks pass, supplement or switch the device image shown under “About tablet.”
- **KeyboardFix:** inspect the Samsung Keyboard Simplified Chinese lexicon and, on supported builds, install, reinstall, or restore it.
- **Backups and recovery:** view device records, first-backup and transaction indexes, and reconcile interrupted transactions without blindly repeating writes.
- **Tools and diagnostics:** read-only Bluetooth media and audio-codec diagnostics, policy-file hashes, logs, and diagnostic report export. AudioFix is diagnostic only and performs no writes.
- **Settings:** theme selection, local data locations, resource integrity checks, and, for Lite, importing user-supplied platform-tools and authorized repair resources.

Battery health is an estimate. Current and battery-side power are shown as absolute values; battery-side power does not represent charger output. A matching Bluetooth diagnostic hash does not prove normal audio playback.

### Internationalization

- **v1.1.0 stable:** Simplified Chinese interface.
- **v1.2.0 international test:** Simplified Chinese, English, and Korean, selectable below the sidebar and saved separately for Full and Lite.
- On first use, or when the saved value is missing or invalid, the UI selects Simplified Chinese for `zh-CN` / `zh-SG` / `zh-Hans*`, Korean for `ko-*`, and English otherwise.
- Localization covers all eight main pages, charts, repair and recovery prompts, warnings, the support window, and diagnostic labels. Missing entries fall back to English and then to source text. Raw device output, technical logs, commands, filenames, links, and identifiers remain untranslated; native file dialogs belong to Windows.
- The three locale files contain 375 keys each with matching key sets according to the test record. English and Korean still require native-speaker review.

### Project Status

- **v1.1.0 — stable, locally finalized:** Full, Lite, documentation, and licenses were prepared internally. Full and private source archives are for private retention only. Lite is still a public-release candidate pending review of third-party and asset redistribution rights. Nothing has been publicly released from this repository.
- **v1.2.0 — internationalization test, internal review only:** developed from the private v1.1.0 source archive, adds three-language UI and test-only read-only handling for Release v1.13. Locale completeness, WPF layout, Full/Lite startup, and isolated transaction tests passed. Native translation review and release approval are still pending.
- **Repository:** documentation and placeholder directories only. No binaries, full source, locale data packages, screenshots, license choice, GitHub Actions, or automated workflows are published here.

### Quick Start

1. Use only a complete, trusted build supplied by the maintainer and verify its SHA-256 checksum against the accompanying manifest. The self-contained Windows x64 single-file build does not require a separate .NET installation. See [Installation](docs/Installation.md) for details.
2. Full is for personal use and bundles matching resources. Lite requires user-supplied, lawfully obtained resources and matching Android platform-tools 37.0.1; v1.2.0 uses an independent resource cache, so re-import may be required.
3. Connect the tablet with a data cable, enable USB debugging, and authorize the computer on the device. Select and refresh the intended device when multiple devices are present.
4. Back up important data and keep the device powered and connected during repairs. Read the status, target module, and confirmation text. Do not unplug, exit, or resubmit while a transaction is in progress. After an interruption, preserve backups and logs and follow the recovery guidance.
5. Read the [User Guide](docs/UserGuide.md) and [Troubleshooting](docs/Troubleshooting.md) before using repair functions. Do not attempt to bypass read-only checks or hash verification.

### Repository Layout and Distribution Boundary

The public tree contains documentation plus `.gitkeep` placeholders for `src/`, `Languages/`, `Resources/`, and `.github/` because Git does not track empty directories. These are reservations, not claims that source modules, locale packages, resources, or workflows exist here. The actual private v1.1.0 and v1.2.0 projects remain separate and are not uploaded.

Full builds, private source archives, screenshots with device imagery, bundled third-party tools and resources, and internal evidence are not authorized for redistribution through this repository. No open-source license has been selected and no `LICENSE` file is present. Nothing in this public documentation grants a license to copy, modify, or redistribute source code, binaries, or third-party assets.

### Contributing

Documentation corrections, sanitized bug reports, and compatibility feedback are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Never attach binaries, private logs, sensitive identifiers, or unlicensed third-party materials to an issue or pull request.
