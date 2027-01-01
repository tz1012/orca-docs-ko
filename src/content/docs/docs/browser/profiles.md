---
title: "브라우저 사용 프로필"
sourceUrl: https://orca.dev/docs/browser/profiles
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca의 내장 브라우저를 격리된 프로필, Chrome·Edge·Vivaldi에서 가져온 쿠키, 브라우저 ID 제어, USB 패스키와 함께 실행합니다.

브라우저 사용 프로필을 사용하면 로그인한 사용자나 특정 쿠키 저장소처럼 지정된 ID로 Orca 브라우저를 실행할 수 있습니다. 에이전트가 로그인하거나 세션별 버그를 재현하거나 여러 사용자를 에뮬레이션해야 할 때 유용합니다.

## [프로필 만들기](/orca-docs-ko/docs/browser/profiles/#create-a-profile) `Copy Anchor Link`(앵커 링크 복사)

1.  [`Settings → Browser & computer use → Session & cookies`(설정 → 브라우저 및 컴퓨터 사용 → 세션 및 쿠키)](/orca-docs-ko/docs/settings/)을 엽니다.
2.  `Add profile`(프로필 추가)을 클릭하고 이름을 지정합니다.
3.  선택 사항으로 쿠키와 뷰포트 크기를 미리 설정합니다.

## [브라우저 ID](/orca-docs-ko/docs/browser/profiles/#browser-identity) `Copy Anchor Link`(앵커 링크 복사)

문서와 웹 워커가 일관된 하나의 ID를 표시해야 하므로 브라우저 사용자 에이전트는 앱 전체에 적용되는 설정입니다. `Settings → Browser & computer use → Browser identity`(설정 → 브라우저 및 컴퓨터 사용 → 브라우저 ID)를 열어 정리된 ID와 Electron 기본 ID 중 하나를 선택합니다. 변경 사항은 Orca을 다시 시작한 뒤 적용됩니다.

**`Native`(네이티브)**가 기본값입니다. Electron의 신원에서 Orca 토큰을 제거한 상태로 유지하며, Cloudflare 보안 검사와 Google 로그인 및 WhatsApp Web이 이를 허용합니다. 일부 사이트는 Electron을 차단하므로 Orca는 예외를 적용합니다. Microsoft Teams에는 Electron 토큰을 제거한 사용자 에이전트를 보내며, 모바일 기기 프리셋을 사용하지 않는 Chase, Coupang, Danawa, SSG 및 Xfinity 탭에도 정리된 신원을 보냅니다.

`Cleaned`(정리됨)는 사용자 에이전트에서 Orca과 Electron 토큰을 제거하여 Chrome 형태의 ID만 남깁니다. 내장 브라우저가 Chrome과 동일해지는 것은 아니며, 이 모드에서는 Cloudflare의 전체 페이지 보안 검사가 반복될 수 있습니다. Google 로그인 호스트에는 계속 Electron 자체 ID가 표시됩니다. Google은 Chrome이나 다른 브라우저라고 주장하는 브라우저의 로그인을 거부하기 때문입니다. 이전에 모드를 선택했다면 Orca이 해당 선택을 유지합니다.

## [쿠키 가져오기 및 Google 로그인](/orca-docs-ko/docs/browser/profiles/#cookie-import-and-google-sign-in) `Copy Anchor Link`(앵커 링크 복사)

`Settings`(설정) 또는 브라우저 도구 모음에서 Chrome, Edge, Vivaldi 또는 쿠키 파일의 쿠키를 프로필로 가져옵니다. Orca은 가져오기에 포함된 도메인의 기존 쿠키만 교체하므로 같은 프로필에 있는 관련 없는 사이트의 로그인은 유지됩니다. 기기에 귀속된 일부 Google 쿠키는 제외됩니다. Google 로그인이 이전되지 않으면 쿠키를 가져온 호스트와 프로필의 Orca에서 직접 로그인합니다.

가져온 쿠키는 사이트 서버에 별도 로그인을 만드는 대신 원본 브라우저의 기존 세션 토큰을 복사합니다. 두 브라우저가 같은 서버 세션을 보유하므로 Chrome이나 다른 원본 브라우저에서 다시 로그인하거나 로그아웃하면 Orca로 가져온 세션도 무효화될 수 있습니다. 에이전트나 무인 자동화에 독립 세션을 유지하려면 격리된 프로필을 만들고 Orca 안에서 직접 로그인한 뒤 해당 프로필을 호스트 기본값으로 설정합니다.

브라우저에서 가져올 때 모든 사이트, 현재 사이트 또는 선택한 사이트를 고릅니다. 로그인 페이지에서 Orca가 다른 브라우저의 더 최신 로그인을 해당 사이트로 가져오도록 제안할 수 있습니다. 수락하면 해당 사이트를 가져오고 페이지를 다시 불러옵니다. 이전에 가져온 사이트는 **`Settings → Browser & computer use → Session & cookies`(설정 → 브라우저 및 컴퓨터 사용 → 세션 및 쿠키)** 또는 페이지의 **`⋯`** 메뉴에서 새로 고칩니다. 지원되는 Linux 데스크톱에서도 Chrome, Brave 및 Vivaldi 쿠키 가져오기를 사용할 수 있습니다.

Google 로그인이 이전 계정에서 멈춘 경우 **`Settings → Browser & computer use → Session & cookies`(설정 → 브라우저 및 컴퓨터 사용 → 세션 및 쿠키)**를 열고 호스트와 활성 프로필을 선택한 다음 **`Clear Google cookies…`(해당 항목 쿠키 지우기…)**를 선택합니다. 확인하면 해당 프로필에서 Google에서 로그아웃되며 다른 사이트의 쿠키는 유지됩니다. 오래된 원격 호스트에서는 이 작업을 지원하지 않을 수 있습니다.

**`Clear cookies…`(쿠키 지우기…)**는 확인 후 **`Settings → Browser & computer use → Session & cookies`(설정 → 브라우저 및 컴퓨터 사용 → 세션 및 쿠키)**에서 선택한 호스트의 활성 프로필에 있는 모든 쿠키를 제거하여 해당 프로필의 모든 사이트에서 로그아웃합니다. 페어링된 Orca 서버에서는 이 컴퓨터가 페이지에 사용하는 저장소와 스트리밍 페이지가 사용하는 서버 자체 저장소를 모두 지웁니다. SSH 호스트에서는 이 컴퓨터가 해당 호스트의 페이지용으로 보관하는 저장소를 지웁니다. 다른 프로필과 호스트의 쿠키는 유지됩니다.

Windows에서 Orca는 플랫폼 패스키, 보안 키 및 휴대전화 QR 패스키에 Windows Hello를 사용합니다. macOS와 Linux에서는 운영 체제 패스키(Touch ID 및 iCloud Keychain)를 Orca 브라우저에서 직접 사용할 수 없습니다. 페이지가 이를 기다리면 Orca가 배너를 표시하므로 취소하고 다른 로그인 방법으로 돌아가거나 기본 브라우저에서 페이지를 열 수 있습니다. 외부 USB FIDO 보안 키는 직접 사용할 수 있으며, 키에 검색 가능한 계정이 여러 개 있으면 Orca가 로그인을 조용히 취소하지 않고 계정 선택기를 엽니다. 설정에서 확장 프로그램을 활성화한 뒤에는 1Password나 Bitwarden 같은 비밀번호 관리자 확장 프로그램의 패스키도 사용할 수 있습니다.

## [프로필 사용](/orca-docs-ko/docs/browser/profiles/#use-a-profile) `Copy Anchor Link`(앵커 링크 복사)

브라우저 도구 모음에서 프로필을 선택합니다. 해당 창의 모든 탭은 전환할 때까지 이를 사용합니다. 에이전트 기반 브라우저 명령은 활성 프로필을 상속합니다.

데스크톱, 헤드리스 `orca serve`, 에이전트 명령에서 여는 새 탭의 기본 프로필을 설정하려면 **`Settings → Browser & computer use → Session & cookies`(설정 → 브라우저 및 컴퓨터 사용 → 세션 및 쿠키)**에서 프로필을 선택하거나 `orca browser tab profile create --label "Agent" --scope isolated`에 이어 `orca browser tab profile set-default --profile <profile-id>`을 실행합니다. `orca browser tab profile list`로 활성 기본 프로필(`*` 표시)을 확인하고, `orca browser tab profile use-default --page <id>`으로 기존 탭을 구성된 기본 프로필로 전환하며, `orca browser tab profile set-default --profile default`로 `Default`로 재설정합니다. 활성 기본 프로필을 삭제하면 기본값이 `default`로 재설정됩니다.

프로젝트 설정에서 **`Browser profile`(브라우저 프로필)**을 선택해 해당 프로젝트의 새 탭에 사용할 프로필을 지정합니다. 프로젝트의 선택은 앱 전체의 프로필 범위 및 호스트 기본값보다 우선하며, 명시적으로 지정한 `orca browser tab create --profile`은 모두보다 우선합니다. **`Browser setting (…)`(브라우저 설정)**을 선택하면 앱 전체 범위의 설정을 다시 상속합니다. 휴대전화에서 만들거나 헤드리스 `orca serve`로 만든 탭에는 프로젝트 선택 사항이 적용되지 않습니다.

## [격리](/orca-docs-ko/docs/browser/profiles/#isolation) `Copy Anchor Link`(앵커 링크 복사)

각 프로필에는 쿠키, 로컬 저장소, 캐시 등 자체 저장소 파티션이 있습니다. 프로필은 서로 유출되지 않습니다.
