---
title: "동일한 작업으로 세 명의 에이전트와 경쟁하세요"
sourceUrl: https://orca.dev/docs/recipes/parallel-agents
checkedAt: "2026-12-30T01:03:35.465Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

동일한 프롬프트를 사용해 서로 격리된 Orca 작업 트리에서 Claude Code, Codex, Cursor CLI를 병렬로 실행하고, 변경 사항을 비교해 가장 나은 결과를 채택합니다.

격리된 Git 브랜치에서 에이전트 세 개에 같은 작업을 실행하고, diff를 나란히 비교하여 가장 우수한 구현을 배포합니다.

## [단계](/orca-docs-ko/docs/recipes/parallel-agents/#steps)`Copy Anchor Link`(앵커 링크 복사)

1.  같은 **`Branch from`(분기 기준)** 참조에서 작업 트리 세 개를 만듭니다(예: `fix-bug`, `fix-bug-2`, `fix-bug-3`).
2.  각 작업 트리에서 서로 다른 에이전트를 시작합니다. 예를 들어 Claude Code, Codex, Cursor CLI을 실행합니다.
3.  세 에이전트 모두에 같은 프롬프트를 보냅니다.
4.  사이드바의 [상태 표시기](/orca-docs-ko/docs/model/agents-sessions/#state-indicators)를 확인합니다(작업 중이면 회전 표시기, 사용자 응답 대기 중이면 황색 물음표, 완료되면 에메랄드색 점). [`Jump Palette`(이동 팔레트)](/orca-docs-ko/docs/model/quick-open/)를 사용해 작업 트리 사이를 이동합니다(기본적으로 macOS는 `Cmd-K`, Windows / Linux는 `Ctrl-K`). 각 작업 트리는 자체 창 레이아웃을 유지합니다.
5.  작업이 완료되면 각 diff를 검사합니다. 가장 우수한 접근 방식에 최종 수정 사항이 있다면 [`Annotate AI Diff`(AI diff에 주석 달기)](/orca-docs-ko/docs/review/annotate-ai-diff/)를 사용합니다.
6.  최종적으로 선택한 작업 트리에서 [커밋하고 푸시한 다음 PR을 엽니다](/orca-docs-ko/docs/review/commit-push/).
7.  나머지 두 작업 트리를 삭제하기 전에 유지하려는 커밋되지 않은 변경 사항을 검사합니다. 작업 트리를 삭제하면 폴더가 제거되고 병합된 브랜치도 삭제됩니다(병합되지 않은 브랜치는 검토를 위해 보존됩니다. [보존된 브랜치](/orca-docs-ko/docs/model/worktrees/#preserved-branches)를 참조합니다).

## [작동하는 이유](/orca-docs-ko/docs/recipes/parallel-agents/#why-it-works)`Copy Anchor Link`(앵커 링크 복사)

에이전트마다 서로 다른 실수를 합니다. 동일한 프롬프트를 병렬로 실행하면 순차적으로 재시도하는 것보다 빠르고, 결과가 다른 부분을 검토에 활용할 수 있습니다. 세 에이전트가 모두 일치하는 경우 변경 사항은 대개 단순하며, 결과가 갈리는 경우에는 세심하게 확인할 만한 경계 사례를 찾은 것입니다.

## [다음 단계](/orca-docs-ko/docs/recipes/parallel-agents/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [AI diff를 줄 단위로 검토](/orca-docs-ko/docs/recipes/review-ai-diff/) — 커밋 전에 최종 선택한 diff를 다듬습니다.
-   [오케스트레이션](/orca-docs-ko/docs/cli/orchestration/) — 작업이 서로 의존하는 경우 감독하에 여러 에이전트의 실행을 조율합니다.
