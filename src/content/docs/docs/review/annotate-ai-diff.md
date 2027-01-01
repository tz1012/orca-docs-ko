---
title: "AI 차이점에 주석 달기"
sourceUrl: https://orca.dev/docs/review/annotate-ai-diff
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca의 diff 뷰어에서 한 줄 또는 여러 줄로 된 변경 묶음에 인라인 댓글을 남기고, 줄에 연결된 하나의 일괄 요청으로 AI 에이전트에 보내 수정하도록 합니다.

Annotate AI Diff는 에이전트가 생성한 코드를 위한 Orca의 인라인 검토 루프입니다. AI가 생성한 변경 묶음의 어느 줄에나 댓글을 남긴 다음, 줄 번호를 복사하거나 컨텍스트를 전환하지 않고 하나의 일괄 요청으로 에이전트에 돌려보내 수정하도록 합니다.

![생성된 diff에 주석을 달고 줄 단위 메모를 하나의 일괄 요청으로 에이전트에 보냅니다](/orca-docs-ko/assets/mirror/ad5a9d29a4af7ebafd278ebc838df000050691bc5d92cf3307170eafde81c1df.jpg)

생성된 diff에 주석을 달고 줄 단위 메모를 하나의 일괄 요청으로 에이전트에 보냅니다.

## [댓글 남기기](/orca-docs-ko/docs/review/annotate-ai-diff/#leave-a-comment)`Copy Anchor Link`(앵커 링크 복사)

1.  diff의 아무 줄에 마우스를 올립니다. 거터에 **+**가 나타납니다. 여러 줄 범위에 주석을 달려면 인접한 줄을 가로질러 드래그하거나 선택 영역을 확장하면서 `Shift`를 누릅니다. Orca는 범위를 헝크 내부로 제한하고 선택한 줄 범위를 레이블로 표시합니다.
2.  **+**를 클릭하거나 줄에 커서를 둔 채 `c`를 누릅니다.
3.  피드백을 입력합니다. Markdown을 지원합니다.
4.  저장하려면 `Enter` 또는 `Cmd/Ctrl-Enter`, 새 줄을 입력하려면 `Shift-Enter`, 취소하려면 `Esc`를 누릅니다.

댓글은 정확한 줄에 고정됩니다. Orca은 편집 전반에 걸쳐 이를 추적하므로 diff가 이동하면 라인을 따릅니다.

## [일괄 요청 보내기](/orca-docs-ko/docs/review/annotate-ai-diff/#send-the-batch)`Copy Anchor Link`(앵커 링크 복사)

검토를 마쳤으면 diff 상단의 **`Send N notes`(메모 N개 보내기)**를 클릭합니다. Orca는 줄 위치가 연결된 모든 댓글로 하나의 프롬프트를 작성하고 작업 트리에서 사용할 수 있는 에이전트의 **`Send notes to`(메모 보낼 대상)** 메뉴를 엽니다. 변경 사항을 수정할 에이전트를 선택하거나 같은 메뉴에서 새 에이전트를 시작합니다.

**`Send review notes to agent`(에이전트에 검토 메모 보내기)**는 다른 키 조합과 충돌하지 않도록 기본적으로 단축키가 지정되어 있지 않습니다. [`Settings → Keyboard shortcuts`(설정 → 키보드 단축키)](/orca-docs-ko/docs/settings/)에서 지정하면 편집기에 포커스가 있을 때도 키보드에서 전송 메뉴를 열 수 있습니다.

## [일괄 처리하는 이유](/orca-docs-ko/docs/review/annotate-ai-diff/#why-batch)`Copy Anchor Link`(앵커 링크 복사)

한 번에 하나씩 댓글을 보내면 에이전트가 앞뒤로 흔들리게 됩니다. 일괄 처리는 피드백의 일관성을 유지합니다. 즉, 한 번의 사고, 한 번의 수정 통과 및 훨씬 더 높은 적중률을 제공합니다.

## [답글, 해결, 재검토](/orca-docs-ko/docs/review/annotate-ai-diff/#reply-resolve-re-review)`Copy Anchor Link`(앵커 링크 복사)

- 상담원이 수정한 후에도 댓글은 고정되어 있습니다. 이를 사용하여 수정 사항을 확인하세요.
- 스레드를 축소하려면 `Resolve`(해결)을 클릭하세요.
- `Send`(보내기)를 다시 누르면 해결되지 않은 댓글은 다음 일괄 처리에 포함됩니다.
