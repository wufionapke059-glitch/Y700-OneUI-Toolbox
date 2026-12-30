# Y700 OneUI Toolbox · v1.2.1

[English](README.md) · [简体中文](README.zh-CN.md) · [한국어](README.ko-KR.md)

A Windows x64 companion for the Lenovo Legion Y700 (4th gen, TB322FC) running a One UI 9 port. It is an independent project by JIAN YUN TECHNOLOGY (渐云科技) for monitoring the tablet, inspecting system resources, and performing policy-gated repairs on authorized devices.

## What's new in v1.2.1

- Added compatibility support for **One UI 9 port Release v1.14**.
- Improved Android 17 device identification and adapted to newer **SELinux Enforcing** environments.
- Fixed readings for battery, GPU frequency, and ZRAM; added authorized-root read-only supplemental sampling.
- Improved RAM Plus information display.
- Opened **Carbon Black / Ice White device-image switching** and **identical-content reinstallation of the complete Simplified Chinese keyboard dictionary** for Release v1.14.
- Added dictionary installation for Release v1.14 when all three dictionary files are absent and the safety conditions are met: the app data files directory is valid, `zh_cn` is absent, and there are no conflicting records.
- Unknown ROMs and abnormal resource states remain write-protected. Partial fills, overwriting damaged files, and manual removal remain blocked.

## Validation status

**Verified on a real Release v1.14 TB322FC (Android 17, One UI 9.0, SELinux Enforcing, authorized root):** Carbon Black → Ice White → restoration of Carbon Black from an independent snapshot passed, and the user confirmed both colors displayed normally. Identical-content reinstallation of the complete Simplified Chinese dictionary passed with snapshot readback, inode replacement, hash/permission/context checks, and normal keyboard use confirmed by the user.

**Isolated PC tests only — not accepted on real hardware:** fresh dictionary installation, including the new v1.14 path when all three dictionary files are absent, and interruption/fault rollback. Real-device installation with missing dictionaries was not tested.

**Not yet verified on a real device:** a real USB disconnection and on-device fault recovery. The v1.14 write acceptance used a dedicated acceptance build invoking the production `Engine.Perform` transaction; the final incremental executable was not used for repeated device writes. This increment did not repeat restoration to the original pre-repair state or the complete multilingual UI test matrix.

See [COMPATIBILITY.md](COMPATIBILITY.md) for exact v1.14 gates and retained policies for other releases.

## Availability and distribution

The latest public release is **v1.2.1 Full**: download `Y700_OneUI_Toolbox_v1.2.1_Full.zip` from the [v1.2.1 Release](https://github.com/wufionapke059-glitch/Y700-OneUI-Toolbox/releases/tag/v1.2.1) and verify it against the accompanying public SHA-256 file. SHA-256: `1D3B59804BAADD78FF18B8EB097535E66F4D05C074701D10433506DF864AE73E`. The [v1.2.0 Lite Release](https://github.com/wufionapke059-glitch/Y700-OneUI-Toolbox/releases/tag/v1.2.0) remains available as a historical version. The core source code remains closed and is not published.

Full bundles Android platform-tools, Samsung Simplified Chinese XT9 dictionaries, Lenovo device-color images, and WeChat/Alipay payment QR codes and their center avatars. Their original notices are retained in the archive and state private use only and/or unconfirmed redistribution or display permission. The project owner has authorized this public release while aware of those unresolved licensing risks. Publication does not assert that those third-party permissions have been granted, does not relicense any third-party material, and does not revoke any GPL rights already granted. Users are responsible for complying with applicable third-party terms. The public repository contains documentation only and no v1.2.1 source, EXE, or archive inside the Git tree; the Full ZIP is distributed only as a Release asset.

The following public guide links and screenshots describe the historical v1.2.0 Lite edition and use simulated data:

![Y700 · Lite · Demo](screenshots/en/0-Home.png)

[Historical v1.2.0 Lite VisualFix notes](docs/visualfix.md) · [KeyboardFix notes](docs/keyboardfix.md) · [v1.2.0 Lite SHA-256](release/SHA256SUMS.txt) · [v1.2.0 technical notes](docs/technical-notes/README.md)

[Public v1.2.0 Lite installation](docs/installation.md) · [Features](docs/features.md) · [v1.2.1 compatibility](COMPATIBILITY.md) · [Troubleshooting](docs/troubleshooting.md) · [Disclaimer](DISCLAIMER.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)

## Licensing and source availability

Y700 OneUI Toolbox is provided free of charge for personal, non-commercial use. Its core source code is closed and is not published in this repository. Any commercial use requires prior written authorization from JIAN YUN TECHNOLOGY (渐云科技); voluntary donations remain available but do not change license rights or grant commercial rights.

The project is not offered under an OSI-approved open-source license. The GPL-3.0 text in this repository was added during an earlier v1.2.1 maintenance state and is preserved unchanged as a historical record. For copies already actually distributed with valid GPL-3.0 grants, those rights are not revoked or restricted: recipients retain all rights granted by the GPL, including commercial use. The new commercial-authorization policy applies to material not already licensed under the GPL and to future releases as finally confirmed. Final disposition of the root license file remains subject to the owner's written confirmation.

Third-party components and bundled assets remain subject to their own notices and are not relicensed by the project. Copyright © 2026 JIAN YUN TECHNOLOGY (渐云科技). Thanks to xoey0814 for maintaining the ROM. No official affiliation or endorsement by Lenovo, Samsung, or the ROM developer is claimed.
