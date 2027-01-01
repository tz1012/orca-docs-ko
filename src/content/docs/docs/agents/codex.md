---
title: "Orca의 Codex"
sourceUrl: https://orca.dev/docs/agents/codex
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca에서 OpenAI Codex를 실행하며, 격리된 다중 계정 핫스왑, 탭별 서버, 중첩된 Task 하위 에이전트, 속도 제한 추적, Windows WSL 지원을 사용합니다.

Codex은 OpenAI의 에이전트 CLI입니다. Orca의 Codex 통합은 앱에서 가장 긴밀한 통합 중 하나이며, 사용량 확인·핫스왑·재시작 모두 계정 ID를 유지합니다.

## [설정](/orca-docs-ko/docs/agents/codex/#setup) `Copy Anchor Link`(앵커 링크 복사)

1. OpenAI의 문서에 따라 Codex을 설치합니다.
2. 아무 터미널에서나 로그인하세요.
3. Orca은 계정 및 자격 증명에 대해 `~/.codex`를 읽습니다.

## [실행](/orca-docs-ko/docs/agents/codex/#launching) `Copy Anchor Link`(앵커 링크 복사)

터미널 탭 표시줄의 **`New tab`(새 탭)** 메뉴에 있는 에이전트 선택기에서 **`Codex`(에이전트)**를 선택합니다. Orca는 `codex`을 실행하면서 작업 트리를 `cwd`로 사용하고 현재 선택된 계정을 통해 인증합니다.

## [계정 핫스왑](/orca-docs-ko/docs/agents/codex/#account-hot-swap) `Copy Anchor Link`(앵커 링크 복사)

많은 Codex 사용자는 속도 제한을 늘리기 위해 여러 계정을 실행합니다. Orca의 계정 전환기는 다시 로그인하거나 구성을 편집하지 않고 활성 계정을 바꿉니다. [Codex 계정 핫스왑](/orca-docs-ko/docs/agents/codex-hot-swap/)을 참조합니다.

## [Codex CLI 로그인과 추가 계정](/orca-docs-ko/docs/agents/codex/#codex-cli-login-vs-extra-accounts)`Copy Anchor Link`(앵커 링크 복사)

**`Codex CLI login`(CLI 로그인)**은 실제 `~/.codex` 로그인을 사용합니다(별도의 환경 설정 없이 `codex`을 Orca 외부에서 실행할 때 사용하는 홈과 동일). Orca가 관리하는 각 추가 계정은 자격 증명을 보관하기 위해 Orca 계정 데이터 아래 자체 홈을 사용합니다. 세션 기록은 [기본적으로 공유됩니다](/orca-docs-ko/docs/agents/codex/#mirrored-codex-home-files). 새 Codex 실행에는 활성 계정이 적용됩니다. 열려 있는 Codex 채팅은 다음 메시지를 보내기 전에 해당 계정으로 전환됩니다. 수동으로 전환하면 이미 실행 중인 터미널 세션은 재시작할 때까지 처음 사용한 홈을 유지합니다. **`Switch accounts automatically`(계정 자동 전환)**가 활성화되어 있으면 Orca는 사용량 한도가 확인된 경우 현재 턴이 종료된 뒤 지원되는 Codex 터미널과 워커를 재시작할 수 있습니다.

## [미러링된 Codex 홈 파일](/orca-docs-ko/docs/agents/codex/#mirrored-codex-home-files) `Copy Anchor Link`(앵커 링크 복사)

**`Codex CLI login`(CLI 로그인)**은 `~/.codex`을 직접 사용합니다. 사용자 지정 `CODEX_HOME`을 설정하면 `~/.codex`의 공유 미러를 사용합니다. 각 추가 계정은 자체 홈에서 실행되며, Orca는 실행할 때마다 `~/.codex`에서 다음 항목을 미러링합니다.

| 항목 | 방식 | 양쪽이 서로 다른 경우 |
| --- | --- | --- |
| `config.toml` | 병합된 복사본 | 마지막 동기화 이후 양쪽에서 동일한 설정이 변경되었으면 `~/.codex`가 우선합니다. |
| `AGENTS.md`, `skills`, `hooks`, `plugins`, `prompts`, `themes` | 링크 또는 링크에 실패하면 복사본 | 계정 자체의 파일 또는 폴더를 유지합니다. |
| `rules/*.rules` | 이름이 `_orca-global-*.rules`인 복사본 | 계정 자체의 규칙 파일을 유지합니다. |

-   **Codex 안에서 변경한 설정**: 모델 등의 선택 사항은 `~/.codex/config.toml`에 다시 저장됩니다. 계정 내에서 추가한 폴더 신뢰 설정과 MCP 서버는 해당 계정에만 유지됩니다.
-   **로그인 및 기록**: `auth.json`은 계정 간에 공유되지 않습니다. 세션 기록은 `~/.codex`를 통해 공유되며, `Settings → Agents → Share Codex history across accounts`(설정 → 에이전트 → 계정 간 기록 공유)를 끄면 공유되지 않습니다.
-   **WSL 계정**: Orca는 `config.toml`과 `AGENTS.md`만 해당 배포판의 `~/.codex`에서 복사본으로 미러링합니다.

## [`CODEX_HOME`을 설정하는 래퍼 스크립트](/orca-docs-ko/docs/agents/codex/#wrapper-scripts-that-set-codex_home) `Copy Anchor Link`(앵커 링크 복사)

Orca는 각 실행이 사용하는 홈에 상태 훅을 설치합니다. `~/.codex`는 **`Codex CLI login`(CLI 로그인)**용이며, 추가 계정은 자체 홈을 사용합니다(`CODEX_HOME`로 전달). `codex` 래퍼가 `PATH`의 앞쪽에 있으면서 항상 다른 `CODEX_HOME`을 내보내면 Codex는 Orca가 설정하지 않은 홈을 읽게 됩니다. 그러면 상태 훅이 실행되지 않고 계정 전환도 효과가 없습니다. 사용자 지정 홈을 유지하려면 다음과 같이 합니다.

-   래퍼에서 이미 설정된 홈을 그대로 사용하도록 하여 추가 계정이 계속 작동하게 합니다.

    Copy Text

    ```
    export CODEX_HOME="${CODEX_HOME:-$HOME/.codex-openai}"
    ```

-   `~/.codex`이 사용자 지정 홈을 가리키게 합니다(`ln -s ~/.codex-openai ~/.codex`, 기존 `~/.codex`은 먼저 다른 곳으로 이동). 이렇게 하면 `Codex CLI login`(CLI 로그인)과 래퍼가 동일한 폴더를 읽습니다.

## [Codex 0.157 이상](/orca-docs-ko/docs/agents/codex/#codex-0157-and-later) `Copy Anchor Link`(앵커 링크 복사)

Orca에서 관리하는 계정 홈 경로가 Codex의 백그라운드 데몬 소켓에서 사용하기에 너무 길면, Orca는 해당 홈에서 데몬을 비활성화하여 Codex가 시작될 수 있게 합니다. 이는 에이전트 선택기에서 Codex를 시작하거나 Orca 터미널에서 `codex`을 입력하는 경우 모두에 적용됩니다. Orca는 계정 데이터를 그대로 유지하며 시스템의 `~/.codex/config.toml`을 변경하지 않습니다.

영향을 받는 홈에서는 `codex agents`과 데몬 기반 재개 또는 계속 기능을 사용할 수 없습니다. Codex가 계속 `path must be shorter than SUN_LEN`을 보고하면 [문제 해결](/orca-docs-ko/docs/troubleshooting/)을 참조합니다.

## [각 Codex 터미널이 자체 서버에서 실행됨](/orca-docs-ko/docs/agents/codex/#each-codex-terminal-runs-its-own-server) `Copy Anchor Link`(앵커 링크 복사)

Codex 0.157 이상에서는 각 Codex 탭이 Orca 터미널에서 기본적으로 자체 백그라운드 서버를 실행합니다. 따라서 탭마다 에이전트 상태가 정확하게 유지되며, Codex 탭 하나를 닫아도 다른 탭의 연결이 끊기지 않습니다. 이 동작은 새 터미널에 적용됩니다. 업데이트할 때 이미 열려 있던 터미널은 다시 열 때까지 이전 동작을 유지합니다.

-   탭별 서버를 사용하면 Codex의 공유 서버 기능(백그라운드 실행, `codex agents`, Codex 데스크톱 앱 또는 IDE에서 연 세션)이 Orca에서 시작된 세션을 인식하지 못합니다.
-   대신 Codex의 서버를 공유하려면 새 터미널을 열기 전에 **`Settings → Agents → Separate server per Codex terminal`(설정 → 에이전트 → Codex 터미널별 별도 서버)**을 끄거나 `ORCA_CODEX_ISOLATE=0`을 설정합니다(예: 셸 시작 파일의 `export ORCA_CODEX_ISOLATE=0`). 그러면 공유 서버에서 Codex의 에이전트 개요를 다시 사용할 수 있습니다.
-   직접 시작한 Codex가 공유 서버에 연결되면 Orca가 해당 탭 상단에 알림을 표시합니다. 알림의 **`Fix`(수정)**를 선택하면 공유가 꺼지며, 업데이트 전에 열린 탭에서는 대신 새 터미널을 열도록 안내합니다.

## [중첩된 Task 하위 에이전트](/orca-docs-ko/docs/agents/codex/#nested-task-subagents) `Copy Anchor Link`(앵커 링크 복사)

Codex이 Task 하위 에이전트를 생성하면 Orca은 워크트리 에이전트 목록과 [`Agent Dashboard`(에이전트 대시보드)](/orca-docs-ko/docs/model/agents-sessions/#agent-dashboard)에서 상위 에이전트 아래의 하위 행으로 표시할 수 있습니다. 펼침 화살표를 열어 각 하위 에이전트를 확인하고, 하위 에이전트를 클릭해 상위 터미널에 포커스를 맞춥니다. 하위 에이전트에는 별도 창이 없습니다.

## [다른 에이전트로 인계](/orca-docs-ko/docs/agents/codex/#hand-off-to-another-agent) `Copy Anchor Link`(앵커 링크 복사)

에이전트 터미널의 헤더 또는 컨텍스트 메뉴에서 **`Hand Off to Agent`(에이전트에 인계)**를 선택합니다. Orca는 새 에이전트 세션(같거나 다른 CLI)을 시작하고 이전 대화 기록이나 캡처된 컨텍스트에서 제한된 분량의 인계 프롬프트를 삽입합니다. 원래 세션은 그대로 유지됩니다. 이는 `codex resume`와 다릅니다.

## [재시작 칩](/orca-docs-ko/docs/agents/codex/#restart-chip) `Copy Anchor Link`(앵커 링크 복사)

Codex이 종료되면 다시 시작 칩이 동일한 계정으로 에이전트를 다시 시작합니다. 세션 중에 계정을 교환하고 새 계정으로 다시 시작하려면 먼저 계정 전환기를 사용한 다음 다시 시작하세요.

## [사용량 및 속도 제한](/orca-docs-ko/docs/agents/codex/#usage--rate-limits) `Copy Anchor Link`(앵커 링크 복사)

Orca은 기존 Codex 로그인으로 활성 계정의 Codex 사용량을 가져와 상태 표시줄에 표시합니다. [사용량 및 속도 제한 추적](/orca-docs-ko/docs/agents/usage-tracking/)을 참조합니다.

## [Windows(WSL)의 Codex](/orca-docs-ko/docs/agents/codex/#codex-on-windows-wsl) `Copy Anchor Link`(앵커 링크 복사)

Windows에서 Codex는 macOS 및 Linux와 동일한 실제 `~/.codex` 홈에서 실행됩니다. 업데이트 후 Codex 터미널이 처음 나타날 때 Orca는 일회성 알림을 표시합니다. Codex가 폴더 신뢰 또는 명령 승인을 다시 요청할 수 있으며, Orca 안에서만 추가한 MCP 서버는 다시 추가해야 합니다. 이미 열려 있던 Codex 터미널은 다시 열 때까지 Orca의 이전 홈에서 계속 실행됩니다.

Windows에서 Orca는 호스트 설치 또는 WSL 배포판에서 Codex를 실행할 수 있습니다. 계정 전환기에서 WSL 호스팅 Codex 계정을 추가하면 Orca가 배포판 내부의 `~/.local/share/orca/codex-accounts/<id>/home` 아래에 격리된 계정 홈을 만들고, 인증 정보를 읽을 수 있도록 호스트의 `\\wsl.localhost\<distro>\...` 경로에 다시 매핑하며, 시작·핫스왑·속도 제한 조회를 선택한 배포판을 통해 라우팅합니다. 대상 배포판에 Codex가 설치되어 있지 않으면 **`Add account`(계정 추가)** 대화 상자에 바이너리가 없는 배포판을 알려 주는 조치 가능한 오류 메시지가 표시됩니다.
