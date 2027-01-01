---
title: "MCP 서버"
sourceUrl: https://orca.dev/docs/agents/mcp-servers
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca에서 MCP 서버를 한 번 추가하고 한 번 로그인하면 해당 컴퓨터 또는 서버의 모든 에이전트가 사용할 수 있습니다.

MCP(Model Context Protocol) 서버는 이슈 추적기, 데이터베이스, 최신 라이브러리 문서와 같은 추가 도구를 에이전트에 제공합니다. Orca의 **`Settings → MCP servers`(설정 → MCP 서버)**(Orca에 스킬 페이지가 있다면 **`Settings → Skills & MCP`(설정 → 스킬 및 MCP)**)에서 서버를 한 번 추가하면 해당 호스트에서 새로 시작하는 에이전트 세션에 적용됩니다. 에이전트마다 다시 설정할 필요가 없습니다.

변경 사항은 새 세션부터 적용됩니다. 채팅은 다음 턴에 변경 사항을 반영합니다. 이미 실행 중인 터미널 에이전트는 시작할 때 사용한 서버 구성을 유지합니다. Orca은 유휴 터미널은 그 자리에서 다시 시작하도록 제안하고, 작업 중인 터미널은 완료될 때까지 계속 실행합니다.

## [호스트별 목록](/orca-docs-ko/docs/agents/mcp-servers/#one-list-per-host)`Copy Anchor Link`(앵커 링크 복사)

에이전트를 실행하는 각 컴퓨터 또는 [원격 Orca 서버](/orca-docs-ko/docs/remote-servers/)는 자체 서버 목록을 유지합니다. 페이지 위쪽의 호스트 선택기에서 호스트를 선택합니다. 서버가 없는 호스트에서는 이 컴퓨터의 **`Copy from`(다음에서 복사)** 옵션을 제공합니다. Orca은 같은 주소와 명령을 해당 호스트에 추가합니다. 저장된 값과 로그인 정보는 복사하지 않으므로 그 호스트에서 다시 로그인해야 합니다.

컴퓨터가 읽을 수 있는 인벤토리를 보려면 호스트에서 `orca mcp list --json`을 실행하거나 `--environment <name>`로 페어링된 호스트를 선택합니다. 각 항목에는 서버 이름, ID, 전송 방식, 해당하는 경우 원본 플러그인 키, 제외된 에이전트, 명시적으로 할당된 작업공간 수가 포함됩니다. 이 명령은 Orca의 호스트 구성을 읽습니다. 애플리케이션이 자체 MCP 설정을 별도로 관리할 수도 있습니다.

## [서버 추가](/orca-docs-ko/docs/agents/mcp-servers/#add-a-server)`Copy Anchor Link`(앵커 링크 복사)

**`Add a server`(서버 추가)**를 열면 GitHub, Linear, Sentry, Vercel, Notion 등 널리 사용하는 서버 카탈로그가 표시됩니다. **`Add`(추가)**를 선택합니다. 로그인이 필요한 서버라면 브라우저가 즉시 열립니다.

카탈로그에 없는 서버는 **`Custom server`(사용자 지정 서버)**에서 추가합니다. 다음 중 하나를 붙여 넣습니다.

-   `https://mcp.example.com/mcp` 같은 서버 URL
-   `npx -y @modelcontextprotocol/server-postgres` 같은 서버 시작 명령
-   다른 도구의 구성에 있는 `mcpServers` 블록
-   `claude mcp add …` 또는 `codex mcp add …` 줄

붙여 넣은 내용에 여러 서버가 있으면 Orca이 목록을 표시합니다. 원하지 않는 서버의 선택을 해제하고 **`Add`(추가)**를 선택합니다. **`Edit details`(세부 정보 편집)**에서는 헤더, 인수, 환경 변수를 직접 설정합니다. 여기에서 입력한 값은 비공개로 유지됩니다. Orca이 값을 저장하며 에이전트의 설정 파일에는 쓰지 않습니다.

## [한 번 로그인](/orca-docs-ko/docs/agents/mcp-servers/#sign-in-once)`Copy Anchor Link`(앵커 링크 복사)

로그인이 필요한 서버에는 Orca이 직접 로그인하며 모든 에이전트가 해당 로그인을 사용합니다. 로그인하기 전까지 서버 행에 **`Needs sign-in`(로그인 필요)**이 표시됩니다. 서버 페이지에서 **`Signed in`(로그인됨)** 옆의 **`⋯`(더 보기)** 메뉴를 열면 **`Sign in again`(다시 로그인)**과 **`Sign out`(로그아웃)**이 있습니다.

## [에이전트 및 작업공간 선택](/orca-docs-ko/docs/agents/mcp-servers/#choose-agents-and-workspaces)`Copy Anchor Link`(앵커 링크 복사)

서버를 클릭하면 해당 서버의 페이지가 열립니다.

-   **`Agents`(에이전트)**: 설치된 에이전트마다 스위치가 있습니다. 새 서버는 기본적으로 모든 에이전트에 제공됩니다.
-   **`Workspaces`(작업공간)**: 호스트의 저장소와 폴더 및 **`Workspaces added later`(나중에 추가되는 작업공간)**를 선택하는 체크리스트입니다. 작업공간 하나를 선택 해제하면 `All but …`(…을 제외하고 모두)로, **`Workspaces added later`(나중에 추가되는 작업공간)**를 선택 해제하면 `Only …`(…만)로 표시됩니다.
-   **`Launch`(실행)**(명령 서버)와 **`Connection`(연결)**(Orca이 로그인하지 않는 URL 서버): 서버 이름을 바꾸거나 세부 정보를 바로 편집한 뒤 **`Save changes`(변경 사항 저장)**를 선택합니다. 변경을 버리려면 **`Cancel`(취소)**을 선택합니다.
-   **`Advanced → Share one process across agents`(고급 → 에이전트 간에 하나의 프로세스 공유)**(명령 서버): Orca이 서버 프로세스 하나만 실행하고 모든 에이전트가 여기에 연결합니다. 메모리를 적게 사용하지만 서버는 작업공간 폴더 안에서 실행되지 않습니다.

Grok, Cursor, Droid 및 Antigravity 터미널(`agy`)은 각자의 MCP 파일만 읽습니다. Antigravity 채팅은 시작할 때 사용자의 서버 구성을 받습니다. 이들 중 하나에 처음으로 서버를 켜면 Orca이 해당 파일에 서버 구성을 유지해도 되는지 묻습니다. 파일에 사용자가 직접 추가한 항목은 그대로 보존됩니다.

## [에이전트에 이미 구성된 서버](/orca-docs-ko/docs/agents/mcp-servers/#servers-already-in-your-agents)`Copy Anchor Link`(앵커 링크 복사)

**`In your agents`(에이전트에 있음)**에는 Claude Code의 `~/.claude.json` 또는 Codex의 `config.toml`처럼 에이전트 자체 설정에 추가한 서버를 모든 에이전트에서 모아 표시합니다. **`Move to Orca`(해당 항목으로 이동)**는 서버를 Orca 목록에 추가하고 각 에이전트 설정에서는 제거하며, 편집하는 파일마다 백업을 보관합니다. **`⋯`(더 보기)** 메뉴의 **`Copy to Orca`(해당 항목으로 복사)**는 에이전트의 기존 사본을 그대로 두며 각 설정 파일을 열 수 있습니다.

## [저장소 및 봇에서 사용](/orca-docs-ko/docs/agents/mcp-servers/#in-a-repository-and-for-bots)`Copy Anchor Link`(앵커 링크 복사)

**`Project Settings → MCP servers`(프로젝트 설정 → MCP 서버)**에는 해당 저장소 또는 폴더 프로젝트에 대해 호스트의 서버가 각각 스위치와 함께 표시됩니다. 스위치는 서버의 `Workspaces`(작업공간) 체크리스트와 동일한 설정입니다. **`From this repo’s files`(이 저장소의 파일에서 가져옴)** 아래에는 저장소 자체의 `.mcp.json`(또는 `.cursor/mcp.json`)에 정의된 서버가 읽기 전용으로 나열되며 파일을 여는 버튼이 제공됩니다.

봇의 **`Tools`(도구)**에서 **`Your MCP servers`(내 MCP 서버)**를 켜면 **`Workspaces added later`(나중에 추가되는 작업공간)** 설정에 따라 호스트 서버가 봇에 제공됩니다. 기본값은 꺼짐입니다. 이 기능을 끄면 호스트 서버 액세스가 즉시 철회되지만, 해당 봇에만 있는 도구는 그대로 유지됩니다. [봇 커넥터](/orca-docs-ko/docs/bots/connectors/)를 참조합니다.

## [문제 해결](/orca-docs-ko/docs/agents/mcp-servers/#problems)`Copy Anchor Link`(앵커 링크 복사)

작동할 수 없는 서버는 해당 행에 이유(예: **`Needs sign-in`(로그인 필요)**, **`Command not found on <host>`(호스트에서 명령을 찾을 수 없음)**, **`Can’t reach <host>`(호스트에 연결할 수 없음)** 또는 시작 오류)를 표시하며 세부 정보 페이지나 **`Refresh`(새로 고침)**에서 다시 확인할 수 있습니다. 조직의 Claude 설정 등으로 에이전트 전체가 차단될 수도 있으며, 서버 페이지의 해당 행에 표시됩니다.

## [관련 문서](/orca-docs-ko/docs/agents/mcp-servers/#related)`Copy Anchor Link`(앵커 링크 복사)

-   [Chat UI](/orca-docs-ko/docs/agents/native-chat/): 구조화된 채팅에서 `/mcp`를 사용해 에이전트 자체 서버 옆에 표시되는 Orca 서버를 확인하고, 사용할 로그인과 연결을 관리합니다.
-   [설정](/orca-docs-ko/docs/settings/)
