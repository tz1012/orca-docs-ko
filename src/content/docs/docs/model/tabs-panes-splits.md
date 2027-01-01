---
title: "탭, 창 및 분할 레이아웃"
sourceUrl: https://orca.dev/docs/model/tabs-panes-splits
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

모든 Orca 작업 트리에서 터미널, 편집기, diff, 브라우저 탭을 분할 창, 탭 그룹, 고정 경계로 구성합니다.

Orca의 창 시스템은 컨텍스트를 잃지 않고 여러 에이전트의 작업을 감시하도록 설계되었습니다. 탭은 창으로 그룹화됩니다. 창은 레이아웃으로 분할됩니다.

![탭을 창 가장자리로 드래그하여 분할 - 터미널, 차이점 및 브라우저 탭을 나란히 표시](/orca-docs-ko/assets/mirror/49b6696ad029c801d9e13581bea127be12bc6e882b853404fb08b0af0eb8e886.jpg)

탭을 창 가장자리로 드래그하여 분할 - 터미널, 차이점 및 브라우저 탭을 나란히 배치

## [undefined](/orca-docs-ko/docs/model/tabs-panes-splits/#tabs)`Copy Anchor Link`(앵커 링크 복사)

각 탭에는 터미널, 편집기 버퍼, 브라우저, diff, PR 등 한 가지 항목이 포함됩니다. 탭은 `tab group`(탭 그룹) 내에 있습니다.

-   그룹 안에서 탭을 위아래로 드래그하여 순서를 바꿉니다.
-   탭을 다른 그룹으로 드래그하여 이동합니다.
-   터미널, 편집기 또는 브라우저 탭을 마우스 오른쪽 버튼으로 클릭하고 **`Copy Tab ID`(탭 ID 복사)**를 선택하면 해당 탭을 정확히 가리키는 안정적인 참조(예: `orcaTabId: abc123`)를 복사합니다. 에이전트에 특정 탭을 지정할 때 유용합니다. 비활성 및 고정 탭에서도 작동하며 탭의 이름을 바꾸거나 활성화하거나 닫지 않습니다.
-   macOS에서 `Cmd+Option+W`, Windows / Linux에서 `Ctrl+Alt+W`으로 활성 작업 트리의 모든 편집기 파일 탭을 닫습니다.
-   macOS에서 `Cmd+Shift+T`, Windows / Linux에서 `Ctrl+Shift+T`를 눌러 작업공간에서 가장 최근에 닫은 탭을 다시 엽니다. 닫힌 채팅은 대화, 위치, 고정 상태, 색상과 함께 복원되며 삭제된 채팅은 건너뜁니다. 창을 다시 로드하면 닫힌 탭 목록이 지워집니다.
-   활성 탭의 색상 표시 막대는 포커스가 있는 창을 나타냅니다.
-   탭에서 어느 곳에든 마우스를 올리면 전체 제목과 그 아래 행에 탭 아이콘 및 프로그램이 표시됩니다. 다음 탭으로 이동하면 짧은 슬라이드 효과와 함께 해당 카드가 즉시 표시되므로 잘린 제목도 텍스트를 정확히 가리킬 필요 없이 쉽게 확인할 수 있습니다.

### [undefined](/orca-docs-ko/docs/model/tabs-panes-splits/#multiple-windows)`Copy Anchor Link`(앵커 링크 복사)

탭을 마우스 오른쪽 버튼으로 클릭하고 **`Move to New Window`(새 창으로 이동)**를 선택하여 별도의 창에 표시합니다. 돌아오려면 탭을 마우스 오른쪽 버튼으로 클릭하고 **`Move to Window`(창으로 이동)** → **`Main Window`(기본 창)**를 선택합니다. 사이드바의 워크스페이스나 프로젝트 또는 Bots 목록의 봇을 마우스 오른쪽 버튼으로 클릭하여 새 창에서 열 수도 있습니다. 봇, 워크스페이스, 프로젝트, 탭을 호환되는 Orca 창으로 끌거나 창 밖으로 끌어 새 창을 열 수도 있습니다. 각 창은 자체 사이드바를 유지하며 이전에 닫은 위치에서 다시 열립니다.

채팅, 터미널, 브라우저 또는 편집기 탭이나 분할 패널을 같은 호스트의 다른 작업공간으로 이동하려면 사이드바에서 해당 작업공간이 열릴 때까지 항목을 그 위에 유지한 다음 탭 표시줄 또는 패널 가장자리에 놓습니다. 같은 창 안에서 또는 여러 창 사이에서 이동할 수 있습니다. 이동한 터미널은 프로세스와 스크롤백을 유지하며 브라우저 페이지는 다시 로드됩니다. 편집한 파일은 다른 창으로 이동하기 전에 저장합니다. diff와 풀 리퀘스트 등 일부 탭은 작업공간 사이에서 이동할 수 없습니다. 페어링된 서버는 이동 기능을 지원해야 합니다.

### [undefined](/orca-docs-ko/docs/model/tabs-panes-splits/#switching-tabs)`Copy Anchor Link`(앵커 링크 복사)

**새로 설치한 환경**의 기본 키 조합은 다음과 같습니다.

| 작업 | macOS | Linux/Windows |
| --- | --- | --- |
| 다음/이전 탭(모든 유형) | `Cmd+Shift+]` / `Cmd+Shift+[` | `Ctrl+Shift+]` / `Ctrl+Shift+[` |
| 다음/이전 탭(동일한 유형) | `Cmd+Option+]` / `Cmd+Option+[` | `Ctrl+Alt+]` / `Ctrl+Alt+[` |
| 최근 사용한 이전 탭 | `Ctrl+Tab` | `Ctrl+Tab` |

[`Settings`(설정) → `Keyboard shortcuts`(단축키)](/orca-docs-ko/docs/settings/)에서 다시 매핑할 수 있습니다. 기존 설치는 사용자 지정 재정의를 `~/.orca/keybindings.json`에 유지합니다.

## [undefined](/orca-docs-ko/docs/model/tabs-panes-splits/#split-panes)`Copy Anchor Link`(앵커 링크 복사)

분할을 생성하려면 탭을 창 가장자리로 드래그하세요.

- `Right edge`(오른쪽 가장자리) — left/right을 분할합니다(수평 분할).
- `Bottom edge`(하단 가장자리) — top/bottom를 분할합니다(수직 분할).

빈 분할 창에서 `/`을 눌러 에이전트나 파일을 검색한 다음, 화살표 키와 Enter를 사용해 엽니다.

터미널 탭은 탭 내부에서 분할될 수도 있습니다. `Split terminal right`(터미널을 오른쪽으로 분할) 또는 `Split terminal down`(터미널을 아래로 분할)하려면 터미널 탭 메뉴를 사용하거나 오른쪽으로 분할하려면 활성 터미널 창 헤더에 있는 분할 버튼을 사용하세요.

![모든 탭 유형은 다른 모든 탭 유형과 함께 분할할 수 있으며 에이전트 터미널, diff, 브라우저, 편집기, PR 보기가 하나의 창 트리에 함께 표시됩니다.](/orca-docs-ko/assets/mirror/10dd46b44c9e2bdf4975660d982218e4c0f629c0fbdaf73bacefebaf55612e04.webp)

모든 탭 유형은 다른 모든 탭 유형과 함께 분할할 수 있으며 에이전트 터미널, diff, 브라우저, 편집기, PR 보기가 하나의 창 트리에 함께 표시됩니다.

터미널 탭은 탭 내부에서도 분할할 수 있습니다. 터미널 탭 메뉴의 **`Split Pane Right`(오른쪽으로 창 분할)** 또는 **`Split Pane Down`(아래로 창 분할)**을 사용하거나, 활성 터미널 창 헤더의 분할 버튼을 사용해 오른쪽으로 분할합니다.

터미널 창을 같은 작업공간의 다른 터미널 탭으로 옮기려면 창의 아이콘이나 가운데 손잡이를 해당 탭으로 끌어 놓습니다. 탭에 창이 하나만 있는 경우에도 이동할 수 있으며 해당 세션, 채팅, 초안이 함께 이동합니다.

## [undefined](/orca-docs-ko/docs/model/tabs-panes-splits/#pinned-boundaries)`Copy Anchor Link`(앵커 링크 복사)

창 경계는 사용자가 배치한 위치에 유지됩니다. 창 크기를 조정해도 레이아웃이 섞이지 않습니다. 경계 위치는 작업 트리별로 저장됩니다.

## [undefined](/orca-docs-ko/docs/model/tabs-panes-splits/#tab-groups-across-worktrees)`Copy Anchor Link`(앵커 링크 복사)

각 작업 트리는 자체 탭 레이아웃을 소유합니다. 작업 트리를 전환하면 전체 창 트리가 교체됩니다. 즉, 브라우저 탭, 터미널 및 차이점이 떠난 그대로 다시 나타납니다.
