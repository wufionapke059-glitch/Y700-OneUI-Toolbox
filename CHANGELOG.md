# 更新日志 · Changelog

本文件记录当前仓库对应的两个版本：**v1.1.0 稳定版**与 **v1.2.0 国际化测试版**。二者均未在本仓库公开发布二进制或源码；以下内容依据对应版本的本地封版记录、测试报告与使用说明整理。

## v1.2.0 — 国际化测试版（2026-12-29，内部测试，未发布）

**定位：** 从 v1.1.0 的私人源码归档分支开发的独立测试工程，用于三语界面与只读兼容性审阅。版本缓存、构建产物与 v1.1.0 分离。

### 新增与变更

- 新增 **简体中文、英文、韩文** 三语界面：首次启动默认语言按 Windows 当前用户界面语言选择，左侧导航栏底部可切换，选择结果按 Full／Lite 渠道本地保存。
- 语言选择覆盖八个主页面、监控图表、修复与恢复提示、确认与警告、支持窗口及诊断标签；操作繁忙时语言选择器暂不可用。
- 为长文本、韩文字体和不同 DPI 调整界面：对话框支持滚动，按钮组允许换行，扩大趋势选择器与侧栏可用宽度；韩文字体优先使用 Malgun Gothic。
- 增加缺失翻译条目的英文回退及缺项记录；设备原始输出、技术日志、命令、文件名、链接和标识保持原文，系统文件选择窗口仍由 Windows 提供。
- 新增对 **Release v1.13** 的专项只读识别：以完整身份与构建号匹配，仅检查资源状态，外观与键盘的写入门禁均关闭。状态未确认，未开放写入，也未把 v1.10 的黑白互切规则迁移到 v1.13。
- 继续沿用原 ROM 兼容策略：Release v1.6 保留既有已验证操作；Release v1.10 外观仅限已知黑白图片互切、键盘仅检查；其他版本及未知版本只读。原有备份、脚本与品牌资源保留。
- 仅调整隔离测试中 CRLF 注入的适配；生产事务、设备保护与回滚代码未因此改变。
- 使用独立资源缓存；Lite 用户升级到本测试版时可能需要重新导入有权使用的资源及 platform-tools。

### 验证与限制

- 三份语言资源各 375 个键，键集一致，未发现空值、重复键或格式参数差异；静态覆盖检查通过。完整性检查不能替代母语审校。
- Full 与 Lite 在 Windows x64 上完成自包含单文件构建和启动验证；语言切换、重启保持及默认语言路由通过测试。
- 使用实际 WPF 页面的隔离布局检查覆盖 8 页 × 3 语言 × 2 主题 × 5 种 DPI，共 240 组，无检测到的横向滚动或文本裁切；该测试不是全部模态对话框的逐项视觉验收。
- 监控模拟、版本边界、错误设备、取消、文件校验、跨模块和跨进程互斥等隔离测试通过。真机只读检查显示 TB322FC、Release v1.13、外观与键盘均不可写。
- **未完成：** 英韩母语审校；缺失词库全新安装、真实 USB 断连、真实故障回滚及 v1.13 写入的真机验收；跨显示器实时 DPI 切换和部分系统环境验证。v1.13 的修复能力并未因只读识别而获得支持。

**English highlights:** Adds Simplified Chinese, English, and Korean selection with per-channel persistence and fallback; localizes eight pages and system-authored UI text; improves long-text and Korean layout; maintains the existing ROM write policy and adds a test-only read-only resource inspection path for Release v1.13. Full/Lite builds and isolated tests passed. This is an internal test build pending native translation review and release approval; it is not published here.

## v1.1.0 — 稳定版（2026-12-27，本地封版）

**定位：** 基于 release-candidate-1 的正式封版，产品版本 1.1.0，Windows x64、.NET 10 WPF、自包含单文件发布。仅形成本地交付物，未签名、未上传、未公开发布。

### 交付与功能

- 形成 **Full** 与 **Lite** 两个交付渠道：Full 内置匹配的 ADB、设备图片与修复资源，仅供个人使用；Lite 不内嵌这些修复资源，由用户在“设置”中导入自行取得、拥有合法使用权的匹配文件并接受完整性校验。两个渠道的设备与写入限制相同。
- 提供首页监控与设备详情：连接、设备身份、Android／One UI／移植版本、Root 与模块状态，以及电池、内存、存储、处理器和温度等信息；基础监控无需 Root，受限节点可能不可用。
- 提供外观修复（VisualFix）：在匹配的 ROM、系统应用摘要、资源与权限条件满足时，支持配色切换或图片恢复；Release v1.6 保留已验收操作，Release v1.10 仅允许权限为 0600 且哈希匹配的碳晶黑／冰魄白互切，释放回退快照不等同于恢复首次未修复状态。
- 提供键盘修复（KeyboardFix）：面向三星键盘简体中文词库的状态检查及适用时的安装、同内容重装或恢复；Release v1.6 保留既有操作并经真机验证同内容重装，Release v1.10 仅检查三项词库，Release v1.13 及其他未支持版本只读。
- 提供备份与恢复索引：核对设备、模块、首次备份、事务快照与操作记录；中断事务会锁定写入，须只读复核，不能盲目重试。当前快照不能替代可信的首次备份。
- 提供工具与诊断：AudioFix 仅提供蓝牙媒体与编码的只读诊断、策略文件摘要、ADB 和模块状态、操作日志与诊断报告导出；无法确认当前编码时显示未知，文件摘要一致不代表实际播放正常。
- 提供浅色、深色、跟随系统主题，Lite 资源／platform-tools 导入与校验，以及关于页的版本、非官方声明和免费说明。界面语言为简体中文。

### 稳定性、安全与验证

- 更新版本号与独立资源缓存路径，修正图片加载失败和导入零项时的提示；保留原设置与日志文件名以延续本地记录。
- Full 实际启动并只读识别 TB322FC、Release v1.10、碳晶黑；Lite 从完整解压后的含中文路径启动，资源未导入时显示“请导入 ADB”提示。
- 对单文件发布中的条目、主程序集版本和已知开发标识进行封版核查；沿用此前高 DPI／主题布局、监控及隔离事务测试证据，本轮没有进行平板写入。
- 已知限制：Lite 缺少匹配资源时初始可能提示“请导入 ADB”，相应预览或修复不可用；首次备份无法验证时不能恢复未修复状态；Release v1.10 键盘仅检测；缺失词库全新安装、真实 USB 断连和真实故障回滚未完成真机验收。

### 分发状态

- Full 及其源码归档仅供个人保留；相关第三方工具、图片、词库和配置的可公开再分发授权尚未确认。
- Lite 为公开发布候选，部分内置展示素材的公开使用许可仍待确认；因此 v1.1.0 暂未公开发布，本仓库不上传 Full、Lite、源码归档或相关素材。

**English highlights:** First local stable freeze based on RC1, targeting Windows x64 with .NET 10 WPF self-contained publishing. Provides Full and Lite channels, device monitoring, policy-gated VisualFix/KeyboardFix operations, backup and recovery indexes, read-only Bluetooth diagnostics, and a Simplified Chinese UI. Release v1.6 retains validated operations; Release v1.10 is limited to verified image switching for VisualFix and inspection only for KeyboardFix. The stable build was not publicly released; third-party and asset rights still require review.

---

更完整的安装、使用和排错说明见 [docs/Installation.md](docs/Installation.md)、[docs/UserGuide.md](docs/UserGuide.md) 与 [docs/Troubleshooting.md](docs/Troubleshooting.md)。
