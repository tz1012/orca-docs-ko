---
title: "Orca 기술 레지스트리 및 MCP"
sourceUrl: https://orca.dev/docs/cli/skills
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

npx skills add로 Orca 에이전트 스킬을 설치합니다. 간결한 하이브리드 스텁은 orca skills get을 통해 버전에 맞는 가이드를 불러오며, Orca은 npx 없이 이를 업데이트합니다.

Orca에는 에이전트가 스킬 디렉터리에 설치하는 **스킬**이 포함되어 있습니다. 공개 설치 패키지는 **하이브리드 검색 스텁**입니다. 에이전트가 Orca을 사용해야 하는 *시점*과 실행 중인 CLI에서 전체 가이드를 불러오는 방법을 알려 주는 짧은 `SKILL.md` 파일입니다. 명령 플래그는 바이너리에 있으므로 앱 버전과 달라질 수 없습니다.

## [설치 가능한 Orca 스킬](/orca-docs-ko/docs/cli/skills/#installable-orca-skills) `Copy Anchor Link`(앵커 링크 복사)

공개 Orca 저장소 및 스킬 이름과 함께 `npx skills add`을 사용합니다. 기본 에이전트 설정은 일반적으로 `orca-cli`, `orca-computer-use`, `orchestration`를 설치합니다.

`npx skills add`에는 [Node.js 22.20 이상](https://github.com/vercel-labs/skills#quick-start)이 필요합니다.

| 스킬 | 설치 | 용도 |
| --- | --- | --- |
| [`orca-cli`](/orca-docs-ko/docs/cli/skills/#orca-cli) | `npx skills add https://github.com/stablyai/orca --skill orca-cli --global` | 워크트리, 터미널, 파일, 자동화, 내장 브라우저를 다룹니다. |
| [`orchestration`](/orca-docs-ko/docs/cli/skills/#orchestration) | `npx skills add https://github.com/stablyai/orca --skill orchestration --global` | 다중 에이전트 실행, 작업, 감독되는 워커, 메시지, 게이트를 다룹니다. |
| [`orca-computer-use`](/orca-docs-ko/docs/cli/skills/#orca-computer-use) | `npx skills add https://github.com/stablyai/orca --skill orca-computer-use --global` | 접근성 트리와 안전한 UI 작업을 통해 데스크톱 앱을 제어합니다. |
| [`orca-linear`](/orca-docs-ko/docs/cli/skills/#orca-linear) | `npx skills add https://github.com/stablyai/orca --skill orca-linear --global` | `orca linear`을 통한 Linear 티켓 read/write을 다룹니다. |
| [`orca-emulator`](/orca-docs-ko/docs/cli/skills/#orca-emulator) | `npx skills add https://github.com/stablyai/orca --skill orca-emulator --global` | iOS Simulator를 제어합니다. |
| [`orca-emulator-android`](/orca-docs-ko/docs/cli/skills/#orca-emulator-android) | `npx skills add https://github.com/stablyai/orca --skill orca-emulator-android --global` | adb를 통해 Android emulator/device을 제어합니다. |
| [`orca-per-workspace-env`](/orca-docs-ko/docs/cli/skills/#orca-per-workspace-env) | `npx skills add https://github.com/stablyai/orca --skill orca-per-workspace-env --global` | 작업 공간별 환경 레시피(`orca.yaml`)를 다룹니다. |
| [`orca-plugin-authoring`](/orca-docs-ko/docs/cli/skills/#orca-plugin-authoring) | `npx skills add https://github.com/stablyai/orca --skill orca-plugin-authoring --global` | Orca 플러그인을 빌드하고 디버그하고 게시합니다. |

## [하이브리드 스텁과 실시간 가이드 비교](/orca-docs-ko/docs/cli/skills/#hybrid-stubs-vs-the-live-guide) `Copy Anchor Link`(앵커 링크 복사)

`npx skills add`을 실행한 후 에이전트에는 다음 내용을 담은 짧은 스텁이 표시됩니다.

1.  이 세션의 CLI 실행 파일을 확인합니다(`ORCA_CLI_COMMAND`, `orca-dev`, Linux의 `orca-ide`, 그 외에는 `orca`).
2.  전체 가이드를 불러옵니다. `orca skills get <topic>`을 사용하고 긴 가이드에는 `--full`을 사용합니다.
3.  `--json` 없이 `skills get`을 실행합니다. 이 명령은 가이드를 이스케이프된 한 줄로 묶습니다. 다른 명령에는 `--json`을 우선 사용하고 기억에 의존해 플래그를 만들어 내지 않습니다.

`Copy Text`(텍스트 복사)

```
orca skills list
orca skills get orca-cli
orca skills get orchestration --references
orca skills get orchestration --reference recovery-and-cleanup
orca skills get orchestration --full
```

가이드의 작업 게이트에는 조건부 참조의 이름이 지정되어 있습니다. `--reference <name>`은 이 중 하나만 출력하므로 에이전트가 전체 패키지 대신 커널과 해당 문서만 사용하며, `--references`은 이름을 나열합니다. 이름은 기본 이름(`recovery-and-cleanup`)이거나 가이드에 적힌 형식(`references/recovery-and-cleanup.md`)일 수 있습니다. `--full`은 여전히 커널과 모든 참조를 출력합니다.

스크립트에서 가이드를 구조화된 데이터로 사용해야 하면 `--json`을 추가합니다. 에이전트는 일반 Markdown을 읽습니다. `skills show`은 `skills get`의 별칭입니다.

## [스킬을 최신 상태로 유지](/orca-docs-ko/docs/cli/skills/#keep-skills-up-to-date) `Copy Anchor Link`(앵커 링크 복사)

Orca는 `npx`, Git, Node 또는 네트워크 없이 자체 스킬을 업데이트합니다. Orca의 수정되지 않은 복사본으로 간주하려면 폴더에 `SKILL.md`만 있고 해당 파일이 Orca가 배포한 버전과 일치해야 합니다. 해당 복사본만 제자리에서 다시 작성합니다(공유 `~/.agents/skills/<name>` 또는 `~/.claude/skills/<name>`과 같은 에이전트 스킬 폴더의 실제 폴더). 나머지는 그대로 유지하고 **`This copy differs from Orca's`(이 복사본은 배포본과 다름)** 또는 **`A different skill uses this name`(이 이름을 다른 스킬이 사용함)**으로 보고합니다. Orca는 자신이 생성하지 않은 폴더를 삭제하지 않습니다.

현재 Orca 빌드에 설치된 스킬의 새 버전이 포함되어 있으면 앱은 다음 작업을 수행합니다.

-   **`update available`(업데이트 사용 가능)** 알림과 배지를 표시합니다. 업데이트는 스킬이 이미 있는 위치만 변경하며 다른 에이전트에 스킬을 새로 추가하지 않습니다.
-   **`Update skills`(스킬 업데이트)**를 열어 모든 위치와 그곳에서 업데이트가 수행할 작업을 표시합니다. 상태는 **`No change`(변경 없음)**, **`Update`(업데이트)**, **`Link`(연결)** 또는 이유가 포함된 **`Update skipped`(업데이트 건너뜀)**입니다. 그대로 둔 복사본에는 기본적으로 꺼진 **`Replace`(교체)** 선택 항목이 있습니다. 교체하면 먼저 해당 복사본을 `~/.agents/.orca-skill-backups/`로 옮긴 뒤 그 자리에 Orca의 복사본을 넣습니다.
-   검토한 계획을 정확히 실행합니다. 대화 상자를 연 뒤 폴더가 변경되면 해당 스킬에 **`Changed since you reviewed it`(검토 후 변경됨)**이 표시되고 그 위치에는 아무것도 쓰지 않습니다.
-   **`Updated`(업데이트됨)**, **`Update skipped: This copy differs from Orca's`(업데이트 건너뜀: 이 복사본은 배포본과 다름)** 같은 스킬별 결과와 실행 중 상태 표시줄 영역을 표시합니다.

이 기능은 이 컴퓨터에 설치된 스킬을 대상으로 합니다. 앱은 아직 WSL 프로젝트, SSH 호스트, 페어링된 Orca 서버를 확인하지 않으므로 해당 환경에서는 `orca skills update`을 실행합니다.

헤드리스 호스트(SSH, 컨테이너, CI, `orca serve`)에서는 CLI를 사용합니다. CLI는 실행되는 컴퓨터에서 같은 플래너를 실행하며 Orca 앱이 실행 중일 필요가 **없습니다**.

`Copy Text`(텍스트 복사)

```
orca skills install                                      # list installable names
orca skills install --skill orca-cli --skill orchestration
orca skills install --skill orca-cli --agent claude,codex
orca skills update --all --dry-run                       # what would change, and the plan digest
orca skills update --all
orca skills update --all --force                         # also replace copies left alone (backup kept)
```

-   기본 범위는 **전역**입니다. 현재 프로젝트에만 적용하려면 `--local`을 전달합니다. Orca은 프로젝트에 이미 있는 에이전트 폴더에만 연결합니다.
-   Orca이 호스트에서 감지한 에이전트와 공유 `.agents/skills` 폴더를 대상으로 합니다. `--agent <name>[,<name>…]`으로 대상을 선택하거나 스킬 CLI의 `claude-code` 같은 키를 계속 사용할 수 있으며, 공유 폴더만 대상으로 하려면 `--agent universal`을 사용합니다.
-   `update`은 스킬이 이미 있는 위치만 변경하고, `install`은 새로 감지된 에이전트를 포함해 스킬을 추가합니다.
-   `--dry-run`은 아무것도 쓰지 않고 계획과 다이제스트를 출력합니다. 실제 실행은 계획을 다시 세우고 계획이 여전히 일치하는 동안에만 씁니다.
-   `--json`은 시험 실행과 실제 실행에 모두 사용할 수 있습니다. 실행 중 위치 하나라도 실패하거나 변경되면 종료 코드는 1입니다. 그대로 둔 폴더는 경고로 처리됩니다.

## [`Skills`(스킬) 페이지에서 설치 및 삭제](/orca-docs-ko/docs/cli/skills/#install-and-delete-from-the-skills-page) `Copy Anchor Link`(앵커 링크 복사)

앱 내 설치에서 작업 공간 대상을 요청하면 작업 공간 이름이나 종류(**`worktree`(작업 트리)** / **`folder`(폴더)**)로 선택기를 검색합니다. 에이전트 선택기는 Orca가 항상 포함하는 디렉터리와 선택할 수 있는 추가 에이전트 디렉터리를 구분하므로, 계속하기 전에 정확한 설치 대상을 검토할 수 있습니다.

검색된 스킬을 제거하려면 작업 메뉴를 열고 **`Delete…`(삭제…)**를 선택합니다. 여러 스킬을 제거하려면 페이지의 **`More actions`(추가 작업)** 메뉴를 열고 **`Delete skills…`(스킬 삭제…)**를 선택한 다음 삭제할 수 있는 결과를 선택합니다. Orca는 확인 전에 번들에 포함되었거나, 플러그인에서 관리되거나, 읽기 전용이거나, 제거 가능한 스킬 폴더 밖에 있는 등의 이유로 복사본을 삭제할 수 없는 이유를 설명합니다. 이는 공유 링크로 설치된 복사본을 관리하는 **`Manage installs`(설치 관리)**와 별개입니다.

## [호스트 간 비공개 스킬 공유](/orca-docs-ko/docs/cli/skills/#share-private-skills-between-hosts) `Copy Anchor Link`(앵커 링크 복사)

**`Skills → Share skills`(스킬 → 스킬 공유)**을 열어 하나의 스킬 또는 번들을 검색 목록에 표시되지 않고 취소 가능한 링크 하나로 게시합니다. 게시하려면 Orca 계정이 필요합니다. 게시하기 전에 포함된 파일, 스크립트, 실행 파일, 다이제스트 및 선택적 릴리스 정보를 검토합니다. 게시된 각 버전은 변경할 수 없으므로 이후의 로컬 편집 내용이 수신자가 설치하는 항목을 예고 없이 변경하지 않습니다.

활성 링크가 있는 사람은 로그인하지 않고 공유 스킬을 확인하고 설치할 수 있으므로 링크를 자격 증명처럼 취급합니다. 수신자는 정확한 버전을 검토하고 모든 스킬 또는 일부를 선택한 다음 이 컴퓨터, 페어링된 Orca 런타임, WSL 또는 SSH 호스트에서 전역이나 워크스페이스 범위를 선택합니다. 사용자가 변경했거나 Orca가 설치하지 않은 로컬 복사본은 기본적으로 유지됩니다. 삭제하고 교체할 복사본만 선택합니다. **`Skills → Manage installs`(스킬 → 설치 관리)**에서 Orca가 설치한 복사본을 업데이트, 롤백 또는 제거하고 **`Settings → Share Skills`(설정 → 스킬 공유)**에서 활성 링크를 복사하거나 취소합니다. 링크를 취소하면 이후 액세스가 차단되지만 이미 설치된 복사본은 제거되지 않습니다.

별도로 제공되며 기본적으로 꺼져 있는 **`Settings → Share Skills → Allow agents and the Orca CLI to publish skill links`(설정 → 스킬 공유 → 에이전트 및 CLI의 스킬 링크 게시 허용)** 권한을 활성화하면 에이전트가 CLI에서 명시적으로 이름을 지정한 집합을 게시할 수 있습니다:

`Copy Text`(텍스트 복사)

```
orca skills installed --json
orca skills share --skill frontend --skill testing --bundle-name "Team Toolkit" --json
```

`skills installed`는 로컬 경로를 노출하지 않는 안전한 선택자를 반환합니다. `skills share`는 정확한 검색 ID 또는 모호하지 않은 이름을 허용하며, 임의의 경로나 `--all`은 허용하지 않습니다.

## [orca-cli](/orca-docs-ko/docs/cli/skills/#orca-cli) `Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
npx skills add https://github.com/stablyai/orca --skill orca-cli --global
```

설치 후 `orca skills get orca-cli`로 버전에 맞는 명령 가이드를 불러옵니다. [Orca CLI](/orca-docs-ko/docs/cli/overview/)를 참조합니다.

## [orchestration](/orca-docs-ko/docs/cli/skills/#orchestration) `Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
npx skills add https://github.com/stablyai/orca --skill orchestration --global
```

에이전트가 실행, 작업, 감독되는 워커, 결정 게이트를 통해 다른 에이전트를 조정해야 할 때 사용합니다. [Orchestration](/orca-docs-ko/docs/cli/orchestration/)을 참조합니다. 오케스트레이션 상태를 변경하기 전에는 항상 `orca skills get orchestration --full`을 불러옵니다. 이전 `orchestration run` 명령은 폐기되었습니다.

## [orca-computer-use](/orca-docs-ko/docs/cli/skills/#orca-computer-use) `Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
npx skills add https://github.com/stablyai/orca --skill orca-computer-use --global
```

에이전트가 로컬 데스크톱 앱 창을 검사하고 조작해야 할 때 사용합니다. [컴퓨터 사용](/orca-docs-ko/docs/cli/computer-use/)을 참조합니다.

## [orca-linear](/orca-docs-ko/docs/cli/skills/#orca-linear) `Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
npx skills add https://github.com/stablyai/orca --skill orca-linear --global
```

에이전트는 티켓을 변경하기 전에 `orca skills get orca-linear`을 불러와야 합니다. `issue --full`, `save-issue`, `list-issues`, 관계, 완료 시 첨부 및 댓글 흐름, 신뢰할 수 없는 티켓 규칙을 다룹니다. 기존 `linear-tickets` 설치도 계속 확인됩니다. [CLI 참조 → Linear](/orca-docs-ko/docs/cli/reference/#linear)을 참조합니다.

## [orca-emulator](/orca-docs-ko/docs/cli/skills/#orca-emulator) `Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
npx skills add https://github.com/stablyai/orca --skill orca-emulator --global
```

에이전트가 `orca emulator` 명령을 통해 Orca 내부에서 iOS 시뮬레이터를 제어해야 하는 경우 이 기능을 사용하세요.

## [orca-emulator-android](/orca-docs-ko/docs/cli/skills/#orca-emulator-android) `Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
npx skills add https://github.com/stablyai/orca --skill orca-emulator-android --global
```

adb로 연결된 Android AVDs/devices에서 list/boot, tap/swipe/type, 하드웨어 버튼, install/launch, 권한, 접근성 트리 및 logcat을 사용할 때 적용합니다. `orca skills get orca-emulator-android`로 세부 정보를 불러옵니다.

## [orca-per-workspace-env](/orca-docs-ko/docs/cli/skills/#orca-per-workspace-env) `Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
npx skills add https://github.com/stablyai/orca --skill orca-per-workspace-env --global
```

`orca.yaml`에서 작업 공간별 환경 레시피를 설정하거나 디버그할 때 사용합니다. [Orca 실행 방식](/orca-docs-ko/docs/ways-to-run/#4-cloud-vms-per-workspace-environments)을 참조합니다.

## [orca-plugin-authoring](/orca-docs-ko/docs/cli/skills/#orca-plugin-authoring) `Copy Anchor Link`(앵커 링크 복사)

실습 예제로 [테마를 빌드하여 사용자 지정 카탈로그에 게시](/orca-docs-ko/docs/plugins/publish/)합니다.

`Copy Text`(텍스트 복사)

```
npx skills add https://github.com/stablyai/orca --skill orca-plugin-authoring --global
```

에이전트가 테마, 구문, 사용자 지정 편집기, TSX 구성 요소 패널, 워커 명령 같은 Orca 플러그인을 만들고 디버그하고 테스트하거나 게시해야 할 때 사용합니다. `orca skills get orca-plugin-authoring`으로 불러옵니다. 참조 문서(구성 요소, 호스트 API, 이벤트, 매니페스트 필드, CLI)는 실행 중인 Orca에서 생성됩니다.

## [검색 소스](/orca-docs-ko/docs/cli/skills/#discovery-sources) `Copy Anchor Link`(앵커 링크 복사)

Orca의 스킬 UI는 Claude, Codex, Agent Skills 및 **OMP**(`~/.omp/agent/skills`)의 설치된 스킬 홈을 검사하므로 해당 위치에 배치된 스킬은 수동 심볼릭 링크 없이 표시됩니다.

## [직접 만든 스킬 추가](/orca-docs-ko/docs/cli/skills/#add-your-own-skills) `Copy Anchor Link`(앵커 링크 복사)

`skills/<name>/SKILL.md` 파일이 있는 모든 저장소는 `npx skills add`를 통해 설치할 수 있습니다. 에이전트에게 내부 저장소를 지정하여 회사별 권한을 부여하세요.

## [MCP 서버](/orca-docs-ko/docs/cli/skills/#mcp-servers) `Copy Anchor Link`(앵커 링크 복사)

Model Context Protocol(MCP) 서버는 외부 도구를 호환되는 에이전트에 노출합니다. **`Settings → MCP servers`(설정 → MCP 서버)**(Orca에 스킬 페이지가 있다면 **`Settings → Skills & MCP`(설정 → 스킬 및 MCP)**)에서 추가하면 선택한 에이전트의 새 세션에서 사용할 수 있습니다. [MCP 서버](/orca-docs-ko/docs/agents/mcp-servers/)를 참조합니다.
