---
title: "기여"
sourceUrl: https://orca.dev/docs/review/attribution
checkedAt: "2026-12-30T01:03:35.465Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca의 diff 뷰어에서 코드 각 줄이 AI와 사람 중 누구에게서 비롯됐는지 추적하여, AI가 생성한 변경 사항을 중심으로 코드 검토와 감사를 수행합니다.

Orca은 에이전트가 수정한 것으로 확인된 모든 줄의 출처를 추적하므로, diff를 읽을 때 사람이 작성한 줄과 AI가 작성한 줄을 한눈에 구분할 수 있습니다.

## [작동 방식](/orca-docs-ko/docs/review/attribution/#how-it-works)`Copy Anchor Link`(앵커 링크 복사)

에이전트가 도구를 통해 파일에 쓸 때 Orca은 범위를 기록합니다. diff 뷰어는 홈통에 미묘한 마커를 사용하여 AI에서 생성된 선을 렌더링합니다. AI 코드 위에 사람이 편집하면 속성이 다시 사람에게 돌아갑니다.

## [중요한 이유](/orca-docs-ko/docs/review/attribution/#why-it-matters)`Copy Anchor Link`(앵커 링크 복사)

- PR의 어떤 부분을 추가로 조사해야 하는지 알 수 있습니다.
- 보안 및 규정 준수 감사를 통해 AI로 작성된 코드와 사람이 작성한 코드를 분리할 수 있습니다.
- 검토 속도가 빨라집니다. 직접 작성한 코드를 다시 읽을 필요가 없습니다.

## [범위](/orca-docs-ko/docs/review/attribution/#scope)`Copy Anchor Link`(앵커 링크 복사)

작성자 표시 정보는 Orca 로컬에만 저장되며 Git에 커밋되지 않습니다.

## [다음 단계](/orca-docs-ko/docs/review/attribution/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [diff 뷰어](/orca-docs-ko/docs/review/diff-viewer/) — 통합 diff, 이미지 diff, 접을 수 있는 변경되지 않은 영역을 검사합니다.
-   [`Annotate AI Diff`(AI diff에 주석 달기)](/orca-docs-ko/docs/review/annotate-ai-diff/) — 인라인 검토 댓글을 남기고 한 번에 에이전트로 보냅니다.
