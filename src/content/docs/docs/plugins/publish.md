---
title: "플러그인 및 카탈로그 만들기"
sourceUrl: https://orca.dev/docs/plugins/publish
checkedAt: "2026-12-30T01:03:35.465Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca 테마를 만들고, 특정 커밋에 고정된 릴리스를 생성하고, orca-catalog.json을 검증한 뒤 사용자 지정 Git 카탈로그를 팀과 공유하거나 커뮤니티 플러그인으로 게시합니다.

이 안내에서는 **Dusk**라는 테마와 **Acme Plugins**라는 카탈로그를 하나의 Git 저장소에 만듭니다. 팀원은 저장소를 한 번만 추가하면 됩니다. 이후 같은 카탈로그를 통해 플러그인과 업데이트를 더 게시할 수 있습니다.

Git, [Orca CLI](/orca-docs-ko/docs/cli/overview/), push 권한이 있는 저장소의 clone이 필요합니다. 명령은 저장소 루트에서 실행합니다. Linux에서는 `orca` 대신 `orca-ide`를 사용합니다. 예제는 `acme/orca-plugins`의 `main` 브랜치를 사용합니다. 문서 전체에서 소유자, 저장소 URL, 브랜치를 자신의 값으로 바꿉니다.

## [테마 만들기](/orca-docs-ko/docs/plugins/publish/#create-a-theme)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca plugin create ./plugins/dusk --template theme --name "Dusk"
orca plugin validate ./plugins/dusk
orca plugin inspect ./plugins/dusk
```

`plugins/dusk/orca-plugin.json`을 엽니다. 이 매니페스트는 플러그인의 ID(`dusk`), 버전, 필요한 최소 Orca 버전, 테마 경로를 정의합니다. `plugins/dusk/themes/dark.json`에서 색상을 편집합니다. 결과를 시험하려면 **`Settings → Plugins → ⋯ → Development folders…`(설정 → 플러그인 → ⋯ → 개발 폴더…)**에 `plugins/dusk`를 추가하고 **`Appearance`(모양)**에서 **`Dusk`(더스크)**를 선택합니다.

이미 플러그인이 있다면 아래 명령에서 해당 디렉터리를 사용합니다. 플러그인이 별도 저장소에 있다면 그 저장소에서 릴리스 명령을 실행한 뒤 카탈로그 저장소로 돌아와 카탈로그를 편집합니다.

## [릴리스 생성](/orca-docs-ko/docs/plugins/publish/#generate-a-release)`Copy Anchor Link`(앵커 링크 복사)

릴리스를 생성하기 **전에** 편집 내용을 검증하고 플러그인을 커밋합니다. Orca은 현재 Git 커밋(`HEAD`)의 파일을 읽으므로 커밋하지 않은 변경 사항은 포함되지 않습니다.

`Copy Text`(텍스트 복사)

```
orca plugin validate ./plugins/dusk
git add plugins/dusk
git commit -m "Add the Dusk theme"
orca plugin release-entry ./plugins/dusk
```

CLI는 원본 경로와 JSON 릴리스 객체를 출력합니다. 커밋은 다운로드할 정확한 리비전을 지정하고, 콘텐츠 해시는 Orca이 설치 전에 플러그인 디렉터리의 파일을 검증할 수 있게 합니다.

## [카탈로그 작성](/orca-docs-ko/docs/plugins/publish/#write-the-catalog)`Copy Anchor Link`(앵커 링크 복사)

저장소 루트의 `plugins` 디렉터리 옆에 `orca-catalog.json`을 만듭니다. **`releases` 안의 객체 전체를 명령이 출력한 JSON 객체로 바꿉니다.** 아래의 커밋과 해시 예시는 로컬 예제에만 해당합니다.

`Copy Text`(텍스트 복사)

```
{
  "$schema": "https://raw.githubusercontent.com/stablyai/orca/main/docs/schemas/plugins/orca-catalog.v2.schema.json",
  "catalogVersion": 2,
  "name": "Acme Plugins",
  "owner": "acme",
  "plugins": [
    {
      "id": "acme.dusk",
      "source": {
        "kind": "git",
        "url": "https://github.com/acme/orca-plugins.git",
        "ref": "main",
        "path": "plugins/dusk"
      },
      "description": "A dark app theme with violet accents.",
      "categories": ["themes"],
      "releases": [
        {
          "version": "0.1.0",
          "commit": "9b496af612708954f05bfcae7b9d3e65f3eb9906",
          "contentHash": "3971aefce7cc4be19bb0c0ba5b488d64d54e9914e8029881cdd7d82dc425e04e",
          "execution": "data",
          "minimumOrca": "1.4.246",
          "name": "Dusk",
          "contributes": [{ "kind": "themes", "name": "Dusk" }]
        }
      ]
    }
  ]
}
```

-   **ID.** 플러그인 저장소 소유자의 소문자 이름 뒤에 매니페스트 ID를 붙입니다(예: `acme.dusk`). 매니페스트에는 `publisher`를 넣지 않습니다. `stablyai` 같은 이름과 `orca-`로 시작하는 플러그인 ID는 예약되어 있습니다.
-   **위치.** `source.url`에는 플러그인 저장소의 clone URL을 설정합니다. `source.path`에는 저장소 루트 기준으로 매니페스트가 있는 디렉터리를 설정합니다. 매니페스트가 루트에 있으면 `path`을 생략합니다.
-   **버전.** 생성된 필드는 함께 유지합니다. `source.ref`에는 브랜치나 태그를 지정할 수 있습니다. 각 릴리스의 `commit`에는 전체 커밋 SHA가 필요합니다.

## [검증 및 공유](/orca-docs-ko/docs/plugins/publish/#validate-and-share)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca plugin validate ./orca-catalog.json
git add orca-catalog.json
git commit -m "List Dusk in the plugin catalog"
git push origin main
```

플러그인이 다른 저장소에 있다면 먼저 그 저장소에 릴리스 커밋을 push합니다. 카탈로그 사용자는 두 저장소에 모두 접근할 수 있어야 합니다.

1.  저장소 URL과 `main`를 사용해 [카탈로그를 추가](/orca-docs-ko/docs/plugins/catalogs/#connect-a-catalog)합니다.
2.  **`Acme Plugins`(Acme 플러그인)**로 필터링하고 **`Dusk`(더스크)**를 엽니다. 원본과 버전을 확인한 뒤 설치합니다. 개발용 사본을 불러온 상태라면 게시된 사본만 시험할 수 있도록 먼저 **`Development folders…`(개발 폴더…)**에서 해당 폴더를 제거합니다.
3.  clone URL과 ref를 팀에 공유합니다. `main`의 카탈로그라면 특정 목록으로 연결되는 링크도 공유할 수 있습니다. 이 예제의 플러그인 ID와 URL을 자신의 값으로 바꿉니다.

`Copy Text`(텍스트 복사)

```
orca://plugins/acme.dusk?catalog=https%3A%2F%2Fgithub.com%2Facme%2Forca-plugins.git
```

Orca은 알 수 없는 카탈로그를 추가하기 전에 확인을 요청합니다. 사용자는 플러그인을 설치하기 전에 내용을 살펴볼 수 있습니다.

## [플러그인 추가 또는 Dusk 업데이트](/orca-docs-ko/docs/plugins/publish/#add-another-plugin-or-update-dusk)`Copy Anchor Link`(앵커 링크 복사)

**다른 플러그인**을 추가하려면 별도 디렉터리와 고유 ID를 지정합니다. 플러그인을 커밋하고 해당 디렉터리에 `orca plugin release-entry`을 실행한 뒤, 자체 원본과 릴리스가 포함된 새 객체를 `plugins`에 추가합니다.

**새 버전**을 게시하려면 플러그인 매니페스트의 `version`을 올리고 변경 사항을 커밋한 뒤 새 릴리스를 생성합니다. 기존 플러그인의 `releases` 배열 **맨 앞**에 추가합니다. Orca은 첫 번째 호환 릴리스를 제공하므로 이전 릴리스를 남겨 두면 최소 Orca 버전을 올린 뒤에도 구형 클라이언트가 이전 릴리스를 계속 설치할 수 있습니다.

두 경우 모두 카탈로그를 다시 검증하고 커밋한 뒤 push합니다. Orca에서 **`Refresh catalogs`(카탈로그 새로 고침)**를 사용해 목록을 확인합니다.

## [커뮤니티 카탈로그에 게시](/orca-docs-ko/docs/plugins/publish/#publish-to-the-community-catalog)`Copy Anchor Link`(앵커 링크 복사)

공개 플러그인은 [목록 정책](https://github.com/stablyai/orca/blob/main/docs/reference/plugin-listing-policy.md)을 먼저 읽습니다. 공개 GitHub 저장소 루트에 `orca-plugin.json`를 두고 `orca plugin validate .`로 검증한 뒤 커밋된 플러그인을 push합니다. 해당 커밋에 매니페스트 버전과 일치하는 태그(예: `v0.1.0`)를 지정하고 태그를 push한 다음, GitHub 저장소 주제 `orca-plugin`을 추가합니다.

[커뮤니티 카탈로그](https://github.com/stablyai/orca-community-plugins)는 자동으로 생성됩니다. 변경 사항은 저장소의 새 버전으로 게시합니다. 비공개 플러그인은 자체 카탈로그에 유지합니다.

## [예제 및 참고 자료](/orca-docs-ko/docs/plugins/publish/#examples-and-references)`Copy Anchor Link`(앵커 링크 복사)

-   [예제 플러그인](https://github.com/stablyai/orca-plugins/tree/main/examples)에서 구문, TSX 패널, 워커, 명령 및 이벤트의 예제를 복사합니다.
-   [공식 카탈로그 파일](https://github.com/stablyai/orca-plugins/blob/main/orca-catalog.json)과 [플러그인 디렉터리](https://github.com/stablyai/orca-plugins/tree/main/plugins)를 함께 살펴보며 하나의 저장소에서 여러 플러그인을 배포하는 방법을 확인합니다.
-   [Orca Midnight](https://github.com/stablyai/orca-plugins/tree/main/plugins/midnight-theme), [Gleam 구문 강조 표시](https://github.com/stablyai/orca-plugins/tree/main/plugins/gleam), [Excalidraw 편집기](https://github.com/stablyai/orca-plugins/tree/main/plugins/excalidraw)를 비교하여 작동하는 예제를 살펴봅니다.
-   목록 이미지와 스크린샷을 포함하여 [매니페스트 필드](https://github.com/stablyai/orca/blob/main/docs/reference/plugin-manifest.md) 및 [카탈로그 필드](https://github.com/stablyai/orca/blob/main/docs/reference/plugin-catalog.md)를 확인합니다.
-   패널 및 워커의 [플러그인 작성 가이드](https://github.com/stablyai/orca/blob/main/docs/reference/plugin-authoring.md)를 따르거나 에이전트에 [플러그인 작성 스킬](/orca-docs-ko/docs/cli/skills/#orca-plugin-authoring)을 제공할 수 있습니다.
