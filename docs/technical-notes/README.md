# Read-only evidence · Release v1.13

## English

Verified on TB322FC with Android 17, One UI 9.0 and build CP2A.260605.016.X840XXS2AZK7. The client compares vendor and ODM identifiers, SDK, product, release string, build and app hashes. It checks ADB authorization and root separately. A positive read does not enable writes.

VisualFix found the expected Carbon Black PNG at the Settings app’s device-protected files/DeviceImage.png. Mode 0600, UID/GID 1000, single link, SELinux system_app_data_file. Compared with v1.10, only classes3.dex changed inside the Settings APK. Decompiled DeviceImageFileUtils was equivalent.

KeyboardFix matched two LDB files and zh_cn/config.xml in HoneyBoard’s files directory. Mode 0600, UID/GID 10207, single link, app_data_file:s0:c512,c768. HoneyBoard 5.9.40.78 and XT9 matched v1.10. These IDs are observations, not instructions to change permissions.

Likely retained through upgrade. Clean ROM inclusion, actual rendering, input behavior and writes on v1.13 remain unverified. Never weaken SELinux or change ownership to force a match.

## 简体中文

已验证 TB322FC、Android 17、One UI 9.0 和构建 CP2A.260605.016.X840XXS2AZK7。核对 vendor、ODM、SDK、产品名、发行字符串、构建与应用摘要。ADB 授权、Root 分别检测，读取成功不会开放写入。

设置应用设备保护目录 files/DeviceImage.png 匹配碳晶黑。0600、UID/GID 1000、单链接、SELinux 类型 system_app_data_file。与 v1.10 对比，设置 APK 仅 classes3.dex 改变，DeviceImageFileUtils 反编译内容一致。

HoneyBoard 的 files 下两个 LDB 和 zh_cn/config.xml 匹配。0600、UID/GID 10207、单链接、app_data_file:s0:c512,c768。HoneyBoard 5.9.40.78 与 XT9 摘要不变。上述属性仅为样本观察。

推测为升级保留。未验证纯净 ROM 是否集成、实际显示、输入或写入。不要通过修改权限或 SELinux 强行匹配。

## 한국어

TB322FC, Android 17, One UI 9.0, 빌드 CP2A.260605.016.X840XXS2AZK7에서 확인했습니다. vendor와 ODM 식별자, SDK, 제품명, ROM 버전 문자열, 빌드 및 앱 해시를 비교합니다. ADB 승인과 루트 권한은 별도로 확인합니다. 파일을 읽을 수 있어도 쓰기가 허용되지는 않습니다.

설정 앱의 기기 보호 저장소에 있는 files/DeviceImage.png는 카본 블랙 파일과 일치했습니다. 권한 0600, UID/GID 1000, 링크 수 1, SELinux 유형 system_app_data_file입니다. v1.10과 비교해 설정 APK 내부에서는 classes3.dex만 변경됐고 DeviceImageFileUtils의 디컴파일 결과는 같았습니다.

HoneyBoard의 files 폴더에 있는 LDB 두 개와 zh_cn/config.xml이 기준과 일치했습니다. 권한 0600, UID/GID 10207, 링크 수 1, app_data_file:s0:c512,c768입니다. HoneyBoard 5.9.40.78과 XT9 해시는 그대로였습니다.

업그레이드 과정에서 유지된 것으로 보입니다. 새 ROM에 기본 포함되는지, 실제 표시와 입력이 정상인지, 쓰기가 가능한지는 확인하지 않았습니다. 검사에 맞추기 위해 권한이나 SELinux를 변경하지 마세요.
