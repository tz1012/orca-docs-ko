---
title: "첫 번째 에이전트 3인 세션"
sourceUrl: https://orca.dev/docs/first-session
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

빈 Orca 창에서 시작해 격리된 git 작업 트리에서 코딩 에이전트 세 개를 병렬로 실행하고, 인라인 diff 검토 및 풀 리퀘스트 생성까지 진행합니다.

이 안내를 마치면 서로 다른 git 작업 트리에서 에이전트 세 개로 동일한 작업을 병렬 수행하고, 가장 좋은 diff를 인라인으로 검토하여 풀 리퀘스트 하나를 올리게 됩니다.

![각자의 작업 트리에서 나란히 실행되는 에이전트 세 개가 있는 분할 창](/orca-docs-ko/assets/mirror/f0e43a8034b02e4c8c4637ae3f03f878c75fdb1c00a9d356fffdb544ac0868dd.jpg)

각자의 작업 트리에서 나란히 실행되는 에이전트 세 개가 있는 분할 창

## [1\. 저장소 추가](/orca-docs-ko/docs/first-session/#1-add-a-repository)`Copy Anchor Link`(앵커 링크 복사)

사이드바 상단의 **`Add project`(프로젝트 추가)**를 클릭하고 로컬 git 체크아웃을 선택합니다. Orca는 저장소의 git 상태를 읽어 기본 브랜치를 모든 새 작업 트리의 시작점인 **기준 참조**로 사용합니다.

저장소 설정에서 언제든지 기준 참조를 변경할 수 있습니다.

## [2\. 작업 트리 만들기](/orca-docs-ko/docs/first-session/#2-create-a-worktree)`Copy Anchor Link`(앵커 링크 복사)

저장소 이름 옆의 **`+`(추가)**를 클릭합니다. 작업 이름을 입력합니다(예: `fix-login-race`. 비워 두면 Orca가 이름을 생성합니다).

![원클릭 작업공간 실행 프로그램 - 에이전트를 선택하거나 빈 터미널을 엽니다. 설정에서 기본값을 사용자 정의하세요.](/orca-docs-ko/assets/mirror/7d62fa63d6a3164539743fb590a6a5fe39ceec79479b56b43c070e595c1ec126.jpg)

원클릭 작업 공간 시작 관리자 - 에이전트를 선택하거나 빈 터미널을 엽니다. 설정에서 기본값을 맞춤설정하세요.

실행기는 **`Default agent`(기본 에이전트)**([`Settings → Agents`(설정 → 에이전트)](/orca-docs-ko/docs/settings/)에서 구성 가능)를 미리 선택하며, 일반 셸을 선호하면 **`Blank Terminal`(빈 터미널)**을 선택합니다.

**`Branch from`(분기 기준)** 참조를 확인합니다. 기본값은 기준 참조(`origin/main`)이며, 원하는 로컬 브랜치, 원격 브랜치 또는 커밋을 선택할 수도 있습니다. 제출하면 디스크에 실제 git 작업 트리를 생성하고 새 브랜치를 체크아웃한 다음 엽니다.

## [3\. 에이전트를 선택하세요](/orca-docs-ko/docs/first-session/#3-pick-an-agent)`Copy Anchor Link`(앵커 링크 복사)

워크스페이스 실행기에서 에이전트를 선택하거나 터미널 탭 표시줄의 **`New tab`(새 탭)** 메뉴를 열고 Claude Code, Codex, Cursor CLI 또는 다른 [지원 에이전트](/orca-docs-ko/docs/agents/supported/)를 선택하거나 검색합니다. Orca는 기존 CLI 로그인을 사용하여 작업 트리에서 에이전트를 실행합니다. 지원되는 에이전트는 [채팅 UI](/orca-docs-ko/docs/agents/native-chat/)에서도 열 수 있습니다. 설정 과정이나 **`Settings → Agents`(설정 → 에이전트)**에서 **`Chat`(채팅)**을 선택합니다.

에이전트가 목록에 표시되지 않나요?

먼저 일반 터미널에서 CLI를 설치하고 로그인한 다음 **`Settings → Agents`(설정 → 에이전트)**를 열고 **`Refresh`(새로고침)**를 클릭합니다. 바이너리가 `PATH` 외부에 있다면 해당 에이전트 행을 펼치고 **`Command`(명령)**에 전체 경로를 설정합니다.

## [4\. 같은 작업으로 세 명의 에이전트와 경쟁하세요](/orca-docs-ko/docs/first-session/#4-race-three-agents-on-the-same-task)`Copy Anchor Link`(앵커 링크 복사)

2단계와 3단계를 두 번 더 반복하여 같은 기준 참조에서 분기된 격리 작업 트리 세 개를 만듭니다.

- `fix-login-race` → Claude Code 에이전트
- `fix-login-race-2` → Codex 에이전트
- `fix-login-race-3` → Cursor CLI 에이전트

각 에이전트에 같은 프롬프트를 보냅니다. 에이전트마다 별도의 브랜치와 파일을 편집하므로 서로의 작업에 영향을 주지 않습니다.

## [5\. 작업 트리별 진행 상황 모니터링](/orca-docs-ko/docs/first-session/#5-monitor-progress-across-worktrees)`Copy Anchor Link`(앵커 링크 복사)

각 작업 트리는 고유한 탭 및 분할 레이아웃을 유지합니다. 사이드바의 [상태 표시기](/orca-docs-ko/docs/model/agents-sessions/#state-indicators)에서 작업 중(회전 표시), 사용자 응답 대기 중(황색 물음표), 완료(에메랄드색 점)인 에이전트를 확인합니다. 사이드바나 [Jump Palette](/orca-docs-ko/docs/model/quick-open/)(기본 단축키는 macOS에서 `Cmd-K`, Windows / Linux에서 `Ctrl-K`)로 작업 트리를 전환합니다. 작업 트리 내에서는 탭을 창 가장자리로 드래그하여 분할합니다. [탭, 창 및 분할 레이아웃](/orca-docs-ko/docs/model/tabs-panes-splits/)을 참조합니다.

## [6\. 최선의 결과를 검토하고 배포](/orca-docs-ko/docs/first-session/#6-review-the-winner-and-ship)`Copy Anchor Link`(앵커 링크 복사)

에이전트의 작업이 끝나면 각 작업 트리의 diff 보기를 열어 접근 방식을 비교합니다. 가장 좋은 솔루션에는 [Annotate AI Diff](/orca-docs-ko/docs/review/annotate-ai-diff/)로 인라인 댓글을 추가하고, 이를 하나의 수정 프롬프트로 모아 에이전트에 보냅니다.

diff를 검토한 결과 문제가 없으면 Orca에서 직접 커밋, 푸시, 풀 리퀘스트 생성을 진행합니다. [Orca에서 커밋 및 푸시](/orca-docs-ko/docs/review/commit-push/)를 참조합니다. 다른 두 작업 트리를 삭제하기 전에 보존할 만한 미커밋 작업을 확인합니다. 작업 트리를 삭제하면 폴더가 제거되고 병합된 경우 브랜치도 삭제됩니다(병합되지 않은 브랜치는 검토를 위해 유지됩니다. [보존된 브랜치](/orca-docs-ko/docs/model/worktrees/#preserved-branches) 참조).

## [다음 단계](/orca-docs-ko/docs/first-session/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [작업 트리](/orca-docs-ko/docs/model/worktrees/) — 백그라운드 생성, 공유 디렉터리, `.worktreeinclude` 및 정리 규칙을 알아봅니다.
-   [Chat UI](/orca-docs-ko/docs/agents/native-chat/) — 구조화된 대화 기록, 인라인 시각 자료, 대기열에 추가된 후속 요청 및 Plan 모드를 사용합니다.
-   [Annotate AI Diff](/orca-docs-ko/docs/review/annotate-ai-diff/) — 커밋 전 줄 단위 검토 과정을 개선합니다.
-   [Orca 실행 방법](/orca-docs-ko/docs/ways-to-run/) — 에이전트를 SSH 호스트, Remote Orca Server 또는 클라우드 VM으로 옮깁니다.
