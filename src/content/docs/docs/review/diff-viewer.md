---
title: "차이점 뷰어"
sourceUrl: https://orca.dev/docs/review/diff-viewer
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca의 diff 뷰어에서 통합 diff, 이미지 비교, HTML 미리 보기, 공백 표시, 접을 수 있는 미변경 영역을 사용해 AI가 생성한 코드를 검토합니다.

Orca의 diff 뷰어는 AI가 생성한 코드를 단순히 훑어보는 것이 아니라 면밀히 검토하도록 설계됐습니다. 모든 작업 트리에는 시작 기준 참조와 비교하는 diff가 내장돼 있습니다.

## [기능](/orca-docs-ko/docs/review/diff-viewer/#features)`Copy Anchor Link`(앵커 링크 복사)

-   **`Combined diff`(통합 diff)** — 스테이징된 파일, 스테이징되지 않은 파일, 추적되지 않은 파일을 모두 함께 표시합니다.
-   **`Line numbers`(줄 번호)** — 양쪽 줄 번호 표시를 켜거나 끌 수 있습니다.
-   **`Image diffs`(이미지 diff)** — 바이너리 이미지를 나란히 보기, 스와이프, 어니언 스킨 모드로 비교합니다.
-   **`HTML preview`(HTML 미리 보기)** — **`View all`(모두 보기)** 또는 통합 diff에서 작업 트리에 남아 있는 HTML 섹션은 항상 표시되는 파일 열기 컨트롤 옆에 **`Open in Orca Browser to the Side`(옆쪽 브라우저에서 열기)**(지구본 아이콘)를 표시합니다. 작업 트리의 HTML이 옆쪽 브라우저 분할에 열립니다. 삭제된 HTML과 커밋 전용 통합 화면에는 지구본 아이콘이 표시되지 않습니다.
-   **병합 충돌 UI** — 3방향 보기와 인라인 해결 기능을 제공합니다.
-   **파일 스테이징** — `Source Control`(소스 제어) 패널에서 수행합니다.
-   **`Show Whitespace`(공백 표시)** — diff를 검토할 때 스페이스, 탭, 기타 공백 문자를 표시합니다. diff 뷰어 작업 메뉴에서 켜거나 끕니다.
-   **`Collapse unchanged lines`(변경되지 않은 줄 접기)** — 파일 diff의 긴 문맥 영역을 선택적으로 접어 변경된 줄이 화면에 남도록 합니다. diff 편집기 작업 메뉴에서 켤 수 있으며 기본값은 꺼짐입니다.

## [범위 지정](/orca-docs-ko/docs/review/diff-viewer/#scoping)`Copy Anchor Link`(앵커 링크 복사)

diff는 기본적으로 작업 트리의 시작 참조에 대한 변경 사항을 표시합니다. diff 도구 모음에서 커밋, 브랜치 또는 기본 참조에 대한 비교로 전환할 수 있습니다.

## [`Word wrap`(자동 줄 바꿈)](/orca-docs-ko/docs/review/diff-viewer/#word-wrap)`Copy Anchor Link`(앵커 링크 복사)

diff 자동 줄 바꿈을 켜면 긴 줄이 줄 바꿈되어 가로 스크롤 없이 넓은 diff를 위에서 아래로 읽을 수 있습니다. 기본적으로 꺼져 있습니다. diff 편집기 헤더의 **`⋯`(더 보기)** 작업 메뉴에서 **`Word Wrap`(자동 줄 바꿈)**을 전환하거나 **`Settings → General → Editor and diffs → Diffs → Wrap lines in diffs`(설정 → 일반 → 편집기 및 diff → diff → diff에서 줄 바꿈)**에서 전역 기본값을 설정합니다. 두 컨트롤은 같은 설정을 공유하므로 편집기에서 전환하면 모든 위치에 적용됩니다.

`Collapse unchanged regions`(변경되지 않은 영역 접기)와 자동 줄 바꿈은 파일 diff에 적용되며, 결합 diff는 자체 파일 트리와 헝크 컨트롤을 유지합니다.

## [`File tree`(파일 트리)](/orca-docs-ko/docs/review/diff-viewer/#file-tree)`Copy Anchor Link`(앵커 링크 복사)

통합 diff에서는 헝크 옆에 접을 수 있는 파일 트리를 표시할 수 있습니다. 트리의 크기 조절 핸들을 드래그하거나 핸들에서 화살표 키를 사용하여 너비를 설정합니다. Shift를 누르면 조절 단위가 커지며, 크기는 세션 간에 기억됩니다. 통합 diff 도구 모음에서 트리를 접거나 표시할 수 있습니다.

## [키보드 단축키](/orca-docs-ko/docs/review/diff-viewer/#keyboard-shortcuts)`Copy Anchor Link`(앵커 링크 복사)

-   `F7` / `Shift+F7` — 활성 편집기의 다음/이전 변경 사항입니다.

## [다음 단계](/orca-docs-ko/docs/review/diff-viewer/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [`Annotate AI Diff`(AI diff에 주석 달기)](/orca-docs-ko/docs/review/annotate-ai-diff/) — 변경 묶음에 인라인 댓글을 남기고 하나의 수정 요청으로 모아 에이전트에 보냅니다.
-   [Orca에서 커밋 및 푸시](/orca-docs-ko/docs/review/commit-push/) — diff 검토를 마치면 변경 사항을 스테이징하고 커밋한 다음 풀 리퀘스트 또는 병합 요청을 엽니다.
