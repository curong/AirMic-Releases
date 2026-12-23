[![AirMic · 휴대폰을 PC 마이크로](docs/cover.png)](https://curong.github.io/AirMic-Releases/)

## AirMic Next · 1.0.0 Alpha 8 · Windows / Android

[Windows x64 EXE](https://github.com/curong/AirMic-Releases/releases/download/v1.0.0-alpha.8/AirMic-Next.exe) · [갤럭시 ARM64 APK](https://github.com/curong/AirMic-Releases/releases/download/v1.0.0-alpha.8/AirMic-Next-android-arm64.apk)

PC에서 **기기 기억하기**를 선택하고 QR을 한 번 스캔하세요. 이후 휴대폰에서 **최근 연결**을 누르면 등록된 PC로 음성을 보냅니다. 기본값은 항상 전달입니다. 마이크 사용을 끝내려면 휴대폰에서 **전송 중지**를 누르세요.

Windows에서 Tailscale이 늦게 켜지거나 등록된 주소가 다시 활성화되면 AirMic이 2초마다 확인해 연결 대기를 자동으로 재개합니다.

Windows에서 ×를 누르면 트레이에서 수신을 계속합니다. 완전히 종료하려면 트레이 메뉴에서 종료를 선택하세요. 갤럭시는 화면 잠금 중 전송을 유지하도록 개선했고, 등록된 PC와 전송 중 통신이 끊기면 약 5분간 재연결을 시도합니다. 각 기기의 연결 기록에서 최근 100건을 볼 수 있습니다.

갤럭시 Alpha 6은 서명이 달라 기존 AirMic Next를 삭제한 뒤 설치해야 합니다. 삭제하면 등록과 설정, 권한이 초기화됩니다. 재설치 후 PC에서 연결 종료 → 등록 삭제 → 기기 기억하기 → 연결 QR 만들기 순서로 진행하고 휴대폰에서 다시 스캔하세요. Windows는 코드 서명 전입니다. 기존 0.10과는 QR이 호환되지 않습니다.

[설치 안내](https://curong.github.io/AirMic-Releases/#next) · [변경 사항과 SHA-256](https://github.com/curong/AirMic-Releases/releases/tag/v1.0.0-alpha.8) · [Mac 및 Linux 이전 Alpha 1](https://github.com/curong/AirMic-Releases/releases/tag/v1.0.0-alpha.1)

## AirMic 공개 베타 · Windows 0.10.2 / 그 외 0.10.0

[다운로드 페이지](https://curong.github.io/AirMic-Releases/) · [버전 기록과 SHA-256](https://github.com/curong/AirMic-Releases/releases) · [문제 신고](https://github.com/curong/AirMic-Releases/issues)

| 기기 | 파일 | 설치 방법 |
|---|---|---|
| Windows 10·11 x64 | [Windows ZIP](https://github.com/curong/AirMic-Releases/releases/download/v0.10.2-beta.1/AirMic-Windows-0.10.2-x64.zip) | 전체 압축 해제 후 `AirMic-Windows.exe` 실행 |
| 갤럭시 등 Android ARM64 | [Android APK](https://github.com/curong/AirMic-Releases/releases/download/v0.10.0-beta.1/AirMic-Galaxy-0.10.0.apk) | 휴대폰에서 APK를 열어 설치 |
| macOS Apple Silicon · Intel | [DMG](https://github.com/curong/AirMic-Releases/releases/download/v0.10.0-beta.1/AirMic-macOS-0.10.0-universal.dmg) | 실험판 · Apple 공증 전 |
| Linux x86-64 | [tar.gz](https://github.com/curong/AirMic-Releases/releases/download/v0.10.0-beta.1/AirMic-Linux-0.10.0-x86_64.tar.gz) | 실험판 · pactl 필요 |
| iPhone | 준비 중 | 현재 설치 가능한 iOS 배포본은 없습니다. |

Windows 실행 파일은 코드 서명 전입니다. [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)와 .NET Framework 4.8이 필요합니다. 기존 Android 테스트 빌드와 공개 빌드는 서명이 다릅니다. 기존 앱 삭제 시 저장된 PC 정보도 지워집니다.

### Windows 연결하기

1. PC에서 [VB-CABLE](https://vb-audio.com/Cable/)을 처음 설치했다면 재부팅하세요. AirMic에서 장치가 잡히지 않으면 **오디오 장치 찾기**를 누르고 **CABLE Input**을 확인하세요.
2. PC와 휴대폰을 같은 공유기 또는 Tailscale 네트워크에 연결하세요. PC 트레이에서 AirMic 아이콘을 우클릭하면 **네트워크 변경**을 선택할 수 있습니다.
3. 휴대폰 AirMic으로 PC의 QR을 스캔하고 **마이크 켜기**를 누르세요. 화면을 잠그려면 전송을 먼저 시작하세요.
4. 통화·녹음 앱의 마이크를 **CABLE Output**으로 지정하고 **F8**을 누른 채 말하세요. PC에서 **F8 변경**을 누르고 Caps Lock 등 원하는 키를 누르거나 **목록에서 직접 선택**한 뒤 **저장**하세요. 다른 앱에서 쓰는 단축키와 겹치지 않도록 설정하세요.

> **F8을 놓아도 휴대폰에서 PC까지는 음성이 전달됩니다.** 사용이 끝나면 휴대폰에서 **전송 중지**를 누르세요. 연결 QR이나 PC 주소가 보이는 화면은 공개하지 마세요.

### Mac과 Linux 연결하기

- **macOS 실험판** — Apple Silicon과 Intel용 통합 DMG입니다. Google Chrome과 [BlackHole 2ch](https://github.com/ExistentialAudio/BlackHole) 설치가 필요합니다. 앱을 Applications로 복사하세요. 임시 서명만 적용했으며 Apple Developer ID 서명과 공증 전이라 macOS가 실행을 차단할 수 있습니다.
- **Linux x86-64 실험판** — Ubuntu 22.04 환경에서 빌드했습니다. Chrome 또는 Chromium과 pactl이 필요합니다. PulseAudio 또는 PipeWire의 Pulse 호환 환경에서 압축을 풀고 터미널에서 `./airmic`을 실행하세요. 수신기 실행 시 임시 가상 장치를 만듭니다.



Chrome에서 오디오 시작을 누르고 권한을 허용한 뒤 휴대폰으로 QR을 스캔하세요. 통화 앱의 입력을 Mac은 BlackHole 2ch, Linux는 AirMic_Microphone 또는 AirMic_Output의 모니터로 선택하세요. 스피커는 원래 장치를 유지하세요. 새로 실행할 때마다 QR을 다시 스캔합니다. 연결되면 바로 전달되며 전역 단축키는 Windows 전용입니다. 사용 후 휴대폰의 전송 중지와 수신기의 AirMic 종료를 누르세요. Mac과 Linux는 새 버전 알림 후 수동 설치입니다.

### 업데이트

Windows 0.10.0 이하에서는 최신 ZIP을, Android 0.9.1 이하에서는 최신 APK를 직접 설치하세요. 이후 버전부터 실행 시 GitHub Pages에서 업데이트를 확인합니다. Windows는 사용자 동의 후 자동으로 설치하고 재시작합니다. Android는 시스템 설치 승인이 필요합니다. 음성 전송 중에는 설치를 보류합니다.

[외부 소프트웨어 및 라이선스](THIRD_PARTY.md)

Android QR 스캔에 쓰이는 Google ML Kit는 성능과 사용 통계를 Google로 전송합니다. [자세히 보기](https://developers.google.com/ml-kit/terms)


