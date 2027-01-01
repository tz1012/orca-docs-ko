---
title: "Orca의 Claude Code"
sourceUrl: https://orca.dev/docs/agents/claude-code
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

자동 ~/.claude 설정, 실시간 사용량 추적, 클릭 한 번으로 수행하는 계정 핫스왑, 하위 에이전트 대화 기록 탐색 기능과 함께 Orca에서 Anthropic의 Claude Code를 실행합니다.

Claude Code는 Anthropic의 에이전트형 CLI입니다. Orca는 이를 [채팅 UI](/orca-docs-ko/docs/agents/native-chat/) 또는 터미널 탭에서 실행하며, `~/.claude` 자동 검색, 실시간 사용량 추적, 한 번의 클릭으로 계정 핫스왑, 하위 에이전트 대화 기록 탐색을 지원합니다.

## [설정](/orca-docs-ko/docs/agents/claude-code/#setup)`Copy Anchor Link`(앵커 링크 복사)

1.  Claude Code를 설치합니다(`npm i -g @anthropic-ai/claude-code` 또는 [Anthropic 문서](https://docs.anthropic.com/claude/docs/claude-code) 참조).
2.  터미널에서 `claude`를 실행하여 한 번 로그인합니다.
3.  `Settings → Agents`(설정 → 에이전트)를 연 뒤 Claude Code가 아직 표시되지 않으면 `Refresh`(새로 고침)를 클릭합니다. Orca는 `~/.claude`을 자동으로 찾습니다. `claude`가 `PATH`에 없는 경우 `Claude Code` 행을 펼치고 `Command`(명령)에 전체 경로를 입력합니다.

## [실행](/orca-docs-ko/docs/agents/claude-code/#launching)`Copy Anchor Link`(앵커 링크 복사)

모든 작업 트리에서 워크스페이스 실행기의 **`Claude Code`(에이전트)**를 선택하거나, 터미널 탭 표시줄의 **`New tab`(새 탭)** 메뉴를 열고 **`Claude Code`(에이전트)**를 선택하거나 검색합니다. Orca는 작업 트리 디렉터리에서 에이전트를 시작하고 상태 훅을 연결하여 사이드바에 작업 중, 대기 중, 완료 상태를 실시간으로 표시합니다. **Claude Code** 행(**`Settings → Agents`(설정 → 에이전트)**)에서 **`Chat`(채팅)** 또는 **`CLI`(명령줄)**를 선택하여 새 세션을 채팅 UI와 터미널 중 어디에서 열지 정합니다.

## [사용량 및 속도 제한](/orca-docs-ko/docs/agents/claude-code/#usage--rate-limits)`Copy Anchor Link`(앵커 링크 복사)

Orca은 기존 Claude Code 로그인을 사용해 Anthropic에서 Claude 사용량을 가져오고, 현재 사용량과 속도 제한에 얼마나 가까운지를 상태 표시줄에 표시합니다. [사용량 및 속도 제한 추적](/orca-docs-ko/docs/agents/usage-tracking/)을 참조합니다.

## [계정 핫스왑](/orca-docs-ko/docs/agents/claude-code/#account-hot-swap)`Copy Anchor Link`(앵커 링크 복사)

Orca는 여러 Claude 계정을 지원하며, Codex와 동일하게 한 번의 클릭으로 전환할 수 있습니다. Claude 세션이 실행 중이어도 계정을 전환할 수 있으며, Orca는 진행 중인 전환이 완료되도록 보호하여 인증 갱신이 겹쳐서 실행되는 일을 방지합니다. 추가한 계정마다 별도의 MCP 로그인이 유지됩니다. 다만 [Orca의 MCP 서버](/orca-docs-ko/docs/agents/mcp-servers/)에 추가한 서버는 한 번의 로그인으로 모든 계정에서 사용할 수 있습니다. [Codex 계정 핫스왑](/orca-docs-ko/docs/agents/codex-hot-swap/)을 참조합니다. Claude도 동일한 방식으로 전환합니다.

## [하위 에이전트 및 팀](/orca-docs-ko/docs/agents/claude-code/#subagents-and-teams)`Copy Anchor Link`(앵커 링크 복사)

백그라운드 하위 에이전트와 Agent Teams 팀원은 작업 트리 에이전트 목록 및 [`Agent Dashboard`(에이전트 대시보드)](/orca-docs-ko/docs/model/agents-sessions/#agent-dashboard)에서 리드 에이전트 아래에 펼칠 수 있는 하위 행으로 표시될 수 있습니다. 하위 항목을 선택하면 리드 터미널에서 해당 대화 기록을 볼 수 있으며, 상위 항목을 선택하면 돌아갑니다. 눈 모양 아이콘은 현재 표시 중인 대화 기록을 나타냅니다. Claude 상태 훅을 사용할 수 있으면 이 탐색 기능이 기본으로 켜집니다. 리드 터미널을 계속 표시하려면 **`Settings → Agents → Claude CLI subagent shortcuts`(설정 → 에이전트 → Claude CLI 하위 에이전트 바로가기)**에서 이 기능을 끕니다. 설정을 변경한 뒤 새 Claude 세션을 시작합니다.

## [후크 및 메모리](/orca-docs-ko/docs/agents/claude-code/#hooks--memory)`Copy Anchor Link`(앵커 링크 복사)

Claude Code은 저장소별 후크와 메모리 파일을 지원합니다. Orca은 [에이전트 후크 및 메모리](/orca-docs-ko/docs/agents/hooks-memory/)에 이를 표시합니다.

## [다음 단계](/orca-docs-ko/docs/agents/claude-code/#next-steps) `Copy Anchor Link`(앵커 링크 복사)

-   [채팅 UI](/orca-docs-ko/docs/agents/native-chat/) — 구조화된 채팅, `/plan`, 인라인 시각 자료, 후속 메시지 대기열을 Claude Code와 함께 사용합니다.
-   [사용량 및 속도 제한 추적](/orca-docs-ko/docs/agents/usage-tracking/) — 5시간 및 주간 한도를 모니터링하고 폴링을 제어합니다.
-   [MCP 서버](/orca-docs-ko/docs/agents/mcp-servers/) — MCP 서버를 한 번 추가하고 Claude 계정 간에 로그인을 공유합니다.
