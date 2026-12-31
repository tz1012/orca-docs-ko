---
title: "에이전트 최대 절전 모드"
sourceUrl: https://orca.dev/docs/agents/hibernation
checkedAt: "2026-12-31T01:04:59.473Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca이 설정된 비활성 시간 이후 유휴 백그라운드 에이전트 터미널을 일시 중지하고, 사용자가 돌아오면 같은 세션을 자동으로 재개하도록 합니다.

수십 개의 작업 트리를 열어 두면 유휴 에이전트가 쌓입니다. 에이전트마다 모델 세션을 메모리에 유지하는 활성 PTY 하나를 사용합니다. 에이전트 최대 절전 모드를 사용하면 작업을 마친 뒤 충분히 오랫동안 건드리지 않은 터미널을 Orca이 조용히 중지하고, 해당 에이전트의 탭으로 돌아왔을 때 같은 세션을 재개합니다.

실험적 기능

에이전트 최대 절전 모드는 기본적으로 꺼져 있습니다. 안전 모델을 계속 조정하고 있는 동안 `Settings → Experimental → Put idle agents to sleep`(설정 → 실험적 기능 → 유휴 에이전트를 절전 상태로 전환)에서 이를 활성화합니다.

## [최대 절전 대상](/orca-docs-ko/docs/agents/hibernation/#what-gets-hibernated)`Copy Anchor Link`(앵커 링크 복사)

Orca은 다음 `all`(모두) 해당하는 경우에만 에이전트 터미널을 최대 절전 모드로 전환합니다.

-   에이전트가 **`done`(완료)** 상태입니다. 마지막 턴을 마쳤으며 입력을 기다리고 있지 않습니다.
-   터미널 탭이 화면에 표시되지 않습니다. 활성 탭, 다른 분할 그룹에 표시된 탭, `Activity`(활동) 페이지에 표시된 터미널은 대상이 아닙니다. 활성 작업 트리의 다른 탭은 최대 절전 모드로 전환될 수 있습니다.
-   에이전트가 완료된 뒤 키 입력을 받지 않았습니다.
-   에이전트가 [재개 가능한 세션](/orca-docs-ko/docs/agents/session-history/)을 지원하는 Claude, Codex, Gemini, Antigravity, OpenCode, Pi, MiMo Code, Droid, Grok, Devin 또는 OMP 중 하나입니다.
-   구성된 유휴 시간(기본값 30분) 이상 유휴 상태입니다.
-   현재 터미널을 제어하는 모바일 세션이 없습니다.
-   아직 확정되지 않은 [오케스트레이션](/orca-docs-ko/docs/cli/orchestration/) Dispatch(`pending`, `dispatched` 또는 알 수 없음)가 없습니다. 런타임에서 `completed`, `failed` 또는 `circuit_broken` 상태를 확인하면 다시 절전할 수 있습니다.
-   패널에 활성 하위 에이전트 또는 팀원 목록이 남아 있지 않습니다. 하위 항목이 연결된 상태라면 제공자가 보고한 "완료" 상태만으로는 충분하지 않습니다.

검사 중 하나라도 통과하지 못한 터미널은 계속 실행됩니다. 각 에이전트 패널을 개별적으로 검사하고 최대 절전 모드로 전환하므로, 같은 작업 트리의 다른 패널이나 탭이 계속 실행되는 동안 작업을 마친 패널만 절전할 수 있습니다.

수동 절전은 작업 트리 전체를 한 번에 중지한다는 점에서 다릅니다. 사이드바에서 작업 트리를 절전하며, 중첩된 하위 항목이 있으면 **`Sleep → With Descendants`(절전 → 하위 항목 포함)**를 사용합니다. [작업 트리](/orca-docs-ko/docs/model/worktrees/)를 참조합니다. 수동 절전은 재개 가능한 **`finished`(완료됨)** 및 **`interrupted`(중단됨)** 세션을 유지하므로 작업 트리를 다시 열 때 같은 재개 플래그로 다시 실행할 수 있습니다. 패널이 더 이상 활성 상태가 아니라는 이유만으로 해당 세션 기록을 지우지는 않습니다.

## [유휴 시간 조정](/orca-docs-ko/docs/agents/hibernation/#tuning-the-idle-window)`Copy Anchor Link`(앵커 링크 복사)

`Put idle agents to sleep`(유휴 에이전트를 절전 상태로 전환) 토글 아래의 `Sleep after`(절전 전 대기 시간)는 작업을 완료한 백그라운드 에이전트를 Orca이 일시 중지하기까지 기다리는 유휴 시간(분)을 설정합니다.

- 기본값: `30 minutes`(30분).
- 범위: `1 minute`(1분)~`24 hours`(24시간).
- 시계는 에이전트의 마지막 `done` 업데이트부터 시작됩니다. 키 입력, 새 출력 또는 에이전트의 터미널 탭으로 돌아가면 재설정됩니다.

창을 길게 사용하면 일시 중지 횟수가 줄어들어 메모리가 절약됩니다. 창이 짧을수록 더 적극적으로 일시 중지되지만 다음에 다시 전환할 때 다시 시작하는 데 비용이 듭니다.

## [절전 중인 작업 트리 찾기](/orca-docs-ko/docs/agents/hibernation/#finding-sleeping-worktrees)`Copy Anchor Link`(앵커 링크 복사)

사이드바 필터 메뉴에서 절전 중인 작업 트리를 표시할지 선택합니다. 자주 숨긴다면 [`Settings → Keyboard shortcuts`(설정 → 단축키)](/orca-docs-ko/docs/settings/)에서 **`Toggle Sleeping Workspaces`(절전 작업공간 표시 전환)**에 단축키를 지정하여 필터 메뉴를 열지 않고 표시하거나 숨길 수 있습니다.

## [재개](/orca-docs-ko/docs/agents/hibernation/#resuming)`Copy Anchor Link`(앵커 링크 복사)

최대 절전 상태인 에이전트의 탭으로 돌아오면 Orca은 [에이전트 세션 기록](/orca-docs-ko/docs/agents/session-history/)에서 사용하는 것과 같은 재개 플래그(`claude --resume <id>`, `codex resume <id>` 등)로 에이전트 CLI를 다시 실행합니다. 따라서 대화, 작업 디렉터리, 제공자 세션이 중단된 지점부터 이어집니다. 별도로 클릭할 항목은 없습니다. 터미널을 다시 전경으로 가져오는 과정에서 자동으로 재개됩니다.

또한 재개는 Orca이 처음 에이전트를 열 때 캡처된 시작 명령, 인수 및 개인 환경을 재사용합니다.

어떤 이유로든 에이전트 CLI가 세션을 재개할 수 없는 경우(기록이 삭제되었거나 공급자가 세션 ID를 교체함) 터미널이 새로운 프롬프트로 열리고 이전 기록은 에이전트의 세션 기록에서 계속 사용할 수 있습니다.

## [제한 사항](/orca-docs-ko/docs/agents/hibernation/#limitations)`Copy Anchor Link`(앵커 링크 복사)

목록에 있는 재개 가능한 에이전트만 최대 절전 모드로 전환됩니다. Cursor CLI, Hermes, Copilot, Trae 및 재개할 수 없는 다른 터미널은 계속 실행됩니다.

## [다음 단계](/orca-docs-ko/docs/agents/hibernation/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [에이전트 세션 기록](/orca-docs-ko/docs/agents/session-history/) — Orca이 최대 절전 모드로 전환하지 않은 세션을 포함해 이전 세션을 수동으로 재개합니다.
-   [Codex 계정 핫스왑](/orca-docs-ko/docs/agents/codex-hot-swap/) — 세션을 다시 시작하지 않고 활성 Codex 로그인을 전환합니다. 최대 절전 모드와 함께 사용할 수 있습니다.
