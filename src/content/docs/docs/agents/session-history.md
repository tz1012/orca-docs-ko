---
title: "에이전트 세션 기록"
sourceUrl: https://orca.dev/docs/agents/session-history
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca의 사이드바에서 이전 Claude, Codex, Antigravity, Muse Code, Cursor, Gemini 및 기타 에이전트 세션을 탐색하고, 여러 컴퓨터에 걸쳐 검색하고, 재개합니다.

Orca은 지원 에이전트 CLI가 남긴 온디스크 세션 기록을 스캔하여 `Agent Session History`(에이전트 세션 기록)이라는 오른쪽 사이드바 패널에 나열합니다. 이전 세션을 선택하고 `Resume`(재개)를 클릭하면 Orca가 새 터미널에서 에이전트의 재개 명령을 실행합니다. 동일한 `cwd`, 동일한 세션 ID, 수동 `--resume` 플래그 랭글링이 없습니다.

## [`Threads view`(스레드 보기)](/orca-docs-ko/docs/agents/session-history/#threads-view)`Copy Anchor Link`(앵커 링크 복사)

왼쪽 사이드바에 스레드와 작업공간을 함께 표시하려면 **`Settings → Experimental → Unified sidebar`(설정 → 실험적 기능 → 통합 사이드바)**를 켭니다. 신규 사용자의 경우 기본적으로 켜져 있습니다. 사이드바에서 **`Threads`(스레드)**와 **`Workspaces`(작업공간)** 보기를 전환합니다. **`New`(새로 만들기)**에서 프로젝트를 선택하지 않고 에이전트 또는 봇과 채팅을 시작하거나 호스트와 프로젝트를 먼저 선택할 수 있습니다.

스레드를 마우스 오른쪽 버튼으로 클릭하고 **`Snooze`(일시 보류)**를 선택하여 미리 지정된 시간 또는 사용자 지정 시간 동안 보류하거나, 작업이 끝나면 **`Mark as done`(완료로 표시)**을 선택합니다. 보류한 스레드를 다시 활성화하거나 완료한 스레드의 완료 표시를 해제할 수 있습니다. 프로젝트에 속하지 않은 스레드도 삭제할 수 있습니다. 스레드는 실험적 기능입니다. 검색 가능한 디스크 대화 기록과 재개 명령이 필요하면 아래의 Agent Session History(에이전트 세션 기록)를 사용합니다.

## [패널 열기](/orca-docs-ko/docs/agents/session-history/#open-the-panel)`Copy Anchor Link`(앵커 링크 복사)

오른쪽 사이드바를 열고 `Agents`(에이전트) 탭으로 전환하세요. 패널 헤더에는 "에이전트 세션 기록"이 표시됩니다.

헤더에는 `12 shown · 47 recent`과 같은 개수와 검색창이 표시됩니다. 세션 제목, 작업 디렉터리, 분기, 모델을 기준으로 필터링하거나 대화의 텍스트 미리보기를 입력하세요.

Session History는 연결된 다른 컴퓨터와 페어링된 Orca Servers(서버)의 인덱싱된 대화 기록도 검색할 수 있습니다. 검색할 컴퓨터에 대해 **`Search inside sessions`(세션 내부 검색)**를 **`Settings → Agent Session Search`(설정 → 에이전트 세션 검색)**에서 켜거나 **`Enable everywhere`(모든 컴퓨터에서 활성화)**를 사용합니다. 컴퓨터가 오프라인이거나 인덱싱 액세스를 허용하지 않은 경우 Orca가 호스트 범위 알림을 표시합니다. 검색 가능한 데이터는 각 컴퓨터에 유지되며, 로컬 패널에서는 인덱스에 추가되지 않은 세션도 계속 찾아볼 수 있습니다.

스크립트와 터미널 워크플로에서는 패널을 열지 않고 같은 인덱스를 조회하려면 [`orca search`](/orca-docs-ko/docs/cli/reference/#session-search)을 사용합니다.

## [범위](/orca-docs-ko/docs/agents/session-history/#scope)`Copy Anchor Link`(앵커 링크 복사)

패널 상단의 범위 토글은 표시되는 세션을 결정합니다.

- `Workspace`(작업 공간) — 활성 작업 공간 컨텍스트에 따라 현재 작업 공간 또는 작업 트리의 세션입니다.
- `Project`(프로젝트) — 활성 Orca 프로젝트를 확인하는 세션입니다.
- `All`(모두) — 이 머신의 모든 에이전트에서 발견된 모든 세션 Orca입니다.

원격 작업 공간은 로컬 기록을 찾아볼 수 있지만 재개 작업은 로컬 작업 공간에서만 실행됩니다. Orca은 활성 작업 트리가 원격일 때 패널에서 이를 알려줍니다.

## [보기 옵션](/orca-docs-ko/docs/agents/session-history/#view-options)`Copy Anchor Link`(앵커 링크 복사)

검색 상자 옆의 보기 옵션 메뉴에서 검색할 에이전트와 세션 그룹화 방식을 제어합니다.

-   **`Agents`(에이전트)** — 개별 CLI(Claude, Codex, Muse Code, Hermes, Pi, OMP, Prime Agent, Cursor, Gemini, Antigravity, Rovo Dev, Copilot, OpenCode, Grok, OpenClaw, Devin, Droid, Kimi, Kiro, CodeBuddy, ZCode, Qoder)를 켜거나 끕니다. 비활성화된 에이전트는 스캔에서 건너뜁니다. `Agents`(에이전트) 헤더의 **`Select all`(모두 선택)** / **`Clear`(지우기)**를 사용하면 모든 에이전트를 한 번에 전환할 수 있습니다. **`Clear`(지우기)**는 아무것도 선택하지 않은 상태로 만들어 긴 목록의 선택을 일일이 해제하지 않고 원하는 CLI만 켤 수 있게 합니다. 선택 항목이 비어 있으면 일반적인 빈 필터 메시지 대신 **`No agents selected`(선택된 에이전트 없음)**가 표시됩니다.
-   **`Group`(그룹)** — `Project`, `Folder`(`cwd`마다 헤더 하나) 또는 `Agent`(CLI마다 헤더 하나)로 그룹화합니다.
-   **`Hide empty sessions`(빈 세션 숨기기)** — 기록된 메시지가 없는 세션을 제외합니다.

세션 목록 위의 정렬 컨트롤을 사용해 탐색 결과를 **`Last updated`(최근 업데이트순)** 또는 **`Created`(생성순)**으로 정렬합니다. 검색 중에는 이 컨트롤에서 **`Most relevant`(관련도순)** 또는 **`Newest`(최신순)**을 선택할 수 있습니다. 관련도가 같은 결과는 더 최신 세션을 먼저 표시합니다. 검색 정렬은 탐색 정렬과 별도로 기억됩니다. 검색이 스캔 한도에 도달하면 결과 아래의 **`Show more`(더 보기)**를 선택해 더 이전 범위까지 검색합니다.

## [세션 재개](/orca-docs-ko/docs/agents/session-history/#resume-a-session)`Copy Anchor Link`(앵커 링크 복사)

세션 행을 클릭하면 작업 디렉터리, 브랜치, 모델, 메시지 수, **`First prompt`(첫 번째 프롬프트)**, 최신 대화 차례 등 세부 정보가 열립니다. 세부 정보를 펼치면 **`First prompt`(첫 번째 프롬프트)**가 대화 기록에서 잘리지 않은 첫 사용자 메시지를 불러옵니다(목록 행에는 검색용 짧은 미리 보기만 유지됩니다). 해당 카드의 **`Copy`(복사)**를 사용하면 전체 요청을 클립보드에 넣을 수 있어 로그를 다시 열지 않고도 긴 프롬프트를 재사용할 때 유용합니다. 활성화된 세션 행을 작업 공간으로 끌어 재개할 수도 있습니다. 행의 작업에서 다음을 수행할 수 있습니다.

-   **`Resume`(재개)** — 세션의 `cwd`에서 새 터미널을 열고 에이전트의 재개 명령(예: `claude --resume <id>`, `codex resume <id>`, `muse resume <session-id>`, `pi --session <session_file>`, `prime-agent --resume <path>`, `cursor-agent --resume <id>`, `acli rovodev run --restore <id>`)을 실행합니다. Codex 세션은 원래 세션에서 설정한 경우 `CODEX_HOME`도 다시 내보냅니다.

    Pi은 단순한 세션 ID가 아니라 후크에서 보고한 디스크의 세션 파일(`--session <path>`)에서 재개합니다. 해당 파일이 없으면 세션 ID가 있더라도 그 행에서 `Resume`(재개)을 사용할 수 없습니다.

-   **`Resume in New Chat`(새 채팅에서 재개)** — 지원되는 세션에서 이전 대화를 표시하는 새 구조화 채팅 탭을 엽니다. Claude은 원래 작업 공간에서 재개해야 하며, Codex는 다른 작업 공간에서도 재개할 수 있습니다. 폴더 작업 공간에서 시작한 채팅은 같은 폴더에서 재개됩니다. **`Resume in New Terminal`(새 터미널에서 재개)**은 반대로 구조화 채팅의 대화를 터미널로 분기합니다. 두 작업 모두 탭의 오른쪽 클릭 메뉴에도 있습니다. 이전 Orca 버전에서는 각각 **`Resume in New Native Chat`(새 네이티브 채팅에서 재개)**과 **`Resume in New CLI`(새 CLI에서 재개)**로 표시합니다. 대화가 구조화 채팅용으로 예약되면 터미널의 **`Resume`(재개)**은 더 이상 사용할 수 없습니다. 지원 여부는 [`Chat UI`(채팅 UI)](/orca-docs-ko/docs/agents/native-chat/)를 참조합니다.

    Droid 및 Kimi 터미널 세션에서도 **`Resume in New Chat`(새 채팅에서 재개)**을 사용할 수 있으며, 채팅은 세션의 원래 폴더에서 재개됩니다. Hermes 터미널 세션은 원래 작업 공간과 프로필에서 **`Resume in New Chat`(새 채팅에서 재개)**을 사용할 수 있습니다. [Hermes Chat 요구 사항](/orca-docs-ko/docs/agents/native-chat/#structured-chat)을 참조합니다.

-   **`Copy Resume Command`(재개 명령 복사)** — 외부 터미널에서 사용할 수 있도록 같은 셸 명령을 클립보드에 복사합니다.

-   **`Copy Session ID`(세션 ID 복사)** / **`Copy Log Path`(로그 경로 복사)** — 스크립팅하거나 버그 보고서에 대화 기록을 첨부할 때 사용합니다.

-   **`Open Log`(로그 열기)** / **`Reveal Log`(로그 위치 표시)** — Orca에서 원시 대화 기록 파일을 열거나 OS 파일 관리자에서 해당 위치로 이동합니다.

-   **`Open Working Directory`(작업 디렉터리 열기)** — 세션의 작업 디렉터리를 OS 파일 관리자에 표시합니다.

재개에는 로컬 워크스페이스가 필요합니다

재개는 Orca가 화면을 렌더링하는 컴퓨터에서 에이전트 CLI를 실행합니다. 원격 워크스페이스에 연결되어 있다면 로컬 워크스페이스로 돌아가거나 **`Copy Resume Command`(재개 명령 복사)**를 사용해 원격 환경에서 직접 실행한 후 **`Resume`(재개)**을 클릭합니다.

## [대화 기록의 출처](/orca-docs-ko/docs/agents/session-history/#where-the-transcripts-come-from)`Copy Anchor Link`(앵커 링크 복사)

Orca는 각 에이전트의 자체 디스크 세션 저장소를 읽습니다. 예를 들어 Codex의 `~/.codex/sessions`, Claude의 `~/.claude` 기록, Muse Code의 `~/.local/share/muse/sessions`, Cursor의 세션 로그, OpenCode의 레거시 세션 파일 또는 `~/.local/share/opencode/opencode.db`, `.codebuddy/projects` 아래의 CodeBuddy 프로젝트 대화 기록, ZCode에 저장된 대화 기록, Qoder의 `~/.qoder/projects` 대화 기록 등을 사용합니다. 별도로 활성화할 항목은 없습니다. CLI가 대화 기록을 작성하면 다음 스캔 후 패널에 표시됩니다. 헤더의 **`Refresh Session History`(세션 기록 새로 고침)** 버튼을 사용하면 필요할 때 다시 스캔할 수 있습니다.

## [다음 단계](/orca-docs-ko/docs/agents/session-history/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [Codex 계정 핫 스왑](/orca-docs-ko/docs/agents/codex-hot-swap/) — 활성 세션을 다시 시작하지 않고 해당 세션에서 사용하는 Codex 로그인을 전환합니다.
-   [후크 및 메모리](/orca-docs-ko/docs/agents/hooks-memory/) — 재개된 세션을 포함해 에이전트가 시작할 때마다 어떤 컨텍스트를 가져오는지 제어합니다.
