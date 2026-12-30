---
title: "사용자 지정 카탈로그 추가"
sourceUrl: https://orca.dev/docs/plugins/catalogs
checkedAt: "2026-12-30T01:03:35.465Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca을 공개 또는 비공개 Git 카탈로그에 연결하고, 팀 플러그인을 찾고, 누락된 목록 문제를 해결하며, 중앙에서 관리하는 엔터프라이즈 카탈로그를 알아봅니다.

카탈로그는 루트에 `orca-catalog.json` 파일이 있는 Git 저장소입니다. Orca에 사용할 수 있는 플러그인과 설치할 버전을 알려 줍니다. 카탈로그를 추가하면 해당 플러그인을 탐색하고 원하는 항목을 선택할 수 있습니다.

처음부터 시작한다면 [첫 플러그인으로 카탈로그 만들기](/orca-docs-ko/docs/plugins/publish/)를 참조합니다. 이미 카탈로그 URL이 있다면 팀에서 사용하는 Git ref도 필요하며, 일반적으로 `main`을 사용합니다.

## [카탈로그 연결](/orca-docs-ko/docs/plugins/catalogs/#connect-a-catalog)`Copy Anchor Link`(앵커 링크 복사)

**`Settings → Plugins`(설정 → 플러그인)**에서 **`Add plugin`(플러그인 추가)** 옆의 **`⋯`(더 보기)**를 열고 **`Catalog sources…`(카탈로그 소스…)**를 선택합니다.

[![`Catalog sources`(카탈로그 소스)가 `automatic updates`(자동 업데이트)와 `Development folders`(개발 폴더) 사이에 표시된 플러그인 설정 메뉴입니다.](/orca-docs-ko/assets/mirror/78fbe7ddbed71cf8fecb51a1da33afdaed030c61e742f1f4345e06d06890ab12.webp)](/orca-docs-ko/assets/mirror/78fbe7ddbed71cf8fecb51a1da33afdaed030c61e742f1f4345e06d06890ab12.webp "Open full size")

카탈로그 설정에는 점 세 개 메뉴를 사용합니다.[`Full size`(전체 크기)](/orca-docs-ko/assets/mirror/78fbe7ddbed71cf8fecb51a1da33afdaed030c61e742f1f4345e06d06890ab12.webp)

1.  저장소의 HTTPS 또는 SSH clone URL을 **`Git URL`(Git 저장소 URL)**에 붙여 넣습니다. JSON 파일 경로가 아닌 저장소 주소를 사용합니다.
2.  **`Git ref`(Git 참조)**를 설정합니다. 새 목록을 계속 받으려면 `main` 같은 브랜치를 사용하고, 같은 카탈로그 스냅샷을 유지하려면 고정 커밋을 사용합니다.
3.  **`Add source`(소스 추가)**를 선택합니다. **`Sources`(소스)** 아래에서 이름, 주소, 고정된 커밋을 확인한 다음 **`Done`(완료)**을 선택합니다.
4.  `Plugins`(플러그인)에서 **`Filter by catalog`(카탈로그로 필터링)**을 사용해 새 소스를 선택합니다. 플러그인을 검색하고 [설치](/orca-docs-ko/docs/plugins/overview/)합니다.

[![팀 저장소 예시, Git ref의 main, `Add source`(소스 추가) 버튼이 있는 `Catalog sources`(카탈로그 소스) 대화상자입니다.](/orca-docs-ko/assets/mirror/d9bf69573d71b690b2a3e24c772f2df1ea8e03bf56f02d235ea02a420ced4720.webp)](/orca-docs-ko/assets/mirror/d9bf69573d71b690b2a3e24c772f2df1ea8e03bf56f02d235ea02a420ced4720.webp "Open full size")

예시는 팀 카탈로그의 main 브랜치를 따릅니다. 구성한 소스는 양식 아래에 표시됩니다.[`Full size`(전체 크기)](/orca-docs-ko/assets/mirror/d9bf69573d71b690b2a3e24c772f2df1ea8e03bf56f02d235ea02a420ced4720.webp)

### [비공개 저장소](/orca-docs-ko/docs/plugins/catalogs/#private-repositories)`Copy Anchor Link`(앵커 링크 복사)

Orca을 실행하는 머신에서 Git 액세스를 설정합니다. HTTPS에는 Git 자격 증명 도우미를 사용하고, SSH에는 SSH 에이전트에서 사용할 수 있는 키를 사용합니다. 토큰과 비밀번호를 URL에 포함하지 않습니다. 원격 Orca 서버를 대상으로 한다면 해당 서버의 액세스도 확인합니다.

구성원이 카탈로그와 카탈로그에 나열된 저장소를 모두 읽을 수 있는지 확인합니다. 카탈로그는 탐색할 수 있지만 비공개 플러그인 저장소를 읽을 수 없는 사용자는 목록은 볼 수 있으나 설치할 때 실패합니다.

## [공식 및 커뮤니티 카탈로그](/orca-docs-ko/docs/plugins/catalogs/#official-and-community-catalogs)`Copy Anchor Link`(앵커 링크 복사)

-   [Orca Official Plugins](https://github.com/stablyai/orca-plugins)에는 Orca 자체 플러그인의 소스와 해당 플러그인을 배포하는 카탈로그가 있습니다.
-   [Orca Community Plugins](https://github.com/stablyai/orca-community-plugins)에는 독립 게시자의 플러그인이 나열됩니다. 목록은 자동 검사를 거칩니다. 게시자와 요청된 액세스는 직접 검토합니다.

Orca에는 일반적으로 커뮤니티 카탈로그가 기본으로 포함됩니다. 제거했다면 Git URL `https://github.com/stablyai/orca-community-plugins.git`과 ref `main`으로 다시 추가할 수 있습니다.

## [소스 새로고침 또는 제거](/orca-docs-ko/docs/plugins/catalogs/#refresh-or-remove-a-source)`Copy Anchor Link`(앵커 링크 복사)

검색 옆의 **`Refresh catalogs`(카탈로그 새로고침)**를 사용해 새 목록을 가져옵니다. 개별 소스는 **`Catalog sources…`(카탈로그 소스…)**를 열고 새로고침 버튼을 사용합니다. 휴지통 버튼은 사용자가 추가한 소스를 제거합니다. 플러그인을 제거하려면 카드에서 **`Installed → ⋯ → Remove…`(설치됨 → 더 보기 → 제거…)**를 사용합니다.

Orca은 플러그인을 설치한 카탈로그에서 업데이트를 가져옵니다. 여러 카탈로그에 같은 플러그인 ID가 있으면 Orca은 첫 번째 목록을 사용한 카드 하나만 표시합니다. 카탈로그로 필터링해도 카드가 설치에 사용하는 소스는 바뀌지 않습니다.

특정 소스를 선택하려면 [Orca CLI](/orca-docs-ko/docs/cli/overview/)에서 `--catalog`을 사용합니다. 플러그인이 이미 다른 소스에서 설치되어 있다면 먼저 제거합니다. 예시 ID와 URL을 플러그인 ID와 구성한 카탈로그 URL로 바꿉니다. Linux에서는 `orca` 대신 `orca-ide`을 사용합니다.

`Copy Text`(텍스트 복사)

```
orca plugin install acme.dusk --catalog https://github.com/acme/orca-plugins.git
```

## [플러그인이 누락된 경우](/orca-docs-ko/docs/plugins/catalogs/#if-a-plugin-is-missing)`Copy Anchor Link`(앵커 링크 복사)

-   **카탈로그가 로드되지 않습니다.** clone URL, 읽기 액세스, 선택한 ref의 루트에 `orca-catalog.json`이 있는지 확인합니다.
-   **카탈로그는 로드되지만 플러그인이 없습니다.** 검색과 필터를 지운 다음 새로고침합니다. 유지관리자에게 [카탈로그 검증](/orca-docs-ko/docs/plugins/publish/#validate-and-share)을 요청합니다. Orca은 다른 항목을 표시하면서 잘못된 항목을 건너뛸 수 있습니다.
-   **`Needs Orca X.`(현재 버전을 지원하지 않습니다.)** 나열된 릴리스 중 현재 버전을 지원하는 항목이 없습니다. Orca을 업데이트하거나 유지관리자에게 이전 호환 릴리스를 나열하도록 요청합니다.

## [중앙 관리 카탈로그](/orca-docs-ko/docs/plugins/catalogs/#centrally-managed-catalogs)`Copy Anchor Link`(앵커 링크 복사)

기업은 팀의 사용자 지정 카탈로그를 중앙에서 관리하고 커뮤니티 카탈로그를 비활성화할 수 있습니다. 조직에서 관리하는 소스는 **`Catalog sources…`(카탈로그 소스…)**에 표시됩니다. 설정 및 정책 세부 정보는 [\[email protected\]](mailto:help@stably.ai)로 문의합니다.
