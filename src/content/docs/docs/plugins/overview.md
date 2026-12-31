---
title: "플러그인 설치 및 관리"
sourceUrl: https://orca.dev/docs/plugins/overview
checkedAt: "2026-12-31T01:04:59.473Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca 플러그인을 찾고, 테마를 설치하고, Git 또는 로컬 폴더에서 플러그인을 추가하고, 권한을 검토하며, 업데이트를 관리하거나 릴리스를 롤백합니다.

플러그인은 Orca의 모양을 바꾸고, 구문 강조를 추가하고, 스프레드시트 편집기나 작업 패널 같은 도구를 작업 공간에 가져올 수 있습니다. **`Settings → Plugins`(설정 → 플러그인)**를 열어 탐색합니다. 플러그인이 꺼져 있다면 **`Turn on plugins`(플러그인 켜기)**를 선택합니다.

[![검색, 설치 필터, Orca Midnight, Nord for Orca, Orca OLED 카드가 있는 Orca의 Plugins 페이지입니다.](/orca-docs-ko/assets/mirror/7e605f3a7a71a79d3955cb764a13b2aa6fe14af099bbbdc338e7aacfd66596d2.webp)](/orca-docs-ko/assets/mirror/7e605f3a7a71a79d3955cb764a13b2aa6fe14af099bbbdc338e7aacfd66596d2.webp "Open full size")

이름으로 검색하거나 **`Themes`(테마)** 같은 카테고리를 선택합니다. 각 카드에는 게시자와 **`Install`(설치)** 버튼이 표시됩니다.[`Full size`(전체 크기)](/orca-docs-ko/assets/mirror/7e605f3a7a71a79d3955cb764a13b2aa6fe14af099bbbdc338e7aacfd66596d2.webp)

## [공식 테마 사용해 보기](/orca-docs-ko/docs/plugins/overview/#try-an-official-theme)`Copy Anchor Link`(앵커 링크 복사)

1.  **`Orca Midnight`(공식 테마)**를 검색합니다. 카드를 선택해 테마 미리 보기와 플러그인이 추가하는 항목을 확인합니다.
2.  게시자가 **stablyai**이고 플러그인이 공식인지 확인합니다. **`Install`(설치)**을 선택합니다.
3.  **[`Settings → Appearance`(설정 → 모양)](/orca-docs-ko/docs/settings/#appearance)**를 열고 앱 테마 선택기에서 **`Orca Midnight`(공식 테마)**를 선택합니다. 언제든 여기에서 이전 테마로 다시 전환할 수 있습니다.

다른 플러그인은 플러그인 페이지에서 사용할 위치를 확인합니다. 구문 플러그인은 일치하는 파일을 열면 적용됩니다. 패널 플러그인은 사이드바에 새 보기를 추가합니다.

## [Git URL 또는 폴더에서 설치](/orca-docs-ko/docs/plugins/overview/#install-from-a-git-url-or-folder)`Copy Anchor Link`(앵커 링크 복사)

저장소를 전달받았다면 루트에 어떤 파일이 있는지 확인합니다. 단일 플러그인에는 `orca-plugin.json`이 있습니다. `orca-catalog.json`이 있는 저장소에는 [카탈로그로 탐색](/orca-docs-ko/docs/plugins/catalogs/)할 수 있는 플러그인이 나열됩니다.

### [Git에서 설치](/orca-docs-ko/docs/plugins/overview/#from-git)`Copy Anchor Link`(앵커 링크 복사)

1.  **`Add plugin → From a Git URL…`(플러그인 추가 → Git URL에서…)**를 선택합니다.
2.  릴리스 또는 태그 URL을 붙여 넣어 해당 버전을 설치합니다. 저장소 URL 뒤에 `#`과 태그(예: `#v0.1.0`) 또는 40자 전체 커밋 SHA를 붙여 넣을 수도 있습니다. 저장소 URL만 입력하면 최신 버전 태그를 선택하며, 버전 태그가 없으면 기본 브랜치를 사용합니다.
3.  **`Continue`(확인)**을 선택하고 확인된 버전과 커밋을 점검한 다음 **`Install`(설치)**을 선택합니다. 액세스 요청을 검토하고 **`Installed`(설치됨)**에서 플러그인 스위치를 확인합니다.

[![Git URL 탭을 선택하고 #v0.1.0으로 끝나는 저장소가 입력된 플러그인 설치 대화상자입니다.](/orca-docs-ko/assets/mirror/7cab5a1ff16584ac1badb1acc1eb4026170b76c6d1324b0c9ab8fa3f378d8a3a.webp)](/orca-docs-ko/assets/mirror/7cab5a1ff16584ac1badb1acc1eb4026170b76c6d1324b0c9ab8fa3f378d8a3a.webp "Open full size")

예시 URL을 플러그인의 저장소와 태그로 바꿉니다.[`Full size`(전체 크기)](/orca-docs-ko/assets/mirror/7cab5a1ff16584ac1badb1acc1eb4026170b76c6d1324b0c9ab8fa3f378d8a3a.webp)

### [폴더에서 설치](/orca-docs-ko/docs/plugins/overview/#from-a-folder)`Copy Anchor Link`(앵커 링크 복사)

**`Add plugin → From a folder…`(플러그인 추가 → 폴더에서…)**를 선택하고 `orca-plugin.json`이 있는 디렉터리 경로를 입력한 다음 **`Install`(설치)**을 선택합니다. 여러 플러그인이 있는 저장소라면 개별 플러그인 폴더를 입력합니다.

플러그인을 편집 중이라면 **`⋯ → Development folders…`(더 보기 → 개발 폴더…)**를 사용해 작업 복사본을 로드합니다. 시작 프로젝트는 [플러그인 및 카탈로그 빌드](/orca-docs-ko/docs/plugins/publish/)를 참조합니다.

## [플러그인 액세스 검토](/orca-docs-ko/docs/plugins/overview/#review-plugin-access)`Copy Anchor Link`(앵커 링크 복사)

특히 커뮤니티 플러그인은 설치하기 전에 소스와 게시자를 확인합니다. [플러그인 디렉터리](https://orca.dev/plugins)의 링크는 Orca에서 플러그인 페이지를 엽니다. 설치 여부는 사용자가 직접 선택합니다.

| 플러그인 유형 | 확인할 사항 |
| --- | --- |
| 테마, 아이콘, 구문, 번역 | 데이터를 제공하며 플러그인 코드는 실행하지 않습니다. |
| 명령 및 단축키 | 실행하는 작업과 연결하는 키를 검토합니다. |
| 샌드박스 패널 및 편집기 | 포함된 인터페이스에서 사용할 수 있는 Orca 기능을 확인합니다. |
| 워커 | 워커는 사용자 컴퓨터에 대한 전체 액세스 권한으로 Node.js 코드를 실행합니다. 게시자와 소스를 신뢰하는 경우에만 승인합니다. |

## [설치된 플러그인 관리](/orca-docs-ko/docs/plugins/overview/#manage-installed-plugins)`Copy Anchor Link`(앵커 링크 복사)

**`Installed`(설치됨)**를 열고 카드의 스위치를 사용하면 플러그인을 제거하지 않고 비활성화할 수 있습니다. 제거하려면 카드의 **`⋯`(더 보기)** 메뉴를 열고 **`Remove…`(제거…)**를 선택합니다. 최근 업데이트로 문제가 발생했다면 이전 버전을 사용할 수 있을 때 **`Roll back to…`(다음 버전으로 롤백…)**를 선택합니다.

Plugins 페이지의 **`⋯`(더 보기)** 메뉴에 있는 **`Update plugins automatically`(플러그인 자동 업데이트)**는 기본적으로 켜져 있습니다. 활성화된 카탈로그 플러그인은 이미 승인한 액세스 권한으로 새 코드를 받을 수 있습니다. 각 업데이트를 직접 검토하려면 이 기능을 끕니다.

**`Updates`(업데이트)**를 열어 사용 가능한 버전을 확인합니다. 수동으로 업데이트하려면 **`Update`(업데이트)**와 버전 번호를 차례로 선택합니다. 자동 검사에서 새 액세스 권한이 발견되면 버튼에 **`Review update`(업데이트 검토)**가 표시됩니다. 변경을 승인하기 전까지는 현재 버전이 계속 실행됩니다.
