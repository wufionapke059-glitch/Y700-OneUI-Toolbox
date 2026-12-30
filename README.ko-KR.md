# Y700 OneUI Toolbox · v1.2.1

[English](README.md) · [简体中文](README.zh-CN.md) · [한국어](README.ko-KR.md)

리전 Y700 4세대(TB322FC)의 One UI 9 포트 환경을 위한 Windows x64 도구입니다. JIAN YUN TECHNOLOGY(渐云科技)가 독립적으로 개발했으며, 기기를 모니터링하고 시스템 리소스를 확인하며 승인된 기기에서 정책 검사를 통과한 복구 작업을 수행합니다.

## v1.2.1 업데이트 내용

- **One UI 9 포트 Release v1.14** 호환성 지원을 추가했습니다.
- Android 17 기기 식별을 개선하고 새로운 **SELinux Enforcing** 환경에 맞게 조정했습니다.
- 배터리, GPU 클록 및 ZRAM 읽기 문제를 수정하고, 권한이 부여된 루트를 통한 읽기 전용 보충 샘플링을 추가했습니다.
- RAM Plus 정보 표시를 개선했습니다.
- Release v1.14에서 **카본 블랙／아이스 화이트 기기 이미지 전환**과 **중국어 간체 사전 전체의 동일 내용 재설치**를 개방했습니다.
- Release v1.14에서 사전 파일 세 개가 모두 없고 안전 조건을 충족할 때 신규 설치할 수 있도록 했습니다. 앱 데이터의 `files` 폴더가 정상이고 `zh_cn`이 없으며 충돌하는 기록이 없어야 합니다.
- 알 수 없는 ROM과 비정상 리소스 상태에는 계속 쓰기가 차단됩니다. 일부 파일만 채우기, 손상된 파일 덮어쓰기, 수동 제거는 계속 금지됩니다.

## 검증 상태

**Release v1.14 TB322FC 실기기에서 통과(Android 17, One UI 9.0, SELinux Enforcing, 루트 권한 승인):** 카본 블랙 → 아이스 화이트 → 독립 스냅샷에서 카본 블랙 복원이 통과했으며 사용자가 두 색상의 정상 표시를 확인했습니다. 중국어 간체 사전 전체의 동일 내용 재설치도 스냅샷 재읽기, 세 파일의 inode 교체, 해시·권한·컨텍스트 검증과 사용자의 키보드 정상 동작 확인까지 통과했습니다.

**PC 격리 테스트만 통과했으며 실기기에서는 검증하지 않음:** 사전 신규 설치(v1.14에서 세 항목이 모두 없고 안전 조건을 충족하는 새 경로 포함)와 중단·오류 롤백. 사전이 없는 상태의 실제 기기 신규 설치는 테스트하지 않았고 실제 전원 차단도 시뮬레이션하지 않았습니다.

**아직 실기기에서 검증되지 않음:** 실제 USB 연결 끊김과 기기 측 장애 복구. v1.14 쓰기 검증은 전용 검증 빌드가 실제 `Engine.Perform` 트랜잭션을 호출하는 방식으로 수행했으며, 최종 증분 EXE로 기기 쓰기를 반복하지 않았습니다. 이번 증분에서는 수리 전 원래 상태로의 복원과 전체 다국어 UI 테스트 매트릭스도 다시 검증하지 않았습니다.

정확한 버전별 조건은 [COMPATIBILITY.md](COMPATIBILITY.md)를 참고하세요.

## 배포 및 다운로드

현재 **공개 다운로드 가능한 최신 빌드**는 [Releases](https://github.com/wufionapke059-glitch/Y700-OneUI-Toolbox/releases/tag/v1.2.0)의 **v1.2.0 Lite**입니다. v1.2.1은 **Full 개인용 후보 빌드**이며 제3자 리소스의 재배포 권한이 확인될 때까지 공개 배포하지 않습니다.

Full에는 Android 플랫폼 도구, 삼성 중국어 간체 XT9 사전, Lenovo 기기 색상 이미지와 결제용 QR 코드가 포함됩니다. 포함된 고지에는 개인용으로만 사용하도록 명시되어 있으므로 Full과 그 안의 제3자 리소스를 다시 업로드하거나 배포하지 마세요. 이 공개 저장소는 문서만 포함하며 v1.2.1 EXE나 압축 파일은 없습니다.

아래 공개 안내, 스크린샷 및 해시는 현재 제공 중인 v1.2.0 Lite에 해당하며 스크린샷은 모의 데이터를 사용합니다.

![Y700 · Lite · Demo](screenshots/ko/0-Home.png)

[v1.2.0 Lite VisualFix 안내](docs/visualfix.md) · [KeyboardFix 안내](docs/keyboardfix.md) · [v1.2.0 Lite SHA-256](release/SHA256SUMS.txt) · [v1.2.0 기술 참고](docs/technical-notes/README.md)

[v1.2.0 Lite 설치 안내](docs/installation.md) · [기능](docs/features.md) · [v1.2.1 호환성](COMPATIBILITY.md) · [문제 해결](docs/troubleshooting.md) · [면책 안내](DISCLAIMER.md) · [타사 고지](THIRD_PARTY_NOTICES.md)

## 라이선스

Y700 OneUI Toolbox는 **GNU General Public License v3.0(GPL v3.0)**에 따라 배포되는 자유 소프트웨어입니다([LICENSE](LICENSE)). 제3자 구성 요소와 포함된 리소스는 각자의 고지와 조건을 따르며 GPL에 의해 재허가되지 않습니다. Copyright © 2026 JIAN YUN TECHNOLOGY(渐云科技). ROM을 관리해 주시는 xoey0814 님께 감사드립니다. Lenovo, 삼성 또는 ROM 개발자와의 공식 제휴나 보증은 없습니다.
