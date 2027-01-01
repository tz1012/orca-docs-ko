---
title: "작업트리별 브라우저"
sourceUrl: https://orca.dev/docs/browser/overview
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

모든 Orca 작업 트리에는 범위가 지정된 탭, devtools, 프로필, 확장 프로그램, 비밀번호 관리자, 에이전트 자동화를 갖춘 실제 Chromium 브라우저가 포함됩니다.

모든 Orca 작업 트리에는 자체 브라우저가 있습니다. 주소 표시줄, 기록, devtools를 갖춘 실제 Chromium 창이 창 안에 포함됩니다. 탭은 작업 트리 범위로 한정되므로 개발 중인 앱이 다른 작업을 방해하지 않습니다.

![주소 표시줄 및 탭 표시줄이 있는 작업 트리별 브라우저 창](/orca-docs-ko/assets/mirror/36dcb51e0890d3cb943cac69aa607cb85e131537f862a8e5530c44dd1776e7af.jpg)

주소 표시줄과 탭 표시줄이 있는 작업 트리별 브라우저 창

## [컨트롤](/orca-docs-ko/docs/browser/overview/#controls)`Copy Anchor Link`(앵커 링크 복사)

-   주소 기록과 퍼지 URL 자동 완성을 지원하는 주소 표시줄입니다. URL이 아닌 텍스트는 [`Default search engine`(기본 검색 엔진)](/orca-docs-ko/docs/settings/)으로 검색하며 [새 탭 통합검색창](/orca-docs-ko/docs/model/quick-open/#new-tab-omnibox)에서 사용하는 엔진과 동일합니다. **`+`** 입력란에서 검색어 앞에 `?`을 입력하면 강제로 검색할 수 있습니다. 다른 브라우저와 마찬가지로 단어를 두 번 클릭하면 선택됩니다.
-   뒤로 / 앞으로 / 새로고침 / 중지 기능을 제공합니다. 새로고침 컨트롤에 마우스를 올리면 일반 새로고침 단축키가 표시됩니다. 우클릭(또는 길게 누르기)하면 **`Reload`(새로고침)**와 **`Hard Reload`(강력 새로고침)** 및 각 단축키가 표시됩니다. 강력 새로고침은 로컬 프런트엔드 에셋을 반복 수정할 때 캐시를 우회합니다.
-   `Cmd-F` — 페이지 내 검색.
-   **`⋯ → Open browser devtools`(더 보기 → 브라우저 개발자 도구 열기)**를 열어 현재 페이지를 검사합니다. 도구를 창의 한쪽에 도킹하거나 크기를 조정할 수 있으며, 페이지에 더 많은 공간이 필요하면 별도 창으로 분리할 수 있습니다.
-   소리를 재생하는 탭에는 스피커 표시가 나타납니다. 선택하면 해당 탭의 음소거를 설정하거나 해제합니다. 링크에 마우스를 올리거나 포커스를 두면 Orca가 페이지 하단에 링크 대상을 표시합니다.
-   **`Annotate, grab or draw`(주석 달기, 요소 가져오기 또는 그리기)** 및 화살표 메뉴에서 페이지 요소에 주석을 달거나 가져오거나 스크린샷에 그림을 그립니다. **`⋯`(더 보기)** 메뉴에는 확대/축소, **`Fit to Width`(너비에 맞추기)**, 뷰포트 크기, 프로필 및 확장 프로그램 등 브라우저 동작이 있습니다. **`Fit to Width`(너비에 맞추기)**는 현재 사이트 콘텐츠의 크기를 창에 맞춰 조정하고 해당 사이트 및 브라우저 프로필에 설정을 저장합니다. 다시 전환하거나 주소 표시줄의 칩을 선택해 해제할 수 있습니다. 기본값과 다른 확대/축소 비율 및 뷰포트 크기는 주소 입력란에 표시되며 칩을 선택해 초기화할 수 있습니다. [Design Mode](/orca-docs-ko/docs/browser/design-mode/)를 참조합니다.
-   로컬 `file://` 링크를 새 탭 메뉴에 붙여넣어 Orca 브라우저에서 파일 또는 폴더를 엽니다.
-   `Cmd-T` — 현재 워크트리 범위의 새 탭. macOS에서 `Cmd-Option-B`은 오른쪽으로 분할된 창에 브라우저 탭을 엽니다. [`Settings → Keyboard shortcuts`(설정 → 단축키)](/orca-docs-ko/docs/settings/#shortcuts)에서 이 단축키를 변경할 수 있습니다.
-   `Cmd-Shift-T` — 마지막으로 닫은 탭 다시 열기.
-   링크와 `window.open`은 Chrome의 라우팅 방식을 따릅니다. 페이지의 링크 또는 스크립트를 통해 Chrome에서 새 탭을 열게 되는 경우, 사용할 수 있는 브라우저 창이 있으면 해당 링크나 스크립트를 연 탭의 브라우저 프로필을 사용해 표시 중인 브라우저 창에서 새 Orca 탭을 엽니다. 이름이 지정된 팝업이나 OAuth 형식의 팝업은 별도의 창에서 열릴 수도 있습니다.
-   새 탭은 활성 상태가 아니어도 백그라운드에서 로드되므로 전환 시 URL, 제목 및 탐색 상태가 준비되어 있습니다. 복원된 비활성 탭은 필요할 때 로드될 수 있습니다.
-   HTML 미리보기에는 주소 표시줄에 문서 경로가 표시됩니다. 웹 URL을 입력하면 미리보기를 현재 탭의 브라우저 탭으로 전환하고, 브라우저 탭에 워크스페이스의 HTML 경로를 입력하면 다시 미리보기로 전환합니다. 중간 탐색 기록이 없는 경우 **`Back`(뒤로)**으로 전환 이전 상태로 돌아갑니다.

페이지에 포커스가 있어도 Orca 단축키, 분할 포커스 및 마우스 back/forward 버튼은 계속 작동합니다. 터미널이나 채팅에서 연 링크는 링크를 제공한 창 옆에 열립니다. 에이전트가 브라우저를 사용하면 해당 커서와 활동 배지가 페이지에 표시되며, 탭에도 내부 발광 효과와 사이트 아이콘 위에 큰 커서가 표시됩니다. 채팅에서 브라우저 링크를 선택하면 그 페이지로 이동합니다.

## [작업 트리 범위 지정](/orca-docs-ko/docs/browser/overview/#worktree-scoping)`Copy Anchor Link`(앵커 링크 복사)

탭은 작업 트리별로 필터링됩니다. 작업 트리를 전환하면 해당 작업 트리의 브라우저 탭과 스크롤 위치가 복원됩니다.

![세션이 유지되는 작업 트리별 브라우저 탭 — 클릭 한 번으로 Chrome, Edge 또는 Vivaldi의 쿠키를 가져옵니다. Google 로그인은 가져오지 않으며, Google 로그인은 Orca에서 직접 진행합니다.](/orca-docs-ko/assets/mirror/46a59e38451d06e4b06df457f9f4f2449cbd1b46ad06906c7073f414e463be28.jpg)

세션이 유지되는 작업 트리별 브라우저 탭 — 클릭 한 번으로 Chrome, Edge 또는 Vivaldi의 쿠키를 가져옵니다. Google 로그인은 가져오지 않으며, Google 로그인은 Orca에서 직접 진행합니다.

## [Memory Saver](/orca-docs-ko/docs/browser/overview/#memory-saver)`Copy Anchor Link`(앵커 링크 복사)

Memory Saver는 기본적으로 화면에서 벗어난 지 4시간이 지난 대상 브라우저 페이지를 해제합니다. 탭은 열린 상태로 유지되며 다시 돌아오면 새로고침됩니다. 제목, 기록, 쿠키, 저장된 사이트 데이터는 유지되지만 스크롤 위치와 페이지 내 상태는 초기화될 수 있습니다. 저장하지 않은 편집 내용이 있거나 편집 내용을 안전하게 판단할 수 없는 데스크톱 페이지는 계속 로드된 상태로 유지됩니다. **`Settings → Browser & computer use → Memory Saver`(설정 → 브라우저 및 컴퓨터 사용 → 메모리 절약)**에서 유휴 간격을 변경하거나 Memory Saver를 끕니다. 업데이트된 `orca serve` 호스트의 대상 탭과 페어링된 서버에서 숨겨진 **`This device`(이 기기)** 탭에도 적용되며, 에이전트가 필요로 할 때 해당 탭도 다시 로드됩니다.

## [원격 작업 공간](/orca-docs-ko/docs/browser/overview/#remote-workspaces)`Copy Anchor Link`(앵커 링크 복사)

페어링된 [Remote Orca Server(원격 Orca 서버)](/orca-docs-ko/docs/remote-servers/)의 작업 공간에서는 기본적으로 새 브라우저 페이지가 이 데스크톱에서 렌더링되지만 HTTP(S), WebSocket, DNS 및 루프백 트래픽은 계속 원격 호스트를 통과합니다. 페이지의 네트워크 정체성은 바뀌지 않으며 입력, 선택 및 팝업은 이 기기의 네이티브 동작을 유지합니다. 브라우저 툴바의 호스트 표시기에 트래픽이 전달되는 위치가 표시됩니다.

[`Settings → Browser & computer use → Remote server workspaces`(설정 → 브라우저 및 컴퓨터 사용 → 원격 서버 워크스페이스)](/orca-docs-ko/docs/settings/)에서 **`This device`(이 기기)** 또는 **`Server (streamed)`(서버 스트리밍)**를 선택합니다. 선택 사항은 새 페이지에만 적용되며 이미 열린 페이지는 이동하지 않습니다. 로컬 렌더링되는 원격 페이지를 시작할 수 없으면 **`Open on server`(서버에서 열기)**로 마지막 주소를 서버에서 호스팅하는 새 페이지를 엽니다(로그인 또는 양식 상태는 다를 수 있습니다).

SSH 작업 공간에서는 **`SSH workspaces`(SSH 작업 공간)**가 브라우저 트래픽과 DNS를 작업 공간의 SSH 호스트로 보낼지, 이 기기로 보낼지 제어합니다. 클라이언트에서 호스팅되는 원격 페이지의 다운로드는 원격 작업 공간 호스트에 유지되며, 업로드는 페이지에 전달되기 전 그곳에 임시 저장됩니다.

## [링크 라우팅](/orca-docs-ko/docs/browser/overview/#link-routing)`Copy Anchor Link`(앵커 링크 복사)

[`Settings`(설정) → `Browser & computer use`(브라우저 및 컴퓨터 사용) → `Link routing`(링크 라우팅)](/orca-docs-ko/docs/settings/)에서 터미널, Markdown 및 편집기의 http(s) 링크를 Orca의 작업 트리별 브라우저로 열지 시스템 브라우저로 열지 선택합니다.

**`Settings → Browser & computer use → Link routing`(설정 → 브라우저 및 컴퓨터 사용 → 링크 라우팅)**의 **`Open links as`(링크 열기 방식)**에서 링크를 원본 패널 옆에 분할 창으로 열지, 해당 패널 안의 탭으로 열지 선택합니다.

**`Split`(분할)**을 선택하면 Orca에서 연 링크는 먼저 같은 작업 공간, 실행 호스트, 브라우저 프로필에서 정확히 같은 대상의 기존 페이지를 재사용합니다. 그렇지 않으면 이미 브라우저를 표시 중인 창에 새 탭으로 엽니다. 여러 브라우저 창이 보이면 포커스된 창, 가장 최근에 사용한 창 순으로 선택합니다. 다른 탭 뒤에 숨겨진 브라우저 탭은 새 페이지를 받지 않습니다. 보이는 브라우저가 없으면 원본 창의 내용을 계속 보이게 유지하면서 옆에 새 분할을 엽니다. 명시적인 **`Open in new tab`(새 탭에서 열기)** 작업은 요청한 창을 사용합니다.

하위 **`Hold Shift to open in your web browser`(Shift를 누른 채 웹 브라우저에서 열기)** 스위치(링크가 시스템 브라우저에서 열리는 경우 **`Hold Shift to open in Orca`(Shift를 누른 채 열기)**)를 사용하면 플랫폼별 보조 키(macOS에서는 `⇧⌘-click`, Windows/Linux에서는 `Shift+Ctrl+click`)로 클릭 한 번에 해당 기본 동작을 반대로 적용할 수 있습니다.

-   링크가 **Orca**에서 열리도록 설정된 경우 수정 키를 사용하면 해당 링크 하나를 시스템 브라우저로 보냅니다.
-   링크가 **시스템 브라우저**에서 열리도록 설정된 경우 토글을 켜면 수정 키를 사용한 링크 하나가 Orca의 내장 브라우저에서 대신 열립니다. 일반 클릭은 계속 시스템 브라우저에서 열립니다.

기능이 확인된 페어링 런타임은 터미널 링크에도 같은 Orca/system-browser 선택지를 제공할 수 있습니다. 이전 런타임에서 연 링크는 계속 시스템 브라우저에서만 열립니다. 라우팅된 호스트의 SSH 링크도 링크 라우팅을 따릅니다. 호스트의 SSH 브라우징을 **`This device`(이 기기)**로 설정하면 해당 링크는 이 기기에서만 탐색하는 Orca 탭으로 열리고 링크는 Orca에서 열립니다. 그렇지 않으면 계속 시스템 브라우저에서만 열립니다. [터미널 → 링크 작업](/orca-docs-ko/docs/terminal/#link-actions)을 참조합니다.

## [비밀번호 관리자](/orca-docs-ko/docs/browser/overview/#password-manager)`Copy Anchor Link`(앵커 링크 복사)

**`Settings → Browser & computer use → Passwords`(설정 → 브라우저 및 컴퓨터 사용 → 비밀번호)**에서 암호 관리자를 활성화하면 Orca 브라우저에 로그인 정보를 저장하고 채울 수 있습니다. 로그인 후 주소 표시줄의 비밀번호 저장 안내를 통해 로그인 정보를 저장할 수 있으며 로그인 필드에서 저장된 정보를 선택해 채웁니다. 브라우저 설정에서 **`Passwords`(비밀번호)**를 열어 로그인 정보를 편집하거나 Chrome, 기타 지원 브라우저 또는 CSV 파일에서 비밀번호를 가져옵니다.

각 브라우저 프로필에는 운영체제의 보안 저장소를 사용해 암호화한 자체 보관소가 있습니다. 보안 저장소를 사용할 수 없으면 보관소도 사용할 수 없습니다. 데스크톱 브라우저의 로컬 및 SSH 작업 공간 페이지에서 작동하지만, 스트리밍되는 페어링 서버 페이지와 웹 클라이언트에는 보관소가 없습니다. [브라우저 프로필](/orca-docs-ko/docs/browser/profiles/)을 참조합니다.

## [Chrome 확장 프로그램](/orca-docs-ko/docs/browser/overview/#chrome-extensions)`Copy Anchor Link`(앵커 링크 복사)

확장 프로그램을 설치하려면 **`Settings → Browser & computer use → Extensions`(설정 → 브라우저 및 컴퓨터 사용 → 확장 프로그램)**를 켠 상태에서 Orca 브라우저 탭에 Chrome Web Store를 열고 **`Add to Orca`(Chrome에 추가)**를 선택합니다. 확장 프로그램은 데스크톱 프로필을 사용하는 SSH 작업공간 탭에서도 실행되며, 페어링된 서버의 Default 프로필과 데스크톱 Default 프로필의 확장 프로그램을 사용하는 **`This device`(이 장치)** 탭에서도 실행됩니다. 다른 페어링 서버 프로필 및 **`Server (streamed)`(서버에서 스트리밍)** 페이지에서는 해당 확장 프로그램이 실행되지 않습니다. 광고 차단기는 설치할 수 있지만 아직 광고를 차단하지 못하며 Tampermonkey 등 일부 확장 프로그램은 작동하지 않습니다.

로컬 작업 공간에서 사이드 패널을 사용하는 확장 프로그램은 페이지 옆에 크기 조절 가능한 패널을 열 수 있습니다. SSH 또는 **`This device`(이 기기)** 탭에서는 사이드 패널을 사용할 수 없습니다. 확장 프로그램의 도구 모음 버튼을 선택해 패널을 엽니다. 확장 프로그램 팝업은 **`Paste`(붙여넣기)**, **`Copy`(복사)**, **`Select All`(모두 선택)**도 지원합니다.

## [다운로드](/orca-docs-ko/docs/browser/overview/#downloads)`Copy Anchor Link`(앵커 링크 복사)

브라우저 다운로드는 활성 상태이거나 최근 완료된 동안 도구 모음 아래 선반에 표시되며, 진행 중인 다운로드 취소, 완료된 파일 열기, 해당 폴더에 표시 또는 행 닫기 등의 작업이 포함됩니다.

## [아티팩트로 공유](/orca-docs-ko/docs/browser/overview/#share-as-artifact)`Copy Anchor Link`(앵커 링크 복사)

작업 트리 브라우저에서 연 로컬 HTML 파일은 주소 필드의 **`Share as artifact`(아티팩트로 공유)**를 사용하여 로그인한 Orca 계정을 통해 공개 보기 링크를 만들 수 있습니다. Markdown과 동일한 게시 허용 설정 및 관리 화면을 사용합니다. 공유 콘텐츠는 파일당 **10 MiB**로 제한됩니다. 상대 경로 HTML 자산은 업로드되지 않으므로 자체 완결형 파일을 공유하거나 절대 자산 URL을 사용합니다. [`Settings → Sharing → Artifacts`(설정 → 공유 → 아티팩트)](/orca-docs-ko/docs/settings/#artifacts) 및 [`CLI reference → Artifacts`(CLI 참조 → 아티팩트)](/orca-docs-ko/docs/cli/reference/#artifacts)를 참조합니다.

## [뷰포트 크기 에뮬레이션](/orca-docs-ko/docs/browser/overview/#viewport-size-emulation)`Copy Anchor Link`(앵커 링크 복사)

전체 창의 크기를 조정하지 않고도 반응형 레이아웃을 테스트하려면 브라우저 탭에서 사용자 정의 뷰포트 크기를 설정하세요. Orca은 내부적으로 Chrome DevTools 프로토콜 장치 에뮬레이션을 사용하므로 페이지에서는 `window.innerWidth` 및 미디어 쿼리에서 에뮬레이트된 크기를 볼 수 있습니다.

## [자동화](/orca-docs-ko/docs/browser/overview/#automation)`Copy Anchor Link`(앵커 링크 복사)

에이전트는 [Orca CLI](/orca-docs-ko/docs/cli/overview/)를 통해 브라우저를 스크립트로 제어할 수도 있습니다. 예를 들어 `orca browser snapshot`, `orca browser click`, `orca browser fill` 등을 사용합니다. 사용자가 직접 조작하는 브라우저와 동일한 탭을 제어합니다.

![CLI를 통해 Orca의 내장 브라우저를 구동하는 에이전트 - 동일한 탭, 동일한 세션](/orca-docs-ko/assets/mirror/26b9f203f989c417b6700e740565a9257f17c14a3a3dfad7340e040e837101e7.jpg)

CLI를 통해 Orca의 내장 브라우저를 구동하는 에이전트 — 동일한 탭, 동일한 세션

## [다음 단계](/orca-docs-ko/docs/browser/overview/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [Design Mode](/orca-docs-ko/docs/browser/design-mode/) — 브라우저를 포인터-코드 피드백 루프로 전환합니다.
-   [브라우저 사용 프로필](/orca-docs-ko/docs/browser/profiles/) — 특정 로그인, 쿠키 저장소 또는 브라우저 ID로 브라우저를 실행합니다.
