[![AirMic · 휴대폰을 PC 마이크로](docs/cover.png)](https://curong.github.io/AirMic-Releases/)

## AirMic 공개 베타 · Windows 0.9.2 / Android 0.9.1

[다운로드 페이지](https://curong.github.io/AirMic-Releases/) · [버전 기록과 SHA-256](https://github.com/curong/AirMic-Releases/releases) · [문제 신고](https://github.com/curong/AirMic-Releases/issues)

| 기기 | 파일 | 설치 방법 |
|---|---|---|
| Windows 10·11 x64 | [Windows ZIP](https://github.com/curong/AirMic-Releases/releases/download/v0.9.2-beta.1/AirMic-Windows-0.9.2-x64.zip) | 전체 압축 해제 후 `AirMic-Windows.exe` 실행 |
| 갤럭시 등 Android ARM64 | [Android APK](https://github.com/curong/AirMic-Releases/releases/download/v0.9.1-beta.1/AirMic-Galaxy-0.9.1.apk) | 휴대폰에서 APK를 열어 설치 |
| iPhone | 준비 중 | 현재 설치 가능한 iOS 배포본은 없습니다. |

Windows 실행 파일은 코드 서명 전입니다. [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)와 .NET Framework 4.8이 필요합니다. 기존 Android 테스트 빌드와 공개 빌드는 서명이 다릅니다. 기존 앱 삭제 시 저장된 PC 정보도 지워집니다.

### 연결하기

1. PC에서 [VB-CABLE](https://vb-audio.com/Cable/)을 처음 설치했다면 재부팅하세요. AirMic에서 장치가 잡히지 않으면 **오디오 장치 찾기**를 누르고 **CABLE Input**을 확인하세요.
2. PC와 휴대폰을 같은 공유기 또는 Tailscale 네트워크에 연결하세요. PC 트레이에서 AirMic 아이콘을 우클릭하면 **네트워크 변경**을 선택할 수 있습니다.
3. 휴대폰 AirMic으로 PC의 QR을 스캔하고 **마이크 켜기**를 누르세요. 화면을 잠그려면 전송을 먼저 시작하세요.
4. 통화·녹음 앱의 마이크를 **CABLE Output**으로 지정하고 **F8**을 누른 채 말하세요. PC에서 **F8 변경**을 누르고 원하는 조합을 입력한 뒤 **저장**하세요. 다른 앱에서 쓰는 단축키와 겹치지 않도록 설정하세요.

> **F8을 놓아도 휴대폰에서 PC까지는 음성이 전달됩니다.** 사용이 끝나면 휴대폰에서 **전송 중지**를 누르세요. 연결 QR이나 PC 주소가 보이는 화면은 공개하지 마세요.

현재 업데이트는 위 링크에서 직접 내려받아 설치합니다. 이 저장소는 설치 파일과 사용 안내를 제공합니다.

[외부 소프트웨어 및 라이선스](THIRD_PARTY.md)

Android QR 스캔에 쓰이는 Google ML Kit는 성능과 사용 통계를 Google로 전송합니다. [자세히 보기](https://developers.google.com/ml-kit/terms)
