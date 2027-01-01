---
title: "사용량 및 속도 제한 추적"
sourceUrl: https://orca.dev/docs/agents/usage-tracking
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca에서 Claude, Codex, Gemini, Antigravity, Cursor, OpenCode, DeepSeek 등의 실시간 AI 속도 제한, 재설정 타이머, 크레딧 잔액을 추적합니다.

Orca은 Claude Code, Codex, Muse Code, Gemini, Antigravity, OpenCode/OpenCode Go, Kimi Code, MiniMax, Grok, Cursor, DeepSeek, GitHub Copilot CLI, ZCode, GLM Coding Plans의 사용량을 추적해 상태 표시줄에 표시합니다. 따라서 에이전트가 멈추기 전에 속도 제한에 얼마나 가까운지 알 수 있습니다.

Antigravity 사용량 표시기는 `agy`가 설치되어 있으면 기본적으로 표시되며, 활성 CLI 계정의 할당량을 보여줍니다. Orca는 1.5.22 이상 버전에서 `agy usage`을 실행하고 1.1.11부터 1.5.21까지의 버전에서는 `agy -p /usage`를 실행합니다. 통합 로그인으로 할당량을 확인하려면 `agy` 1.5.30 이상 버전이 필요합니다.

백그라운드 사용량 확인을 중단하려면 상태 표시줄 메뉴(`Settings → Appearance → Status bar`(설정 → 모양 → 상태 표시줄))에서 Antigravity를 숨기거나 에이전트를 비활성화합니다. 이 선택은 Antigravity를 실행하는 호스트에 적용됩니다.

Claude 또는 Antigravity 구조화된 채팅에서 `/usage`를 입력하면 채팅에 적용된 계정과 남은 할당량을 확인할 수 있습니다. Google 로그인으로 인증한 Antigravity 채팅은 CLI와 [동일한 `agy` 계정](/orca-docs-ko/docs/agents/antigravity-accounts/#antigravity-chats)을 사용합니다. Gemini API 키, Google Agent Platform 또는 Enterprise 계정을 사용하도록 설정된 채팅과 Orca가 해당 사용량을 확인할 수 없는 채팅에서는 할당량을 사용할 수 없는 것으로 표시합니다.

## [표시되는 항목](/orca-docs-ko/docs/agents/usage-tracking/#whats-shown) `Copy Anchor Link`(앵커 링크 복사)

-   활성 계정 요금제의 현재 사용량
-   5시간, 일간, 주간, Claude Fable 주간 기간의 재설정까지 남은 시간(해당하는 경우)
-   제한의 80%를 넘었을 때 표시되는 경고 칩
-   제공자가 보고하는 크레딧 잔액(Claude 사용량 크레딧, OpenCode Zen 잔액, Codex 크레딧)을 사용량 제한과 함께 표시합니다. 제공자가 잔액을 반환하지 않으면 0이 아니라 사용할 수 없음으로 표시합니다.
-   `Settings → Stats & Usage`(설정 → 통계 및 사용량)에서 사용량 추적을 켠 경우, 지원되는 API 키 로그인에 대한 오늘의 예상 지출을 표시합니다. WSL의 Claude 및 Codex 로그인은 제외됩니다. 오늘 사용량의 알려진 가격이 없으면 칩에 토큰 수가 표시될 수 있습니다.

## [작동 방식](/orca-docs-ko/docs/agents/usage-tracking/#how-it-works) `Copy Anchor Link`(앵커 링크 복사)

데이터 출처는 제공자에 따라 다릅니다. 대부분의 제공자에서는 Orca이 에이전트의 기존 로그인이나 Orca `Settings`(설정)에 추가한 키 또는 세션 쿠키를 사용해 네트워크로 사용량을 가져옵니다. Muse Code의 로컬 세션 로그처럼 제공자가 로컬 상태를 공개하면 Orca이 로컬에서 읽습니다. Muse 사용량은 로컬 토큰 집계이며 가격 추정치는 포함하지 않습니다.

-   **OpenCode Go**: 콘솔 API에서 사용량을 가져옵니다. `opencode.ai`의 전체 Cookie 헤더(`__Host-console_session` 포함)를 **`Settings → AI Provider Accounts → OpenCode Go → OpenCode Go session cookie`(설정 → AI 제공자 계정 → Go → Go 세션 쿠키)**에 입력해야 합니다. `auth` 쿠키만으로는 충분하지 않습니다.
-   **Cursor**: Orca은 컴퓨터에 있는 기존 Cursor 로그인 정보를 읽고 요금제의 월간 사용량을 상태 표시줄, `Usage`(사용량) 팝오버 및 **`Settings → AI Provider Accounts → Cursor`(설정 → AI 제공자 계정 → 해당 제공자)**에 표시합니다. 직접 로그인하지는 않으므로 저장된 세션이 만료되면 `cursor-agent login`을 실행합니다. 사용량 요청이 거부되면 로그인 만료가 아닌 사용량 조회 실패로 표시합니다.
-   **DeepSeek 선불 잔액**: **`Settings → AI Provider Accounts → DeepSeek API`(설정 → AI 제공자 계정 → DeepSeek API)**에서 API 키를 추가합니다. Orca는 `DEEPSEEK_API_KEY`도 사용하며, 이는 Orca에 저장된 키가 없을 때 적용됩니다. 잔액은 `Usage`(사용량) 팝오버와 페어링된 모바일의 `Accounts`(계정) 화면에 표시됩니다.
-   **GitHub Copilot**: AI 크레딧을 상태 표시줄 및 `Accounts`(계정)에 표시합니다.
-   **ZCode**: `Coding Plan`(코딩 요금제) 할당량은 디스크에 저장된 대화 기록에서 읽어 온 세션 기록과 함께 표시됩니다.
-   **GLM Coding Plan**: **`Settings → AI Provider Accounts → GLM Coding Plan`(설정 → AI 제공자 계정 → GLM Coding Plan)**에서 요금제 사이트(Z.AI 또는 Zhipu BigModel)를 선택하고 요금제 API 키를 저장하여 직접 연결합니다. ZCode CLI에 로그인할 필요가 없으며 저장한 키는 ZCode CLI 로그인보다 우선합니다. 요금제는 다른 제공자와 동일하게 사용량 목록에 나타납니다.

### [Claude 사용량 폴링](/orca-docs-ko/docs/agents/usage-tracking/#claude-usage-polling) `Copy Anchor Link`(앵커 링크 복사)

`Settings → AI Provider Accounts → Claude → Check Claude usage`(설정 → AI 제공자 계정 → 해당 제공자 → 사용량 확인)은 기본적으로 켜져 있습니다. 끄면 Orca의 `https://api.anthropic.com/api/oauth/usage` 요청이 중단됩니다. 수동 새로 고침, 계정 전환, 비활성 계정 미리 보기, 모바일 또는 웹 클라이언트를 통한 새로 고침도 포함됩니다. 이 설정을 끄면 대기 중인 사용량 요청을 취소하고 캐시된 수치를 제거하지만 실시간 터미널 수치는 유지됩니다. 이미 전송된 요청은 회수할 수 없습니다.

폴링이 꺼져 있으면 측정기는 Claude Code의 [상태 표시줄 데이터](https://code.claude.com/docs/en/statusline#rate-limit-usage), 즉 5시간 및 주간 사용률과 재설정 시간을 사용합니다. 지원되는 Claude Code 버전과 Orca의 상태 표시줄 피드가 필요합니다. Orca은 사용자가 소유한 상태 표시줄을 보존하므로 해당 세션에서는 이 피드를 제공하지 않습니다. 측정값이 없으면 터미널 세션이 보고할 때까지 사용량을 확인할 수 없습니다. 모델별 주간 기간, 크레딧, 비활성 계정 측정값에는 폴링이 필요합니다.

폴링을 비활성화하는 영구 설정은 `claudeOAuthUsageEnabled: false`입니다. 헤드리스 Orca 서버를 포함해 에이전트를 실행하는 호스트에 적용되므로 각 호스트를 별도로 구성합니다. 상태 표시줄에서 Claude 항목을 숨기는 설정은 표시 여부만 독립적으로 제어합니다.

폴링을 켜면 Orca이 기존 Claude Code 로그인의 토큰을 사용합니다. 다음 상황에서 폴링이 실행됩니다.

-   시작 후 Orca 창이 활성화되었을 때 한 번 실행되고, 창이 표시되고 포커스된 동안 약 15분마다 실행됩니다.
-   마지막 확인 후 5분이 넘은 상태에서 창을 다시 전면으로 가져올 때 실행됩니다. 확인이 실패한 뒤에는 더 일찍 실행됩니다.
-   활성 Claude 계정 또는 계정이 실행되는 런타임을 전환할 때 실행됩니다.
-   `Usage`(사용량) 팝오버나 모든 사용량을 새로 고치는 `Settings`(설정) 컨트롤에서 사용량을 새로 고치거나, OpenCode Go, MiniMax 또는 GLM Coding Plan 사용량 자격 증명이나 설정을 변경할 때 실행됩니다. 이 작업은 Claude을 포함한 모든 제공자를 새로 고칩니다.
-   상태 표시줄의 Claude 계정 전환기에서 계정 목록을 펼칠 때 실행되어 저장된 다른 Claude 계정을 가져옵니다. 로그인이 필요한 계정이 있으면 목록이 펼쳐진 상태로 열립니다.
-   Orca Mobile 또는 웹 클라이언트가 이 호스트에 연결하거나 사용량을 새로 고칠 때 실행되며, 저장된 다른 Claude 계정도 가져옵니다.

## [다중 계정 사용량 집계](/orca-docs-ko/docs/agents/usage-tracking/#multi-account-accounting) `Copy Anchor Link`(앵커 링크 복사)

상태 표시줄에는 항상 *활성* 계정이 반영됩니다. 구성된 다른 계정은 고유한 사용법과 함께 계정 전환기에 표시됩니다.

**`Switch accounts automatically`(계정 자동 전환)**을 켜면 한도 도달이 확인된 적격 Codex 채팅, 터미널 또는 워커를 해당 호스트에 저장된 다음 계정으로 이동할 수 있습니다. 사용할 수 있는 대체 계정이 저장되어 있으면 Codex 채팅의 한도 카드에 **`Auto-switch`(자동 전환)**가 표시됩니다. 이를 켜면 채팅을 재개하고 자동 전환을 활성화합니다. Orca는 현재 턴이 끝날 때까지 기다린 뒤 선택한 계정으로 세션을 다시 시작하며, 처리 중에는 채팅에 **`Switching accounts automatically`(계정 자동 전환 중)**이 표시됩니다. 터미널은 해당 터미널 자체가 한도에 도달했을 때만 이동하며, 다른 터미널은 각자의 계정으로 계속 작업할 수 있습니다. 수동 계정 변경에는 계속 공급자의 일반적인 재시작 규칙이 적용됩니다.

## [사용량 목록](/orca-docs-ko/docs/agents/usage-tracking/#usage-roster) `Copy Anchor Link`(앵커 링크 복사)

상태 표시줄의 사용량 영역을 클릭해 `Usage`(사용량) 팝오버를 엽니다. 추적 중인 모든 제공자를 아이콘, 이름, 요금제, 가장 가까운 재설정 시간, 기간별 막대와 함께 표시하며 가장 촉박한 제한이 먼저 오도록 정렬합니다. 헤더의 새로 고침 컨트롤로 사용량을 다시 가져오거나 개별 행을 새로 고칩니다.

조건을 충족하는 계정에 사용량 초기화 기회가 있다면 해당 사용량 행에서 `Use reset`(초기화 사용)을 선택합니다. 저장된 Claude 및 Codex 계정 카드의 `Settings → AI Provider Accounts`(설정 → AI 제공자 계정) 화면에서도 사용량과 새로 고침 기능이 제공되며, 계정이 초기화로 충전할 수 있는 한도에 도달하면 `Use reset`(초기화 사용)이 표시됩니다.

창이 좁으면 상태 표시줄은 미니 막대와 레이블을 숨긴 뒤 제공자별 백분율 하나만 표시하여 한 줄을 유지합니다. 공간이 여전히 부족하면 일부 제공자 칩이 `+N`(+N개) 칩으로 바뀝니다. 클릭하면 `Usage`(사용량) 팝오버에서 모든 제공자를 볼 수 있습니다. 사용량이 80% 이상인 제공자는 마지막에 접힙니다. 제공자가 잔액을 보고하면 해당 제공자의 제한 옆에 표시됩니다. 좁은 `Compact`(간단히) 영역에서는 요금제 한도에 도달한 제공자의 사용 가능한 잔액이 표시됩니다.

-   **`Detailed`(자세히)** — 모든 기간의 전체 막대, 레이블 및 백분율을 표시합니다.
-   **`Compact`(간단히)** — 공급자별로 가장 촉박한 기간만 표시하며, 공간이 있으면 수치 옆에 기간 이름(`5h`, `wk`)을 표시합니다.

[`Settings → Appearance → Status bar → Usage percentages`(설정 → 모양 → 상태 표시줄 → 사용량 백분율)](/orca-docs-ko/docs/settings/)에서 해당 수치를 **`Used`(사용량)** 또는 **`Remaining`(잔여량)**으로 표시할지 선택합니다.

실시간 수치가 없는 행에는 `Loading usage…`(사용량 불러오는 중…), `not signed in`(로그인되지 않음), `Usage unavailable`(사용량 확인 불가), `No usage data`(사용량 데이터 없음) 또는 제공자별 오류 같은 짧은 상태가 대신 표시됩니다. Claude 및 Codex 행에서는 계정 전환으로 이동할 수 있으며, `Manage Accounts…`(계정 관리)는 `Settings`(설정)를 엽니다.

### [모바일](/orca-docs-ko/docs/agents/usage-tracking/#mobile) `Copy Anchor Link`(앵커 링크 복사)

컴패니언 앱에서 호스트의 `Accounts`(계정) 화면을 열면 같은 switcher/usage 정보를 볼 수 있습니다. Codex이 `rate-limit reset`(속도 제한 재설정) 크레딧을 확보했다면 해당 화면에서 하나를 사용합니다([모바일 컴패니언](/orca-docs-ko/docs/mobile/) 참조).

## [예상 비용(통계)](/orca-docs-ko/docs/agents/usage-tracking/#estimated-cost-stats) `Copy Anchor Link`(앵커 링크 복사)

`Stats`(통계) 세부 내역에는 Claude Opus 5.5, Fable 5.1과 Codex GPT-5.6, GPT-6 Astra, Sol, Luna 등 알려진 모델 계열의 **`estimated cost`(예상 비용)**가 표시될 수 있습니다. Orca는 제공자의 실시간 청구서가 아니라 로컬 가격표를 사용합니다. **`• inferred pricing`(• 추론된 가격)**은 Orca가 모델을 추론한 경우의 추정치를 나타냅니다. **`• excludes unpriced models`(• 가격이 없는 모델 제외)**로 표시된 Codex 비용은 해당 모델을 추정치에서 제외하며, `Overview`(개요)에도 부분 합계라는 표시가 나타납니다. 정확한 지출액은 제공자 콘솔에서 확인하는 것이 좋습니다.
