---
title: "모나코 편집기 및 자동 저장"
sourceUrl: https://orca.dev/docs/editing/monaco
checkedAt: "2026-12-29T01:04:14.988Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca의 Monaco 편집기에서 자동 저장, 충돌 감지, 저장 시 포맷, 줄바꿈 문자 설정, 인라인 git blame, 변경 사항 보기, TextMate 문법을 사용해 코드를 편집합니다.

Orca의 코드 편집기는 VS Code에서 사용하는 것과 같은 Monaco이며, Orca에 맞춘 몇 가지 기능이 추가되어 있습니다.

## [자동 저장](/orca-docs-ko/docs/editing/monaco/#autosave)`Copy Anchor Link`(앵커 링크 복사)

자동 저장은 **기본적으로 비활성화**되어 있습니다(`editor.autoSave: false`). `Cmd-S`(macOS) 또는 `Ctrl-S`(Windows / Linux)으로 수동 저장하거나, **`Settings → General → Editor → Auto save`(설정 → 일반 → 편집기 → 자동 저장)**를 켜면 잠시 편집을 멈췄을 때 변경 사항이 자동으로 저장됩니다(기본값 `1000`ms, `editor.autoSaveDelayMs` 항목을 `~/.orca/settings.json`에서 설정할 수 있습니다).

저장하기 전에 Orca는 탭에서 파일을 마지막으로 읽거나 쓴 이후 디스크의 파일이 변경되지 않았는지 매번 확인합니다. 변경되었다면 자동 저장이 일시 중지되고, 디스크 변경 알림 배너에서 비교, 다시 불러오기, 편집 내용 유지 또는 디스크 버전 명시적 덮어쓰기를 선택할 수 있습니다. 선택하기 전까지 편집 내용은 탭에 그대로 유지됩니다.

## [마지막 줄바꿈](/orca-docs-ko/docs/editing/monaco/#final-newline)`Copy Anchor Link`(앵커 링크 복사)

코드 편집기에서 비어 있지 않은 파일을 저장할 때 빠진 마지막 줄바꿈을 추가하려면 [`Settings → General → Editor`(설정 → 일반 → 편집기)](/orca-docs-ko/docs/settings/)에서 **`Insert Final Newline`(마지막 줄바꿈 삽입)**을 켭니다. 기본값은 꺼짐이며 파일의 LF 또는 CRLF 줄바꿈 문자를 유지하고 커서 위치도 바꾸지 않습니다. 리치 Markdown, 노트북, CSV 편집기에는 영향을 주지 않습니다.

## [줄바꿈 문자](/orca-docs-ko/docs/editing/monaco/#line-endings)`Copy Anchor Link`(앵커 링크 복사)

새 파일과 아직 줄바꿈이 없는 파일은 해당 작업공간을 실행하는 시스템의 줄바꿈 문자를 사용합니다. Linux 및 macOS 호스트, WSL 호스트, WSL에서 실행되는 Windows 프로젝트에서는 LF를 사용하고 그 밖의 Windows 환경에서는 CRLF를 사용합니다. 항상 한 종류만 사용하려면 [`Settings → General → Editor`(설정 → 일반 → 편집기)](/orca-docs-ko/docs/settings/)의 **`End of Line`(줄바꿈 문자)**에서 LF 또는 CRLF를 선택합니다. 줄바꿈 문자는 파일이 한 줄 이하일 때만 설정됩니다. 줄바꿈이 생긴 뒤에는 Orca이 변경하지 않으므로 입력한 줄은 기존 문자를 유지합니다. 줄바꿈이 있는 상태로 열었거나 편집기 밖에서 쓴 텍스트로 줄바꿈이 생긴 파일은 내용을 모두 지워도 해당 문자를 유지합니다. 한 줄 이하인 파일에 줄바꿈이 포함된 외부 텍스트를 넣으면 그 텍스트의 줄바꿈 문자를 따릅니다. 원격 SSH 호스트나 Orca 서버가 운영 체제를 보고하기 전에 여러 줄을 입력하면 해당 줄은 편집기의 초기 줄바꿈 문자를 유지합니다. WSL 호스트는 처음부터 Linux로 처리되므로 이 경우에 해당하지 않습니다. 셸 스크립트는 항상 LF로 시작합니다.

## [저장 시 포맷](/orca-docs-ko/docs/editing/monaco/#format-on-save)`Copy Anchor Link`(앵커 링크 복사)

**`Settings → General → Editor → Format on save`(설정 → 일반 → 편집기 → 저장 시 포맷)**를 켠 뒤 프로젝트별 포매터 명령과 포함 패턴을 구성하고 **`Save formatter`(포매터 저장)**를 선택합니다. 포매터는 표준 입력에서 파일 텍스트를 읽고 포맷된 텍스트를 표준 출력으로 써야 합니다. 파일에 직접 쓰는 플래그는 사용하지 않습니다. 인수에는 `${file}` 또는 `${relativeFile}`를 사용할 수 있습니다. 일치하는 파일을 수동 저장하거나 자동 저장할 때 포맷이 실행됩니다.

포매터가 실패하면 Orca이 알림을 표시하고 원본 텍스트를 저장합니다. 아직 SSH 호스트의 파일에서는 포매터가 실행되지 않습니다. SSH 포매터가 구성된 경우에도 알림을 표시하고 원본 텍스트를 저장합니다. 신뢰할 수 있는 명령만 구성합니다.

## [호스트별 편집기 상태](/orca-docs-ko/docs/editing/monaco/#per-host-editor-state)`Copy Anchor Link`(앵커 링크 복사)

서로 다른 호스트에 같은 경로의 파일이 있어도 편집기 텍스트와 `Undo`(실행 취소) 기록을 각각 별도로 유지하므로, 로컬 파일과 경로가 같은 원격 파일을 열어도 다른 파일의 `Undo`(실행 취소) 스택이 노출되지 않습니다. 동일한 로컬 파일의 탭은 계속 하나의 모델을 공유합니다.

## [다중 커서, 이동, 찾기](/orca-docs-ko/docs/editing/monaco/#multi-cursor-go-to-find)`Copy Anchor Link`(앵커 링크 복사)

-   `Cmd-D` — 다음 일치 항목을 선택합니다.
-   `Cmd-F` / `Cmd-Shift-F` — 파일 찾기 / 작업 트리 찾기를 실행합니다. 텍스트가 선택되어 있으면 파일 찾기의 검색 상자에 현재 선택 영역이 자동으로 입력됩니다.
-   `Cmd-Click` — 지원되는 경우 정의로 이동합니다. 편집기 컨텍스트 메뉴에서 참조를 찾고, `Back`(뒤로)과 `Forward`(앞으로)를 사용해 이동했던 위치를 다시 방문합니다. 지원되는 언어에서는 폴더 작업공간과 원격 호스트를 포함해 파일 개요와 마우스 오버 세부 정보도 제공합니다.

## [Vim 키 바인딩](/orca-docs-ko/docs/editing/monaco/#vim-keybindings)`Copy Anchor Link`(앵커 링크 복사)

[`Settings → General → Editor keybindings`(설정 → 일반 → 편집기 키 바인딩)](/orca-docs-ko/docs/settings/)에서 **`Vim`(Vim)**을 선택하거나 파일 탭의 **`⋯`** 메뉴에서 **`Vim mode`(Vim 모드)**를 전환합니다. Vim 키 바인딩은 파일과 편집 가능한 diff에 적용됩니다. 모드를 바꿔도 편집 내용과 실행 취소 기록은 유지됩니다.

## [JSON 스키마](/orca-docs-ko/docs/editing/monaco/#json-schemas)`Copy Anchor Link`(앵커 링크 복사)

JSON 및 JSONC 파일은 자체 `$schema` 또는 일치하는 SchemaStore 스키마를 사용해 유효성을 검사하고, 자동 완성과 마우스 오버 정보를 제공할 수 있습니다. 유효성 검사 문제는 Problems 팝오버를 열어 확인합니다.

## [Git blame](/orca-docs-ko/docs/editing/monaco/#git-blame)`Copy Anchor Link`(앵커 링크 복사)

Git blame 상태 항목에는 커서가 있는 줄의 작성자와 날짜가 표시됩니다. 저장소 작업공간에서는 이 항목을 선택해 해당 커밋을 엽니다. 코드 옆에 주석을 표시하려면 **`Settings → General → Editor`(설정 → 일반 → 편집기)**에서 **`Inline git blame`(인라인 git blame)**을 켭니다.

## [변경 사항 보기 모드](/orca-docs-ko/docs/editing/monaco/#changes-view-mode)`Copy Anchor Link`(앵커 링크 복사)

편집기 탭에서 **`Changes view mode`(변경 사항 보기 모드)**를 전환하면 커서 위치를 유지한 채 파일이 탭 안의 HEAD와 작업 트리 비교 diff로 바뀝니다. 다시 전환하면 일반 파일 보기로 돌아갑니다.

## [자동 줄바꿈](/orca-docs-ko/docs/editing/monaco/#word-wrap)`Copy Anchor Link`(앵커 링크 복사)

파일 편집기는 기본적으로 긴 줄을 자동으로 줄바꿈합니다. 편집기 탭의 **`⋯`** 메뉴에서 **`Word Wrap`(자동 줄바꿈)**을 전환하거나 `Alt+Z`을 누릅니다. 이 단축키는 VS Code와 같으며 [`Settings → Keyboard shortcuts`(설정 → 단축키)](/orca-docs-ko/docs/settings/)에서 다시 지정할 수 있습니다. [`Settings → General → Editor → Wrap lines in the editor`(설정 → 일반 → 편집기 → 편집기에서 줄바꿈)](/orca-docs-ko/docs/settings/)에서 기본값을 설정할 수도 있습니다. 이 설정은 diff 편집기에만 적용되는 **`Wrap lines in diffs`(diff에서 줄바꿈)**과 별개입니다.

## [미니맵](/orca-docs-ko/docs/editing/monaco/#minimap)`Copy Anchor Link`(앵커 링크 복사)

파일 편집기의 미니맵은 [`Settings → Appearance`(설정 → 모양)](/orca-docs-ko/docs/settings/)에서 설정합니다. 기본값은 꺼짐이며 VS Code 스타일의 전체 보기 레일을 원할 때 켤 수 있습니다.

## [사용자 지정 편집기 글꼴](/orca-docs-ko/docs/editing/monaco/#custom-editor-font)`Copy Anchor Link`(앵커 링크 복사)

기본적으로 편집기와 diff 보기는 터미널과 같은 글꼴을 사용합니다. 이 연결을 유지하려면 [`Settings → Appearance`(설정 → 모양)](/orca-docs-ko/docs/settings/)의 **`Editor Font Family`(편집기 글꼴 패밀리)**를 비워 둡니다. 글꼴을 지정하면 편집기에만 적용되며 UI 글꼴은 별도로 유지됩니다.

## [언어 지원](/orca-docs-ko/docs/editing/monaco/#language-support)`Copy Anchor Link`(앵커 링크 복사)

Monaco가 기본 제공하는 언어 외에도 Solidity, Twig 템플릿, Quarto(`.qmd`), R Markdown(`.Rmd`), `.bashrc` 및 `.zshrc` 같은 셸 시작 dotfile에 구문 강조를 제공합니다. Nim과 Typst는 Orca의 공유 TextMate 문법 계층을 통해 강조되므로 매우 긴 단일 행이 있어도 창이 멈추지 않습니다. Orca는 의도적으로 IDE보다 편집기를 우선합니다. 형식 검사기와 린터는 터미널 창에서 실행합니다.

## [다음 단계](/orca-docs-ko/docs/editing/monaco/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [리치 Markdown 편집기](/orca-docs-ko/docs/editing/markdown/) — 슬래시 명령, 표, 인라인 검토 메모로 Markdown을 편집합니다.
-   [diff 뷰어](/orca-docs-ko/docs/review/diff-viewer/) — 기준 참조와 비교하여 변경 사항을 검토하고 에이전트에 전달할 변경 구간에 주석을 추가합니다.
