# TB322FC · One UI 9

## English

### Release v1.14

Target: TB322FC / SM-X840 · gts12pwifi · Android 17 (SDK 37) · One UI 9.0 · Release v1.14 · build `CP2A.260605.016.X840XXS2AZK7`. Mapping requires the primary user, an explicitly selected device, authorized root, and SELinux Enforcing. App and resource matches are checked against the built-in SHA-256 reference values.

| Module | Enabled only when | Still blocked |
| --- | --- | --- |
| VisualFix | Settings app matches; `DeviceImage.png` is a known Carbon Black or Ice White image; ownership `1000:1000`, mode `600`, the system-app data label, and backup state all pass checks | Overwriting an unknown image, installing when the image is missing, and restoring the original first state |
| KeyboardFix | HoneyBoard 5.9.40.78, XT9, all three file contents, paths, owner `10207:10207`, mode `600`, and the directory/app-data labels pass checks: identical-content reinstall when complete; fresh install only when all three files are absent, `zh_cn` is absent, the app data `files` directory is valid, and no conflicting records exist | Partial fills, overwriting damaged files, and manual removal |
| Unknown versions | The same hardware/system traits are compared read-only against the reference apps and actual files; unreadable data remains unknown | Every write, even when the app hash matches |

**Validation:** Carbon Black ↔ Ice White image switching and identical-content reinstallation of the complete Simplified Chinese dictionary passed on a Release v1.14 device. Fresh installation and interruption rollback passed isolated tests only; real-device installation with missing dictionaries, real USB disconnection, and on-device fault recovery have not been accepted. A transaction snapshot protects only the current operation and does not prove the factory state; intact resources do not prove native ROM integration.

**Other releases:** Release v1.13 remains read-only. Release v1.10 permits switching between known black and white images only; its keyboard is read-only. Release v1.6 retains validated color switching and identical-content dictionary reinstallation; a fresh dictionary install was tested in isolation only. Release v1.2, v1.4, v1.5, v1.9, other registered builds, and unrecognized builds retain their prior restrictions; the reported SM-X840 model alone never qualifies a device. RAM Plus and physical memory are displayed separately. Regular ADB is preferred; authorized root supplements missing monitoring nodes in read-only mode only.

## 简体中文

### Release v1.14

目标：TB322FC / SM-X840 · gts12pwifi · Android 17（SDK 37）· One UI 9.0 · Release v1.14 · 构建 `CP2A.260605.016.X840XXS2AZK7`。识别要求主用户、明确选择目标设备、已授权 Root 及 SELinux Enforcing。应用与资源匹配以内置 SHA-256 基准校验。

| 模块 | 仅在以下条件全部满足时开放 | 继续禁止 |
| --- | --- | --- |
| VisualFix | 设置应用匹配；`DeviceImage.png` 为已知碳晶黑或冰魄白图片；所有者 `1000:1000`、权限 `600`、系统应用数据标签及备份状态均通过检查 | 覆盖未知图片、缺图安装及恢复首次原始状态 |
| KeyboardFix | HoneyBoard 5.9.40.78、XT9、三项文件内容、路径、所有者 `10207:10207`、权限 `600`、目录及应用数据标签均通过检查：内容完整时允许同内容重装；只有三项全缺、`zh_cn` 不存在、应用数据 `files` 目录正常且无冲突记录时才允许全新安装 | 部分补齐、覆盖损坏文件及手动移除 |
| 未知版本 | 相同硬件与系统特征下只读对比参考应用与实际文件；无法读取时保持未知 | 所有写入，即使应用哈希相同 |

**验证边界：** 碳晶黑 ↔ 冰魄白图片切换及完整简体中文词库同内容重装已在 Release v1.14 真机通过。全新安装及中断回滚仅通过隔离测试；缺词库真机安装、真实 USB 断连及设备端故障恢复尚未完成验收。事务快照仅保护本次操作，不能证明出厂状态；资源完整也不能证明 ROM 原生集成。

**其他版本：** Release v1.13 继续只读。Release v1.10 仅允许已知黑白图片互切，键盘只读。Release v1.6 保留已验收的配色切换与词库同内容重装；全新词库安装仅经隔离测试。Release v1.2、v1.4、v1.5、v1.9、其他已登记版本及未知构建沿用原有限制；仅显示 SM-X840 不构成兼容证据。RAM Plus 与物理内存分列显示；普通 ADB 优先，已授权 Root 仅以只读方式补读缺失的监控节点。

## 한국어

### Release v1.14

대상: TB322FC / SM-X840 · gts12pwifi · Android 17(SDK 37) · One UI 9.0 · Release v1.14 · 빌드 `CP2A.260605.016.X840XXS2AZK7`. 기본 사용자, 명시적으로 선택한 기기, 루트 권한 승인 및 SELinux Enforcing이 필요합니다. 앱과 리소스 일치는 내장 SHA-256 기준값으로 검사합니다.

| 모듈 | 아래 조건을 모두 충족할 때만 허용 | 계속 차단 |
| --- | --- | --- |
| VisualFix | 설정 앱 일치, `DeviceImage.png`가 확인된 카본 블랙 또는 아이스 화이트 이미지, 소유자 `1000:1000`, 권한 `600`, 시스템 앱 데이터 레이블 및 백업 상태 검사 통과 | 알 수 없는 이미지 덮어쓰기, 이미지가 없는 상태의 설치, 최초 원래 상태 복원 |
| KeyboardFix | HoneyBoard 5.9.40.78, XT9, 세 파일의 내용·경로, 소유자 `10207:10207`, 권한 `600`, 디렉터리 및 앱 데이터 레이블 검사 통과: 내용이 완전할 때 동일 내용 재설치 가능; 세 파일이 모두 없고 `zh_cn`이 없으며 앱 데이터 `files` 폴더가 정상이고 충돌 기록이 없을 때만 신규 설치 가능 | 일부 파일만 채우기, 손상된 파일 덮어쓰기, 수동 제거 |
| 알 수 없는 버전 | 동일한 하드웨어·시스템 특성에서 참조 앱과 실제 파일을 읽기 전용으로 비교하며 읽을 수 없으면 알 수 없음으로 유지 | 앱 해시가 같더라도 모든 쓰기 차단 |

**검증 범위:** 카본 블랙 ↔ 아이스 화이트 이미지 전환과 중국어 간체 사전 전체의 동일 내용 재설치는 Release v1.14 실기기에서 통과했습니다. 신규 설치와 중단 롤백은 격리 테스트만 통과했으며, 사전이 없는 실기기 설치, 실제 USB 연결 끊김, 기기 측 장애 복구는 아직 검증되지 않았습니다. 작업 스냅샷은 현재 작업만 보호하며 출고 상태를 증명하지 않고, 리소스 무결성도 ROM 기본 내장을 증명하지 않습니다.

**이전 버전:** Release v1.13은 읽기 전용입니다. Release v1.10은 확인된 검은색·흰색 이미지 전환만 가능하며 키보드는 읽기 전용입니다. Release v1.6은 검증된 색상 전환과 동일 내용 사전 재설치를 유지하며, 사전 신규 설치는 격리 테스트만 통과했습니다. Release v1.2, v1.4, v1.5, v1.9, 기타 등록 빌드 및 알 수 없는 빌드는 기존 제한을 유지합니다. SM-X840으로 표시되는 것만으로는 호환성을 판단할 수 없습니다. RAM Plus와 물리 메모리는 별도로 표시됩니다. 일반 ADB를 우선 사용하며, 권한이 부여된 루트는 누락된 모니터링 항목을 읽기 전용으로 보충할 때만 사용합니다.
