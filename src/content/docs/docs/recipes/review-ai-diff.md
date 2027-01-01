---
title: "AI 차이점을 한 줄씩 검토합니다."
sourceUrl: https://orca.dev/docs/recipes/review-ai-diff
checkedAt: "2027-01-01T00:56:57.817Z"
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
2.  변경된 각 파일을 검토합니다. 각 변경 구간에서 변경이 필요한지, 최소한의 변경인지, 주변 코드와 일치하는지 확인합니다.
3.  [AI diff 주석 달기](/orca-docs-ko/docs/review/annotate-ai-diff/)(줄에 마우스를 올리고 **`+`**를 클릭하거나 `c`을 누름)로 수정이 필요한 부분에 인라인 댓글을 남깁니다.
4.  diff 검토를 마쳤으면 상단의 **`Send N notes`(메모 N개 보내기)**를 클릭한 다음 **`Send notes to`(메모 보낼 대상)** 메뉴에서 대상 에이전트를 선택합니다(또는 같은 메뉴에서 새 에이전트를 시작합니다). Orca는 해결되지 않은 모든 댓글을 줄 위치가 연결된 하나의 프롬프트로 묶습니다.
5.  에이전트의 수정 작업을 확인합니다. [상태 표시기](/orca-docs-ko/docs/model/agents-sessions/#state-indicators)는 작업 중에 **스피너**, 사용자 입력이 필요한 경우 **황색 물음표**, 완료되면 **에메랄드색 점**을 표시합니다.
6.  완료되면 diff를 다시 엽니다. 댓글은 해당 줄에 계속 고정됩니다. 수정된 항목은 해결하고 미해결 항목은 후속 댓글을 남깁니다.
7.  diff가 정리될 때까지 반복한 후 [커밋 및 푸시](/orca-docs-ko/docs/review/commit-push/)합니다.

## [다음 단계](/orca-docs-ko/docs/recipes/review-ai-diff/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [`Annotate AI Diff`(AI diff에 주석 달기)](/orca-docs-ko/docs/review/annotate-ai-diff/) — 여러 줄 범위에 댓글 달기, 키보드 단축키, 댓글 스레드 해결을 다룹니다.
-   [작성자 표시](/orca-docs-ko/docs/review/attribution/) — diff에서 에이전트가 작성한 줄과 직접 편집한 줄을 확인합니다.
