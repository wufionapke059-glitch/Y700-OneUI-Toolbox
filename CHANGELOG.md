# Changelog

## 1.2.1

### English

- Added compatibility support for One UI 9 port Release v1.14.
- Improved Android 17 device identification and adapted to newer SELinux Enforcing environments.
- Fixed battery, GPU frequency, and ZRAM readings. Added authorized-root read-only supplemental sampling.
- Improved RAM Plus information display.
- Enabled Carbon Black / Ice White device-image switching for Release v1.14 following real-device acceptance.
- Enabled identical-content reinstallation of the complete Simplified Chinese keyboard dictionary for Release v1.14 following real-device acceptance.
- Added dictionary installation for Release v1.14 when all three files are absent, the app data `files` directory is valid, `zh_cn` is absent, and there are no conflicting records. Fresh installation and interruption rollback have passed isolated PC tests only.
- Retained write protection for unknown ROMs and abnormal resources. Partial fills, overwriting damaged files, and manual removal remain blocked.
- Retained the existing brand and third-party notices. The software is free for personal, non-commercial use; the core source remains closed and any commercial use requires prior written authorization. Voluntary donations remain available. Historical GPL-3.0 rights already validly granted for distributed copies are not revoked or restricted. Third-party components and bundled assets remain under their own terms.

**Validation boundary:** Image switching and full dictionary identical-content reinstallation passed on a Release v1.14 TB322FC. Fresh installation and interruption rollback were tested in isolation only. Real USB disconnection and on-device fault recovery have not completed real-device acceptance. The v1.2.1 Full package remains private-use only and is not publicly distributed while third-party redistribution permission is unresolved.

### 简体中文

- 新增对 One UI 9 移植版 Release v1.14 的兼容性支持。
- 完善 Android 17 设备识别，适配新版 SELinux Enforcing 环境。
- 修复电池、GPU 频率及 ZRAM 读取问题；新增已授权 Root 只读补充采样。
- 优化 RAM Plus 信息显示。
- Release v1.14 的碳晶黑／冰魄白设备图片切换通过真机验收并开放。
- Release v1.14 的完整简体中文词库同内容重装通过真机验收并开放。
- Release v1.14 新增三项词库全部缺失时的安装路径；须应用数据 `files` 目录正常、`zh_cn` 不存在且无历史冲突等安全条件满足。全新安装及中断回滚仅通过电脑端隔离测试。
- 保留未知 ROM 及异常资源写入保护；部分补齐、覆盖损坏文件和手动移除仍被禁止。
- 保留原有品牌与第三方声明。软件永久免费供个人非商业使用；核心源码保持闭源，任何商业使用须事先取得书面授权；保留自愿打赏。对已实际分发且已有效获得 GPL-3.0 授权的副本，其历史权利不被撤销或限制。第三方组件及内置资源继续适用各自许可。

**验收边界：** 黑白图片切换及完整词库同内容重装已在 Release v1.14 TB322FC 真机通过。全新安装及中断回滚仅通过隔离测试。真实 USB 断连及设备端故障恢复尚未完成真机验收。v1.2.1 Full 仍为私人使用候选包，在第三方资源再分发授权未解决前不公开发布。

### 한국어

- One UI 9 포트 Release v1.14 호환성 지원을 추가했습니다.
- Android 17 기기 식별을 개선하고 새 SELinux Enforcing 환경에 맞게 조정했습니다.
- 배터리, GPU 클록 및 ZRAM 읽기 문제를 수정하고, 권한이 부여된 루트를 통한 읽기 전용 보충 샘플링을 추가했습니다.
- RAM Plus 정보 표시를 개선했습니다.
- Release v1.14의 카본 블랙／아이스 화이트 기기 이미지 전환을 실기기 검증 후 개방했습니다.
- Release v1.14의 중국어 간체 키보드 사전 전체 동일 내용 재설치를 실기기 검증 후 개방했습니다.
- Release v1.14에서 사전 파일 세 개가 모두 없고 앱 데이터 `files` 폴더가 정상이며 `zh_cn`이 없고 충돌하는 기록이 없을 때 설치할 수 있는 경로를 추가했습니다. 신규 설치와 중단 롤백은 PC 격리 테스트만 통과했습니다.
- 알 수 없는 ROM과 비정상 리소스에 대한 쓰기 보호를 유지했습니다. 일부 파일만 채우기, 손상된 파일 덮어쓰기, 수동 제거는 계속 금지됩니다.
- 기존 브랜드 및 제3자 고지를 유지했습니다. 소프트웨어는 개인적·비상업적 용도로 무료이며 핵심 소스는 비공개입니다. 모든 상업적 이용에는 사전 서면 승인이 필요하며 자발적 후원은 유지됩니다. 이미 실제 배포되어 GPL-3.0 권한을 유효하게 부여받은 사본의 역사적 권리는 철회되거나 제한되지 않습니다. 제3자 구성 요소와 포함된 리소스는 각자의 조건을 따릅니다.

**검증 범위:** 이미지 색상 전환과 전체 사전 동일 내용 재설치는 Release v1.14 TB322FC 실기기에서 통과했습니다. 신규 설치와 중단 롤백은 격리 테스트만 통과했습니다. 실제 USB 연결 끊김 및 기기 측 장애 복구는 아직 실기기 검증을 완료하지 못했습니다. v1.2.1 Full 패키지는 개인용 후보이며 제3자 리소스 재배포 권한이 확인될 때까지 공개 배포하지 않습니다.

## 1.2.0

### English

Chinese, English and Korean switching with saved preferences. Read-only inspection for Release v1.13. Public Lite omits payment images and donation controls.

### 简体中文

新增简中、英语、韩语切换及偏好保存。支持 v1.13 文件只读检查。公开 Lite 移除支付图片和打赏入口。

### 한국어

중국어 간체, 영어, 한국어를 전환하고 선택한 언어를 저장할 수 있습니다. v1.13 파일 검사는 읽기 전용입니다. 공개용 Lite에서는 결제 이미지와 후원 메뉴를 제외했습니다.
