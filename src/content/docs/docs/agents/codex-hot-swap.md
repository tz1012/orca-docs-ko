---
title: "핫스왑 Codex 계정"
sourceUrl: https://orca.dev/docs/agents/codex-hot-swap
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca에서 여러 OpenAI Codex 또는 Claude Code 계정을 추가하고, 다시 인증하거나 구성 파일을 편집하지 않고 클릭 한 번으로 활성 로그인을 전환합니다.

사용 가능한 토큰을 최대한 활용하려고 여러 Codex 계정을 운용하는 경우가 많습니다. Orca에서는 각 계정을 한 번씩 추가한 뒤 다시 로그인하거나 구성을 편집하지 않고 클릭 한 번으로 활성 계정을 핫스왑할 수 있습니다. Claude Code 계정도 같은 흐름을 사용합니다.

## [계정 추가](/orca-docs-ko/docs/agents/codex-hot-swap/#add-accounts)`Copy Anchor Link`(앵커 링크 복사)

1.  [`Settings → AI Provider Accounts → Codex`(설정 → AI 제공자 계정 → 해당 제공자)](/orca-docs-ko/docs/settings/#ai-provider-accounts)을 엽니다.
2.  **`Add Codex account`(계정 추가)**를 클릭하고 브라우저에서 Codex 로그인을 완료합니다.
3.  계정마다 반복합니다. Orca에서 추가한 각 계정은 자체 로그인 컨텍스트를 유지하므로 새 계정을 추가해도 다른 계정에서 로그아웃되지 않습니다.

계정 추가는 선택 사항입니다. 추가한 계정이 없으면 Orca는 일반 Codex 로그인(**`Codex CLI login`(CLI 로그인)**)을 사용합니다.

## [계정 전환](/orca-docs-ko/docs/agents/codex-hot-swap/#swap-accounts)`Copy Anchor Link`(앵커 링크 복사)

상태 표시줄의 Codex 칩을 클릭해 계정 전환기를 열거나 `Settings`(설정)에서 계정을 선택합니다. 이후 새로 시작하는 Codex 세션은 해당 계정을 사용하고, 열려 있는 Codex 채팅은 다음 메시지를 보내기 전에 해당 계정으로 전환됩니다. 이미 실행 중인 응답은 먼저 완료됩니다. 수동으로 계정을 바꿔도 실행 중인 터미널 세션은 다시 시작할 때까지 원래 계정을 유지합니다.

계정이 확인된 사용량 한도에 도달했을 때 Orca이 대신 전환하도록 하려면 **`Settings → AI Provider Accounts`(설정 → AI 제공자 계정)**에서 **`Switch accounts automatically`(계정 자동 전환)**를 켭니다. 현재 턴이 끝나면 Orca은 전환 가능한 Codex 터미널과 워커를 다음 저장 계정으로 다시 시작할 수 있습니다. 전환이 진행되는 동안 활성 채팅에 계정 변경이 표시됩니다.

## [계정 동시 실행](/orca-docs-ko/docs/agents/codex-hot-swap/#running-accounts-side-by-side)`Copy Anchor Link`(앵커 링크 복사)

추가한 계정마다 격리된 자체 홈이 있으므로 Codex 터미널 세션 두 개를 서로 다른 계정으로 동시에 실행할 수 있습니다. 첫 번째 세션을 시작하고 계정을 전환한 뒤 다음 세션을 시작합니다. 각 터미널 세션은 시작할 때 선택된 계정을 유지하지만 채팅은 항상 현재 선택된 계정을 따릅니다. 사용량은 각 계정의 요금제에 별도로 계산되며 Orca은 여러 계정의 할당량을 합치지 않습니다.

## [Codex CLI 로그인](/orca-docs-ko/docs/agents/codex-hot-swap/#codex-cli-login)`Copy Anchor Link`(앵커 링크 복사)

**`Codex CLI login`(CLI 로그인)** 행은 현재 호스트의 Codex 로그인(`~/.codex`)입니다. Orca에서 추가한 관리 계정은 해당 로그인을 덮어쓰지 않으며 격리된 홈에서 실행됩니다. `Codex CLI login`(CLI 로그인)을 선택하면 터미널의 `codex`을 Orca 외부에서 실행할 때와 동일하게 시작합니다.

## [MCP 로그인](/orca-docs-ko/docs/agents/codex-hot-swap/#mcp-sign-ins) `Copy Anchor Link`(앵커 링크 복사)

추가한 계정에는 `~/.codex/config.toml`의 MCP 서버가 적용되지만, Codex가 로그인 정보를 파일(각 계정 홈의 `.credentials.json`)에 보관하는 경우 로그인은 공유되지 않습니다. `mcp_oauth_credentials_store = "file"`를 설정했거나, 대부분의 헤드리스 Linux 서버와 같이 정상적으로 작동하는 키링이 없는 호스트가 이에 해당합니다. 새 계정이나 다시 만든 계정에서는 해당 서버가 로그아웃 상태로 시작되며 세션에서 서버 도구를 사용할 수 없습니다. 다음 방법 중 하나로 해결합니다.

-   **Orca의 MCP 서버**: [`Settings → MCP servers`](/orca-docs-ko/docs/agents/mcp-servers/)(설정 → MCP 서버)(Orca에 스킬 페이지가 있다면 **`Settings → Skills & MCP`(설정 → 스킬 및 MCP)**)에서 서버를 추가하거나 이미 있는 서버에서 `Move to Orca`(해당 항목으로 이동)를 선택합니다. Orca에서 한 번 로그인하면 모든 계정에서 사용할 수 있습니다.
-   **계정별 로그인**: 계정을 선택하고 Orca 터미널을 새로 연 뒤 서버마다 `codex mcp login <server>`을 한 번씩 실행합니다.
-   **Codex의 키링 저장소**: macOS 또는 GNOME Keyring과 같은 Secret Service 제공자를 사용하는 Linux에서는 `mcp_oauth_credentials_store = "keyring"` 설정을 `~/.codex/config.toml`에 지정합니다. 그러면 계정 간에 로그인이 공유됩니다. 서로 다른 계정의 세션이 동일한 로그인을 동시에 갱신하면 한쪽 세션은 새 세션을 시작할 때까지 해당 서버에 접근하지 못할 수 있습니다. Windows에서는 Codex가 키링 로그인도 계정마다 별도로 유지합니다.

`.credentials.json`을 계정 간에 복사하면 안 됩니다. 일부 서버는 갱신 토큰을 사용할 때마다 교체하므로 복사본은 곧 작동하지 않게 됩니다.

## [구성 변경이 무시되는 것처럼 보일 때](/orca-docs-ko/docs/agents/codex-hot-swap/#when-config-edits-seem-ignored)`Copy Anchor Link`(앵커 링크 복사)

관리되는 Codex 계정의 경우 Orca는 실제 `~/.codex/config.toml`에서 활성 런타임 홈으로 설정을 미러링합니다. 원본 파일이 없거나 비어 있거나(예: 클라우드 동기화로 아직 다운로드 중인 경우) 읽을 수 없는 경우 `Accounts`(계정) 화면에 경고를 표시합니다. Codex는 원본이 정상화될 때까지 **마지막으로 동기화에 성공한 설정**을 유지합니다. 배너에 표시된 경로의 파일을 수정한 뒤 계정을 다시 실행하거나 다시 선택합니다. [미러링된 Codex 홈 파일](/orca-docs-ko/docs/agents/codex/#mirrored-codex-home-files)에서 Orca의 전체 미러링 항목을 확인합니다.

## [규칙 및 주의 사항](/orca-docs-ko/docs/agents/codex-hot-swap/#rules--gotchas)`Copy Anchor Link`(앵커 링크 복사)

-   계정을 전환해도 다시 인증하지 않습니다. Orca은 선택한 계정의 홈에서 새 세션을 시작합니다.
-   계정을 수동으로 바꾸면 기존 Codex 터미널 프로세스는 다시 시작할 때까지 현재 계정을 유지합니다. 채팅은 다음 메시지를 보낼 때 전환되며, 한도에 따른 자동 전환은 전환 가능한 터미널과 워커를 대신 다시 시작할 수 있습니다.
-   상태 표시줄의 사용량 표시는 현재 활성 계정을 따릅니다.
-   재시작 칩은 다시 시작하는 시점의 활성 계정을 유지합니다.
-   계정은 에이전트를 실행하는 컴퓨터에 속합니다. [원격 Orca 서버](/orca-docs-ko/docs/remote-servers/)를 사용한다면 해당 서버에서 계정을 추가합니다.

## [다른 제공자](/orca-docs-ko/docs/agents/codex-hot-swap/#other-providers)`Copy Anchor Link`(앵커 링크 복사)

-   **Claude Code** 계정은 동일한 방식으로 `Settings → AI Provider Accounts → Claude`(설정 → AI 제공자 계정 → 해당 제공자)(`~/.claude`)에서 추가하며, 계정 전환은 다음에 시작하는 Claude 세션에 적용됩니다. 여기서도 계정에 별도의 MCP 로그인이 유지되며, [Orca의 MCP 서버](/orca-docs-ko/docs/agents/mcp-servers/)에 추가한 서버만 예외입니다.
-   **Antigravity**는 다른 방식으로 작동하며, 서로 격리된 계정을 실행하는 대신 하나의 공유 `agy` 로그인을 전환합니다. [Antigravity 계정](/orca-docs-ko/docs/agents/antigravity-accounts/)을 참조합니다.
