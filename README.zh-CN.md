# Y700 OneUI Toolbox · v1.2.1

[English](README.md) · [简体中文](README.zh-CN.md) · [한국어](README.ko-KR.md)

适用于联想拯救者 Y700 第四代（TB322FC）One UI 9 移植环境的 Windows x64 工具。本软件由渐云科技（JIAN YUN TECHNOLOGY）独立开发，用于监控设备、检查系统资源，并在已授权设备上按策略校验条件执行修复。

## v1.2.1 更新内容

- 新增对 **One UI 9 移植版 Release v1.14** 的兼容性支持。
- 完善 Android 17 设备识别，适配新版 **SELinux Enforcing** 环境。
- 修复电池、GPU 频率及 ZRAM 读数问题；新增已授权 Root 只读补充采样。
- 优化 RAM Plus 信息显示。
- 为 Release v1.14 开放 **碳晶黑／冰魄白设备图片切换**，以及 **完整简体中文词库同内容重装**。
- 为 Release v1.14 新增三项词库全部缺失时的安装路径：须满足应用数据 `files` 目录正常、`zh_cn` 不存在且无冲突记录等安全条件。
- 未知 ROM 及异常资源状态继续禁止写入；部分补齐、覆盖损坏文件及手动移除仍被阻止。

## 验收状态

**已在 Release v1.14 的 TB322FC 真机通过（Android 17、One UI 9.0、SELinux Enforcing、已授权 Root）：** 碳晶黑 → 冰魄白 → 从独立快照恢复碳晶黑的切换通过，用户确认两种配色显示正常。完整简体中文词库同内容重装通过：快照回读、三项 inode 替换、哈希／权限／上下文复核通过，用户确认简体全键盘、九宫格、繁体拼音、英文和手写均正常。

**仅通过电脑端隔离测试，未在真机验收：** 全新词库安装（包括 v1.14 三项全缺且满足安全条件的路径），以及中断／故障回滚。尚未在真机测试缺失词库的全新安装，也未模拟真实断电。

**尚未完成真机验收：** 真实 USB 断连及设备端故障恢复。v1.14 写入验收由专项验收构建调用生产 `Engine.Perform` 事务完成；最终增量 EXE 未重复执行设备写入。本次增量未重复进行恢复至修复前原始状态的真机测试，也未重跑完整多语言界面测试矩阵。

各版本精确开放条件见 [COMPATIBILITY.md](COMPATIBILITY.md)。

## 获取与分发

当前最新公开版本是 **v1.2.1 Full**：请从 [v1.2.1 Release](https://github.com/wufionapke059-glitch/Y700-OneUI-Toolbox/releases/tag/v1.2.1) 下载 `Y700_OneUI_Toolbox_v1.2.1_Full.zip`，并用随附的公开 SHA-256 文件核对。SHA-256：`1D3B59804BAADD78FF18B8EB097535E66F4D05C074701D10433506DF864AE73E`。[v1.2.0 Lite Release](https://github.com/wufionapke059-glitch/Y700-OneUI-Toolbox/releases/tag/v1.2.0) 作为历史版本继续保留。核心源码保持闭源，不在本仓库公开。

Full 内置 Android platform-tools、三星简体中文 XT9 词库、联想设备配色图片及微信／支付宝收款码与中心头像。包内原始声明均完整保留，其中注明仅供私人使用及／或再分发或展示授权尚未确认。项目所有者已知悉上述许可风险并确认公开本次发行。公开本身不表示第三方授权已经取得，不重新许可任何第三方素材，也不撤销已经授予的 GPL 权利。使用者应自行遵守适用的第三方条款。本公开仓库 Git 树仅含文档，不含 v1.2.1 源码、EXE 或压缩包；Full ZIP 仅作为 Release 附件分发。

以下公开指南、截图及摘要对应历史 v1.2.0 Lite，截图使用模拟数据：

![Y700 · Lite · Demo](screenshots/zh-CN/0-Home.png)

[历史 v1.2.0 Lite 外观修复说明](docs/visualfix.md) · [键盘修复说明](docs/keyboardfix.md) · [v1.2.0 Lite SHA-256](release/SHA256SUMS.txt) · [v1.2.0 技术说明](docs/technical-notes/README.md)

[v1.2.0 Lite 安装指南](docs/installation.md) · [功能](docs/features.md) · [v1.2.1 兼容性](COMPATIBILITY.md) · [排查](docs/troubleshooting.md) · [免责声明](DISCLAIMER.md) · [第三方声明](THIRD_PARTY_NOTICES.md)

## 许可与源码公开状态

Y700 OneUI Toolbox 永久免费供个人非商业使用。核心源码闭源，不在本仓库公开。任何商业使用须事先取得渐云科技（JIAN YUN TECHNOLOGY）的书面授权；保留自愿打赏，但打赏不改变许可权利，也不构成商业授权。

本项目不属于 OSI 认证的开源许可项目。仓库中的 GPL-3.0 文本系此前 v1.2.1 维护阶段加入，现原样保留为历史记录。对于已经实际分发且已有效获得 GPL-3.0 授权的副本，其权利不被撤销或限制：权利人继续享有 GPL 授予的全部权利，包括商业使用。新的商业授权政策适用于尚未依据 GPL 授权的内容及未来最终确认的版本。根许可证文件的最终处理仍须项目所有者书面确认。

第三方组件及内置资源仍适用各自的声明与许可，不因本项目而被重新授权。Copyright © 2026 渐云科技（JIAN YUN TECHNOLOGY）。感谢 xoey0814 维护 ROM。与联想、三星及 ROM 开发者无官方隶属或背书关系。
