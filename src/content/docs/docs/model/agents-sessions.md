---
title: "에이전트 및 세션"
sourceUrl: https://orca.dev/docs/model/agents-sessions
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca 워크트리와 원격 서버 전반에서 CLI 에이전트 상태 표시기, 자율 실행 기본값, 재시작 칩, 세션 수명 주기를 추적합니다.

`agent session`(에이전트 세션)은 하나의 작업 트리에 있는 하나의 터미널에서 실행되는 하나의 CLI 에이전트입니다. Orca은 수명 주기를 추적하므로 확인하기 위해 각 탭을 클릭할 필요 없이 어떤 세션이 작동 중이고 어떤 세션이 유휴 상태인지 항상 알 수 있습니다.

![모든 작업 트리 카드에 표시되는 인라인 에이전트 상태 — 작업 중에는 회전 표시, 사용자 응답 대기 중에는 황색 물음표, 완료 시에는 에메랄드색 점](/orca-docs-ko/assets/mirror/f5d2c9fee6ee0b82fc893ed1a8eb54ff5bc32cd983d7083a3e6e7083ccec8a7e.jpg)

모든 작업 트리 카드에 표시되는 인라인 에이전트 상태 — 작업 중에는 회전 표시, 사용자 응답 대기 중에는 황색 물음표, 완료 시에는 에메랄드색 점

## [상태 표시기](/orca-docs-ko/docs/model/agents-sessions/#state-indicators) `Copy Anchor Link`(앵커 링크 복사)

에이전트 탭과 작업 트리 행은 다음과 같은 공통 상태 기호를 사용합니다.

-   `Spinner`(스피너) — 작업 중
-   `Amber question mark`(황갈색 물음표) — 사용자 응답 대기 중(권한 또는 입력 필요). 사이드바의 `Needs You`(사용자 확인 필요) 수도 같은 기호를 사용합니다.
-   `Emerald check`(에메랄드색 확인 표시, 대시보드) 또는 `emerald dot`(에메랄드색 점, 사이드바) — 완료 또는 조용히 활성 상태
-   `Red dot`(빨간색 점) — 차단됨, 중단됨 또는 실패
-   `Gray dot`(회색 점) — 유휴 상태
-   `No indicator`(표시기 없음) — 일반 셸이며 인식된 에이전트 CLI가 아님

상태는 터미널의 OSC 제목 시퀀스와 에이전트 후크에서 감지하며, Claude Code, Codex 및 여러 다른 에이전트가 이를 내보냅니다.

## [Agent Dashboard](/orca-docs-ko/docs/model/agents-sessions/#agent-dashboard) `Copy Anchor Link`(앵커 링크 복사)

Agent Dashboard는 신규 사용자에게 더 이상 제공되지 않는 실험 기능입니다. 이미 켠 경우 Orca은 왼쪽 사이드바에 워크트리 전반의 에이전트를 보여 주는 칸반인 `Agent Dashboard`(에이전트 대시보드) 항목을 표시합니다. 기능이 켜져 있는 동안 스위치는 `Settings → Experimental → Agent Dashboard`(설정 → 실험 기능 → 에이전트 대시보드)에 남아 있습니다. 기능을 끄면 다음에 Settings를 열 때 스위치가 사라집니다.

[`Settings → Keyboard shortcuts`(설정 → 키보드 단축키)](/orca-docs-ko/docs/settings/#shortcuts)에서 **`Toggle agent dashboard`(에이전트 대시보드 표시 전환)**에 키보드 단축키를 지정할 수 있습니다. 기본 단축키는 없으며 터미널, 편집기 또는 브라우저 탭에 포커스가 있을 때도 작동합니다.

### [열](/orca-docs-ko/docs/model/agents-sessions/#columns) `Copy Anchor Link`(앵커 링크 복사)

-   **`Needs You`(사용자 응답 필요)** — 권한 승인 또는 질문에 대한 답변을 기다립니다.
-   **`Working`(작업 중)** — 작업을 실행 중입니다.
-   **`Done`(완료)** — 완료되어 아직 검토가 필요할 수 있는 세션입니다.
-   **`Idle`(유휴)** — 약 30분 동안 완료를 보고하지 않은 조용한 에이전트입니다. 보드에서 **기본적으로 숨겨집니다**. 창 내부 또는 팝아웃 화면의 대시보드 **`Board settings`(보드 설정)**(톱니바퀴)에서 **`Show idle agents`(유휴 에이전트 표시)**를 켭니다. 전역 Experimental(실험 기능) 설정에서는 변경할 수 없습니다. 창 내부와 팝아웃은 동기화됩니다.

대시보드 카드는 SSH 워크스페이스와 페어링된 [원격 Orca 서버](/orca-docs-ko/docs/remote-servers/)에 호스트 배지를 표시합니다. 배지에 마우스를 올리거나 포커스를 맞추면 `SSH host · devbox`(SSH 호스트 · devbox) 또는 `Remote Orca host · build-host`(원격 Orca 호스트 · build-host)처럼 저장된 호스트 이름을 볼 수 있습니다. 로컬 워크스페이스에는 호스트 배지가 표시되지 않습니다.

### [`Open as`(다음으로 열기)](/orca-docs-ko/docs/model/agents-sessions/#open-as) `Copy Anchor Link`(앵커 링크 복사)

사이드바 옆의 **`In-window`(창 내부)** 보드 또는 별도 창의 **`Pop-out`(팝아웃)**으로 엽니다.

### [검색 및 필터](/orca-docs-ko/docs/model/agents-sessions/#search-and-filters) `Copy Anchor Link`(앵커 링크 복사)

보드 도구 모음에는 다음 항목이 있습니다.

-   **`Search`(검색)** — 작업 트리, 프로젝트 또는 에이전트 이름으로 검색합니다. 쿼리나 필터가 활성화되면 결과 수가 표시됩니다.
-   **`Filter`(필터)** — **`Project`(프로젝트)**, **`Workspace status`(작업 공간 상태)** 및 **`PR / MR status`(PR/MR 상태)**를 다중 선택합니다. 상태는 `Open`(열림), `Draft`(초안), `Merged`(병합됨), `Closed`(닫힘), `No review`(리뷰 없음)입니다.
-   제거 가능한 필터 칩과 **`Clear all filters`(모든 필터 지우기)**를 제공합니다.

### [카드](/orca-docs-ko/docs/model/agents-sessions/#cards) `Copy Anchor Link`(앵커 링크 복사)

-   `Header`(헤더) — 에이전트 아이콘, 세션의 **대화 이름**(변경한 이름, 생성된 제목, AI Vault/에이전트 세션 제목 또는 워크트리 이름 대체값), 상태 기호
-   `Preview`(미리 보기) — 가능한 경우 마지막 사용자/에이전트 메시지, 그렇지 않으면 작업 요약
-   `Footer`(바닥글) — 프로젝트 아이콘, 워크트리 이름(헤더에 이미 세션 이름이 표시된 경우), 경과 시간, 그리고 있는 경우 캐시된 검토 상태. 워크스페이스 상태는 도구 모음 필터에만 유지되며 카드에는 워크트리별 상태 점이 더 이상 표시되지 않습니다.
-   `Needs You`(사용자 확인 필요) 카드는 황갈색으로 표시되고 보류 중인 질문 요약을 보여 줄 수 있습니다. `Done`(완료) 카드는 녹색으로 표시됩니다. 다른 상태는 중립색으로 유지되어 색상이 표시된 카드가 확인할 항목임을 나타냅니다.
-   카드를 클릭하면 페어링된 [원격 Orca 서버](/orca-docs-ko/docs/remote-servers/)의 에이전트를 포함해 해당 에이전트의 라이브 터미널을 open/focus합니다. 미리 보기는 에이전트를 실행하는 호스트에서 가져옵니다.
-   중첩된 Codex/Claude 하위 에이전트는 상위 행 아래에 확장 가능한 하위 항목으로 나타날 수 있습니다.

실험적 보드를 끈 상태에서도 작업 트리 카드에 동일한 아이콘이 있는 에이전트 행이 인라인으로 표시됩니다. 상태 표시기가 보이지 않으면 해당 세션의 에이전트 CLI를 Orca가 인식하지 못하는 것입니다. 바이너리를 직접 입력하는 대신 터미널 탭 표시줄의 **`New tab`(새 탭)** 메뉴에서 에이전트 선택기를 통해 시작합니다.

## [실행 기본값](/orca-docs-ko/docs/model/agents-sessions/#launch-defaults) `Copy Anchor Link`(앵커 링크 복사)

기본적으로 Orca는 지원 CLI를 권한 우회 플래그와 함께 실행합니다. `--dangerously-skip-permissions`(Claude), `--dangerously-bypass-approvals-and-sandbox`(Codex), `--yolo`(Gemini) 및 선택기의 각 기타 에이전트에 해당하는 플래그입니다. 따라서 일반적인 도구 호출 때문에 백그라운드 작업이 중단되지 않습니다. 작업 트리는 격리된 git 체크아웃이며 보안 샌드박스는 아니므로 에이전트는 여전히 사용자 계정의 파일 및 네트워크 접근 권한을 공유합니다.

사용자 지정하지 않은 모든 에이전트의 실행 권한을 **`Ask for approval`(승인 요청)**, **`Approve for me`(대신 승인)**(지원되는 경우), **`Full access`(전체 액세스)** 간에 전환하려면 **`Settings → Agents → Permissions`(설정 → 에이전트 → 권한)**을 엽니다. 개별 에이전트의 설정을 재정의하려면 **`Settings → Agents`(설정 → 에이전트)**에서 해당 행을 펼치고 **`Command`(명령)** 또는 **`Arguments`(인수)**를 편집합니다. Orca는 이후 실행에서도 재정의한 설정을 유지하며 **`Reset`(재설정)**으로 배포된 기본값을 복원합니다. [지원 에이전트 → 기본 권한](/orca-docs-ko/docs/agents/supported/#permissions-default)을 참조합니다.

## [재시작 칩](/orca-docs-ko/docs/model/agents-sessions/#restart-chip) `Copy Anchor Link`(앵커 링크 복사)

에이전트가 정상 종료되거나 충돌로 종료되면 탭에 `Restart`(재시작) 칩이 표시됩니다. 한 번 클릭하면 같은 작업 디렉터리에서 같은 에이전트가 복원됩니다. Codex의 재시작 칩은 현재 계정도 유지합니다([Codex 계정 핫스왑](/orca-docs-ko/docs/agents/codex-hot-swap/) 참조).

## [세션 수명 주기](/orca-docs-ko/docs/model/agents-sessions/#session-lifecycle) `Copy Anchor Link`(앵커 링크 복사)

1.  **실행** — 터미널 탭 표시줄의 **`New tab`(새 탭)** 메뉴에 있는 에이전트 선택기에서 에이전트를 선택하면 Orca는 CLI를 시작합니다.
2.  **작업** — OSC 제목으로 상태가 갱신되며 터미널 출력이 스크롤되고 검색, 복사 및 Ghostty 테마를 지원합니다.
3.  **유휴** — Orca는 작업 중에서 유휴 상태로 전환되는 것을 감지하고 [에이전트 작업 완료 알림](/orca-docs-ko/docs/notifications/)을 보냅니다.
4.  **종료** — 프로세스가 끝나면 `Restart`(재시작) 칩이 나타납니다.

정확한 감지 규칙은 [Orca CLI](/orca-docs-ko/docs/cli/overview/)의 `terminal wait --for tui-idle` 명령을 참조합니다.
