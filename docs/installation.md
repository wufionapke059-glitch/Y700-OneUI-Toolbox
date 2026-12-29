# Windows x64 · Lite

## English

1. Compare the ZIP hash with [SHA256SUMS.txt](../release/SHA256SUMS.txt). Extract the ZIP and run the EXE. No separate .NET installation is needed.
2. Obtain matching [Android platform-tools](https://developer.android.com/tools/releases/platform-tools) 37.0.1. In Settings import the extracted folder containing adb.exe and both Windows DLLs. Other versions may fail verification.
3. Connect by USB, authorize the computer, select the device and refresh. Import authorized repair resources separately if needed.

## 简体中文

1. 核对 ZIP 与 [SHA256SUMS.txt](../release/SHA256SUMS.txt)，完整解压后运行 EXE。无需另装 .NET。
2. 自行取得匹配的 [Android 平台工具](https://developer.android.com/tools/releases/platform-tools) 37.0.1。在设置中导入含 adb.exe 和两个配套 DLL 的解压目录。其他版本可能无法通过校验。
3. 用 USB 连接，确认电脑授权，选择设备并刷新。按需另行导入有权使用的修复资源。

## 한국어

1. ZIP의 해시를 [SHA256SUMS.txt](../release/SHA256SUMS.txt)와 비교합니다. 압축을 모두 풀고 EXE를 실행하세요. .NET을 따로 설치할 필요는 없습니다.
2. [Android 플랫폼 도구](https://developer.android.com/tools/releases/platform-tools) 37.0.1을 준비합니다. 설정에서 adb.exe와 Windows DLL 두 개가 들어 있는 폴더를 가져오세요. 다른 버전은 검증에 실패할 수 있습니다.
3. USB로 연결하고 PC를 승인한 다음 기기를 선택하고 새로고침합니다. 필요하면 사용 권한이 있는 복구 리소스를 별도로 가져오세요.

### PowerShell

    Get-FileHash -Algorithm SHA256 .\Y700_OneUI_Toolbox_v1.2.0_Lite.zip
