---
title: "AI 차이점을 한 줄씩 검토합니다."
sourceUrl: https://orca.dev/docs/recipes/review-ai-diff
checkedAt: "2026-12-29T01:04:14.988Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca에서 간결한 줄 단위 검토 절차를 따릅니다. 변경된 부분을 살펴보고 문제를 인라인으로 표시한 다음, 주석을 하나의 프롬프트로 묶어 에이전트에 보내고 수정 결과를 확인합니다.

이 과정을 반복하면서 AI가 생성한 변경 사항을 변경 묶음(hunk)별로 검사하고, 피드백을 하나의 수정 요청으로 묶어 보내고, 모든 수정 사항을 커밋 전에 확인합니다.

## [단계](/orca-docs-ko/docs/recipes/review-ai-diff/#steps)`Copy Anchor Link`(앵커 링크 복사)

1.  작업 트리의 [diff 뷰어](/orca-docs-ko/docs/review/diff-viewer/)를 엽니다.
2.  변경된 파일 각각을 검토합니다. 각 변경 묶음에서 변경 사항이 필요한지, 최소한의 변경인지, 주변 코드와 일관되는지 확인합니다.
3.  [`Annotate AI Diff`(AI diff에 주석 달기)](/orca-docs-ko/docs/review/annotate-ai-diff/)를 사용해 수정할 부분에 인라인 댓글을 남깁니다(줄 위에 마우스를 올려 **`+`(추가)**를 클릭하거나 `c` 키를 누릅니다).
4.  diff를 모두 훑어보면 상단에서 **`Send to agent`(에이전트에 보내기)**를 클릭한 다음 **`Send notes to`(메모 보내기)** 메뉴에서 대상 에이전트를 선택합니다(같은 메뉴에서 새 에이전트를 시작할 수도 있습니다). Orca가 해결되지 않은 댓글을 모두 해당 줄에 연결된 하나의 프롬프트로 묶습니다.
5.  에이전트가 수정하는 동안 확인합니다. [상태 표시기](/orca-docs-ko/docs/model/agents-sessions/#state-indicators)는 작업 중에 **회전 표시기**, 사용자 입력이 필요할 때 **황색 물음표**, 완료 시 **에메랄드색 점**을 표시합니다.
6.  작업이 끝나면 diff를 다시 엽니다. 댓글은 해당 줄에 계속 고정되어 있습니다. 수정된 항목은 해결 처리하고 아직 남아 있는 항목에는 후속 댓글을 남깁니다.
7.  diff에 문제가 없을 때까지 반복한 다음 [커밋하고 푸시](/orca-docs-ko/docs/review/commit-push/)합니다.

## [다음 단계](/orca-docs-ko/docs/recipes/review-ai-diff/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [`Annotate AI Diff`(AI diff에 주석 달기)](/orca-docs-ko/docs/review/annotate-ai-diff/) — 여러 줄 범위에 댓글 달기, 키보드 단축키, 댓글 스레드 해결을 다룹니다.
-   [작성자 표시](/orca-docs-ko/docs/review/attribution/) — diff에서 에이전트가 작성한 줄과 직접 편집한 줄을 확인합니다.
