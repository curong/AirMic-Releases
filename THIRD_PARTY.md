# 외부 소프트웨어와 라이선스

## Windows

- Microsoft.Web.WebView2 1.0.4402.50의 Core, WinForms, x64 Loader를 사용합니다. [라이선스](notices/WebView2-LICENSE.txt) · [고지](notices/WebView2-NOTICE.txt) · [Apache 2.0](notices/Apache.txt)
- QRCode for JavaScript © 2009 Kazuhiko Arase. [MIT](notices/QR-LICENSE.txt). 브라우저에서 동작하도록 모듈을 묶었습니다.
- [VB-CABLE](https://vb-audio.com/Cable/)은 VB-Audio의 별도 제품입니다. 배포 ZIP에 포함하지 않으며 사용자가 동의하면 공식 사이트에서 설치 프로그램을 내려받습니다. 사용 조건은 해당 공급자의 안내를 확인하세요.

## Android

[Flutter 빌드가 APK에 포함한 고지문 원문](notices/Android-NOTICES.txt)은 assets/flutter_assets/NOTICES.Z를 해제한 파일입니다. 주요 의존성은 다음과 같습니다.

| 패키지 | 라이선스 |
|---|---|
| [Flutter](https://github.com/flutter/flutter/blob/master/LICENSE) | BSD-3-Clause |
| [flutter_webrtc](https://pub.dev/packages/flutter_webrtc/license) | MIT |
| [mobile_scanner](https://pub.dev/packages/mobile_scanner/license) | BSD-3-Clause |
| [flutter_secure_storage](https://pub.dev/packages/flutter_secure_storage/license) | BSD-3-Clause |
| [crypto](https://pub.dev/packages/crypto/license) | BSD-3-Clause |

각 패키지와 네이티브 구성요소의 권리는 해당 권리자에게 있습니다. 패키지 라이선스가 외부 서비스나 드라이버에 일괄 적용되지는 않습니다.

### 네이티브 구성요소와 QR 스캔

- Android의 QR 스캔에는 Google ML Kit Barcode Scanning 17.3.0이 사용됩니다. 스캔은 기기에서 처리됩니다. ML Kit는 Google에 API 성능과 사용 통계를 보내며 모델 업데이트 등을 위해 서버에 접속할 수 있습니다. [Google ML Kit 약관과 개인정보 안내](https://developers.google.com/ml-kit/terms) · [Google 개인정보처리방침](https://policies.google.com/privacy)
- 음성 연결에 사용되는 네이티브 WebRTC는 Flutter 플러그인과 별도입니다. [WebRTC 라이선스](https://webrtc.googlesource.com/src/+/refs/heads/main/LICENSE) · [특허 안내](https://webrtc.googlesource.com/src/+/refs/heads/main/PATENTS)
- Eclipse Jakarta Dependency Injection은 Apache-2.0을 따릅니다. [APK에 포함된 고지](notices/Jakarta-NOTICE.md) · [라이선스](notices/Apache.txt)

## macOS 및 Linux

Rust 수신기의 의존성 목록과 외부 라이선스 고지는 배포 파일의 THIRD-PARTY.txt에 포함되어 있습니다. Mac에서는 AirMic.app/Contents/Resources에 있습니다. QRCode for JavaScript의 MIT 고지는 QR-LICENSE.txt에 있습니다. [BlackHole](https://github.com/ExistentialAudio/BlackHole)과 Chrome, PulseAudio 및 PipeWire는 별도로 설치하며 배포 파일에 포함하지 않습니다.

## AirMic Next · 1.0.0 Alpha 8 · Windows / Android

- [Rust 및 Tauri 의존성, Android APK 라이선스 문서](https://raw.githubusercontent.com/curong/AirMic-Releases/v1.0.0-alpha.8/notices/AirMic-Next-1.0.0-alpha.1.txt)에는 Alpha 8에서 사용하는 winreg와 windows-sys도 포함됩니다. 공통 고지 파일명은 최초 배포 버전을 따릅니다.
- Android QR 인식에는 [ZXing Android Embedded 4.3.0](https://github.com/journeyapps/zxing-android-embedded/tree/v4.3.0)과 [ZXing Core](https://github.com/zxing/zxing)를 사용합니다. [Apache License 2.0](notices/Apache.txt)
- VB-CABLE은 별도로 설치합니다.

## AirMic Next 1.0.0 Alpha 1

[AirMic Next 의존성 및 라이선스 고지문](https://raw.githubusercontent.com/curong/AirMic-Releases/main/notices/AirMic-Next-1.0.0-alpha.1.txt)에는 Rust 패키지와 Tauri JavaScript 패키지의 고지 및 Android APK 내 라이선스 문서가 포함됩니다. 빌드 도구와 운영체제별 의존성이 함께 표시될 수 있습니다.

- 음성 입출력에 CPAL, 화면과 운영체제 통합에 Tauri, 전송에 rustls, QR 생성에 qrcode를 사용합니다.
- Android의 QR 인식에는 Tauri Barcode Scanner와 Google ML Kit를 사용합니다. Google로 성능 및 사용 통계가 전송될 수 있습니다. [ML Kit 약관 및 개인정보 안내](https://developers.google.com/ml-kit/terms)
- VB-CABLE과 BlackHole은 별도 설치합니다. 0.10용 Flutter 관련 안내는 기존 앱에만 해당합니다.
