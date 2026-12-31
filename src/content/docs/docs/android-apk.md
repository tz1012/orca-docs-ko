---
title: "Android에 Orca 모바일 설치"
sourceUrl: https://orca.dev/docs/android-apk
checkedAt: "2026-12-31T01:04:59.473Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Google Play 또는 직접 다운로드한 APK로 Android에 Orca Mobile을 설치하고, 설치가 차단될 때의 문제를 해결합니다.

Orca Mobile은 [Google Play](https://play.google.com/store/apps/details?id=dev.orca.app)에서 가장 간편하게 설치하고 업데이트할 수 있습니다. Google Play를 사용할 수 없는 경우 등에는 이 가이드에 따라 APK를 직접 설치합니다.

## [Orca Mobile 설치](/orca-docs-ko/docs/android-apk/#install-orca-mobile)`Copy Anchor Link`(앵커 링크 복사)

1.  Chrome이나 다른 정식 브라우저에서 [Android APK 다운로드](https://orca.dev/download/android)를 엽니다. [Orca 다운로드 페이지](https://orca.dev/download)에서도 찾을 수 있습니다.
2.  다운로드가 끝나면 브라우저의 **`Downloads`(다운로드)** 또는 기기의 **`Files → Downloads`(파일 → 다운로드)**를 열고 `app-release.apk`를 탭합니다.
3.  Android의 설치 안내를 따릅니다. 요청이 표시되면 해당 브라우저나 Files 앱에만 출처를 알 수 없는 앱 설치를 허용하고, Orca 설치가 끝난 뒤에는 이 권한을 다시 끕니다.

## [문제 해결](/orca-docs-ko/docs/android-apk/#troubleshooting)`Copy Anchor Link`(앵커 링크 복사)

### [다운로드가 시작되지 않거나 완료되지 않음](/orca-docs-ko/docs/android-apk/#the-download-never-starts-or-never-finishes)`Copy Anchor Link`(앵커 링크 복사)

1.  링크가 Discord, GitHub 또는 다른 앱 안에서 열렸다면 **`Open in browser`(브라우저에서 열기)** / **`Open in Chrome`(Chrome에서 열기)**를 선택하거나 링크를 복사해 전체 기능 브라우저에서 엽니다.
2.  [Android 다운로드](https://orca.dev/download/started?platform=android)를 다시 시작하고 완료될 때까지 기다립니다.

### [Samsung Galaxy: `Auto Blocker`(자동 차단 기능)](/orca-docs-ko/docs/android-apk/#samsung-galaxy-auto-blocker)`Copy Anchor Link`(앵커 링크 복사)

Samsung Galaxy에서 **`Auto Blocker`(자동 차단 기능)**가 설치를 차단했다는 메시지가 표시되면 **`Settings → Security and privacy → Auto Blocker`(설정 → 보안 및 개인정보 보호 → 자동 차단 기능)**를 열어 일시적으로 끄고 Orca를 설치한 다음 다시 켭니다. Play Protect는 비활성화하지 않습니다.
