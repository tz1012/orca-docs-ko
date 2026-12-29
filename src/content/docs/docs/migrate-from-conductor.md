---
title: "Conductor에서 마이그레이션하기"
sourceUrl: https://orca.dev/docs/migrate-from-conductor
checkedAt: "2026-12-29T01:04:14.988Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Conductor 워크트리를 Orca에서 열고 설정 스크립트를 옮긴 다음, Conductor Cloud가 종료되기 전에 클라우드 작업을 포함한 에이전트 세션을 이어서 진행합니다.

Conductor와 Orca은 같은 모델을 사용합니다. 각 작업에는 자체 브랜치의 git 워크트리가 하나씩 있고 그 안에서 에이전트가 작업합니다. Conductor 워크스페이스는 일반 git 워크트리이므로 Orca에서 제자리 그대로 열 수 있습니다. 아무것도 복사하거나 이동하지 않으며 커밋하지 않은 변경 사항도 원래 위치에 남습니다.

일정: Conductor Cloud는 2026년 11월 20일에 종료되며 Conductor 데스크톱 앱은 2027년 초까지 지원됩니다.

Conductor Cloud를 사용했습니까?

클라우드 워크스페이스는 Mac에 없으므로 아직 Orca에서 볼 수 없습니다. 아래 단계를 진행하기 전에 이 페이지 끝의 [Conductor Cloud 작업 옮기기](/orca-docs-ko/docs/migrate-from-conductor/#move-your-conductor-cloud-work)를 따라 해당 작업을 저장합니다. Conductor Cloud는 **2026년 11월 13일**부터 읽기 전용으로 전환되고 **2026년 11월 20일**부터 클라우드 데이터를 삭제하기 시작합니다.

## [한눈에 보기](/orca-docs-ko/docs/migrate-from-conductor/#at-a-glance) `Copy Anchor Link`(앵커 링크 복사)

| Conductor | Orca |
| --- | --- |
| 워크스페이스 | [워크트리](/orca-docs-ko/docs/model/worktrees/) — 자체 브랜치, 파일, 에이전트 터미널을 가집니다 |
| `~/conductor/workspaces/<repo>/<name>` | 현재 위치 그대로 Orca에 표시됩니다(기본적으로 숨김). 새 Orca 워크스페이스는 Orca의 워크스페이스 폴더에 생성됩니다 |
| `conductor.json` 설정 및 보관 스크립트 | `scripts.setup` 및 `scripts.archive`을 `orca.yaml`에 지정합니다 |
| `Run`(실행) 버튼 및 작업 | [`Quick Commands`(빠른 명령)](/orca-docs-ko/docs/terminal/#quick-commands) — 한 번 클릭하면 터미널 탭을 열어 실행합니다 |
| `CONDUCTOR_ROOT_PATH` | `ORCA_ROOT_PATH` — Orca은 설정 및 보관 스크립트용 `CONDUCTOR_ROOT_PATH`도 계속 설정합니다 |
| `CONDUCTOR_WORKSPACE_PATH` | `ORCA_WORKTREE_PATH` |
| `CONDUCTOR_WORKSPACE_NAME` | `ORCA_WORKSPACE_NAME` |
| `CONDUCTOR_PORT` | 없음 — Orca은 포트를 할당하지 않습니다 |
| 워크스페이스 보관 | 워크트리를 삭제합니다 |
| diff, PR, 검사 | [diff 뷰어](/orca-docs-ko/docs/review/diff-viewer/), [커밋 및 푸시](/orca-docs-ko/docs/review/commit-push/), [GitHub](/orca-docs-ko/docs/review/github/) |
| 채팅 | [`Chat UI`(채팅 UI)](/orca-docs-ko/docs/agents/native-chat/) — **`Settings → Agents → Open agents as → Chat`(설정 → 에이전트 → 에이전트 열기 방식 → 채팅)**에서 켭니다 |
| Conductor Cloud | 사용자가 제어하는 컴퓨터의 [Remote Orca Server](/orca-docs-ko/docs/remote-servers/) 또는 [Cloud VMs](/orca-docs-ko/docs/ways-to-run/#4-cloud-vms-per-workspace-environments) |
| iOS 앱 | iOS 및 Android용 [Orca mobile](/orca-docs-ko/docs/mobile/) |

## [1\. 저장소 추가하기](/orca-docs-ko/docs/migrate-from-conductor/#1-add-your-repos) `Copy Anchor Link`(앵커 링크 복사)

[Orca 설치](/orca-docs-ko/docs/install/)를 마친 다음 사이드바 상단의 **`Add project`(프로젝트 추가)**를 클릭하고 새 클론이 아니라 **Conductor에서 사용하던 동일한 체크아웃**을 선택합니다. Conductor의 워크스페이스는 해당 체크아웃의 워크트리이며 Orca은 이를 통해 워크스페이스를 찾습니다.

어느 체크아웃인지 확실하지 않다면 Conductor 워크스페이스 안에서 다음 명령을 실행합니다.

`Copy Text`(텍스트 복사)

```
git rev-parse --path-format=absolute --git-common-dir
```

이 명령은 `.git`으로 끝나는 경로를 출력합니다. 이를 포함하는 폴더가 추가할 체크아웃입니다.

## [2\. Conductor 워크트리 표시하기](/orca-docs-ko/docs/migrate-from-conductor/#2-show-your-conductor-worktrees) `Copy Anchor Link`(앵커 링크 복사)

Orca은 사용자가 표시하도록 선택하기 전까지 자체적으로 만들지 않은 워크트리를 숨깁니다.

1.  사이드바에서 프로젝트의 작업 메뉴를 열고 **`Show hidden worktrees`(숨겨진 워크트리 표시)**를 선택합니다. 기본적으로 표시되는 경우에는 **`Hide non-Orca worktrees`(외부 워크트리 숨기기)**로 표시됩니다.
2.  **`Non-Orca worktrees`(외부 워크트리)**에서 여전히 숨김으로 나열된 각 Conductor 워크스페이스 옆의 **`Show`(표시)**를 클릭합니다. 일반적으로 `~/conductor/workspaces/` 아래에 있으며 이전 Conductor 버전에서는 저장소 안의 `.conductor/` 폴더에 있을 수도 있습니다.

각 워크트리의 경로, 브랜치, 커밋하지 않은 변경 사항은 유지됩니다. 이미 설정되어 있으므로 Orca은 설정을 실행하지 않습니다.

목록에 워크스페이스가 없다면 1단계의 체크아웃에서 `git worktree list`을 실행해 해당 저장소에 속하는지 확인합니다.

Conductor에서 이 워크스페이스를 보관하지 않습니다

Conductor에서 워크스페이스를 보관하면 해당 폴더가 삭제되며 이제 그 폴더는 Orca 워크트리이기도 합니다. 대신 Conductor를 종료합니다.

## [3\. 스크립트 옮기기](/orca-docs-ko/docs/migrate-from-conductor/#3-move-your-scripts) `Copy Anchor Link`(앵커 링크 복사)

### [에이전트에게 맡기기](/orca-docs-ko/docs/migrate-from-conductor/#let-an-agent-do-it) `Copy Anchor Link`(앵커 링크 복사)

저장소의 워크트리를 열고 에이전트에게 다음과 같이 요청합니다.

`Copy Text`(텍스트 복사)

```
Convert this repo's Conductor config (conductor.json or .conductor/settings.toml) into orca.yaml,
following https://orca.dev/docs/migrate-from-conductor. Map CONDUCTOR_* variables to ORCA_*,
drop CONDUCTOR_PORT, and list the run actions so I can save them as Quick Commands.
```

직접 수행하려면 설정 및 보관 스크립트에 대해 아래 두 옵션 중 하나를 선택하고, 두 옵션을 모두 사용한다면 뒤의 참고 사항을 확인한 다음 실행 작업을 `Quick Commands`(빠른 명령)으로 저장합니다.

### [옵션 A: 감지된 명령 저장하기(본인만 사용)](/orca-docs-ko/docs/migrate-from-conductor/#option-a-save-the-detected-command-just-you) `Copy Anchor Link`(앵커 링크 복사)

프로젝트에 `conductor.json`이 있고 아직 Orca 설정이 없으면 사이드바에 **`Add a setup script`(설정 스크립트 추가)** 카드가 나타납니다. 이 카드에는 *`Found a setup command in conductor.json`(설정 파일에서 설정 명령을 찾음)*이 표시됩니다. **`Save local setup`(로컬 설정 저장)**을 클릭합니다. Orca은 `setup` 및 `archive` 스크립트를 **`Project Settings → Hooks & cleanup`(프로젝트 설정 → 후크 및 정리)**의 로컬 명령으로 저장한 다음 이 프로젝트의 새 워크트리마다 `setup`을 실행하고 삭제하기 전에 `archive`을 실행합니다. 실행 스크립트는 건너뛰므로 [`Quick Command`(빠른 명령)](/orca-docs-ko/docs/migrate-from-conductor/#run-button-and-actions-quick-commands)으로 저장해야 하며, `.conductor/settings.toml`은 읽지 않으므로 해당 명령을 직접 복사합니다.

### [옵션 B: `orca.yaml` 커밋하기(팀 전체 사용)](/orca-docs-ko/docs/migrate-from-conductor/#option-b-commit-orcayaml-your-whole-team) `Copy Anchor Link`(앵커 링크 복사)

저장소 루트의 `orca.yaml`에 스크립트를 넣습니다.

`Copy Text`(텍스트 복사)

```
scripts:
  setup: |
    bun install
    cp "$ORCA_ROOT_PATH/.env" .env
  archive: |
    docker compose down
```

-   `setup`은 Orca이 새 워크트리를 만든 직후 실행됩니다.
-   `archive`은 Orca이 워크트리를 삭제하기 전에 실행됩니다.

`orca.yaml`을 기본 브랜치에 병합하고 1단계의 체크아웃으로 가져옵니다. 새 워크트리는 시작 브랜치에서 `setup`을 읽고, 삭제할 때는 해당 체크아웃에서 `archive`을 읽습니다. 전체 수명 주기는 [워크트리](/orca-docs-ko/docs/model/worktrees/)를 참조합니다.

두 옵션을 모두 사용했습니까?

`orca.yaml`을 추가하기 전에 카드를 저장했다면 프로젝트의 **`Command source & orca.yaml`(명령 소스 및 설정 파일)** 설정(**`Project Settings → Hooks & cleanup`(프로젝트 설정 → 후크 및 정리)**)이 **`Local only`(로컬만)**로 되어 있어 `orca.yaml` 스크립트를 무시합니다. 이를 **`orca.yaml only`(설정 파일만)**로 설정합니다. 여기서는 **`Run both`(둘 다 실행)**를 사용하지 않습니다. 로컬 명령과 `orca.yaml` 스크립트를 연달아 실행하므로 마이그레이션한 동일한 명령이 두 번 실행됩니다.

### [`Run`(실행) 버튼 및 작업: `Quick Commands`(빠른 명령)](/orca-docs-ko/docs/migrate-from-conductor/#run-button-and-actions-quick-commands) `Copy Anchor Link`(앵커 링크 복사)

Conductor의 `Run`(실행) 버튼과 이름이 지정된 작업은 [`Quick Commands`(빠른 명령)](/orca-docs-ko/docs/terminal/#quick-commands)으로 전환됩니다. 각 작업을 레이블과 `bun dev` 또는 `bun test` 같은 명령으로 한 번씩 저장합니다. **`Settings → Quick Commands`(설정 → 빠른 명령)**에서 **`Add Command`(명령 추가)**를 사용하거나 워크트리 탭 표시줄의 `Quick Commands`(빠른 명령) 메뉴에서 **`\+ Command`(+ 명령)**를 사용합니다. 이 저장소의 워크트리에만 표시하려면 **`Project`(프로젝트)** 범위를 선택하고 모든 저장소에 표시하려면 **`Global`(전역)**을 선택합니다.

워크트리 탭 표시줄의 `Quick Commands`(빠른 명령) 버튼에서 명령을 실행합니다. Orca은 해당 워크트리에 새 터미널 탭을 열고 명령을 실행합니다. 명령을 기존 터미널에 삽입하려면 터미널을 마우스 오른쪽 버튼으로 클릭합니다. 같은 목록은 [Orca mobile](/orca-docs-ko/docs/mobile/#quick-commands)에도 있으며 [Remote Orca Server](/orca-docs-ko/docs/remote-servers/)의 워크트리에서도 사용할 수 있습니다.

### [변수 및 포트](/orca-docs-ko/docs/migrate-from-conductor/#variables-and-ports) `Copy Anchor Link`(앵커 링크 복사)

`CONDUCTOR_ROOT_PATH`을 읽는 스크립트는 계속 작동합니다. Orca은 이를 `ORCA_ROOT_PATH`과 같은 경로로 설정합니다. `CONDUCTOR_WORKSPACE_PATH`을 `ORCA_WORKTREE_PATH`로 바꾸거나 현재 디렉터리를 사용하고, `CONDUCTOR_WORKSPACE_NAME`을 `ORCA_WORKSPACE_NAME`로 바꿉니다.

Orca은 워크트리별로 포트를 예약하지 않으므로 `--port $CONDUCTOR_PORT`을 제거합니다. 대부분의 개발 서버는 사용 가능한 포트를 자체적으로 선택합니다.

`setup`에서 `.env`을 복사하는 방식도 작동하지만, 대신 `.worktreeinclude`에 git에서 무시되는 파일을 나열하면 Orca이 모든 새 워크트리로 복사합니다. [공유 디렉터리 및 git에서 무시되는 파일](/orca-docs-ko/docs/model/worktrees/#shared-directories--gitignored-files)을 참조합니다.

## [4\. 에이전트 작업 이어가기](/orca-docs-ko/docs/migrate-from-conductor/#4-pick-up-your-agents) `Copy Anchor Link`(앵커 링크 복사)

Claude Code, Codex, Cursor CLI 및 기타 [지원되는 에이전트](/orca-docs-ko/docs/agents/supported/)는 사용자가 이미 보유한 구독과 키를 사용합니다.

### [Conductor 채팅과 같은 화면을 위해 `Chat UI`(채팅 UI) 켜기](/orca-docs-ko/docs/migrate-from-conductor/#turn-on-chat-ui-for-the-conductor-chat-look) `Copy Anchor Link`(앵커 링크 복사)

Orca은 기본적으로 각 에이전트를 자체 터미널 CLI로 엽니다. 풍부한 메시지, 시각 자료, 이미지가 제공되는 Conductor와 같은 채팅 보기를 사용하려면 **`Settings → Agents`(설정 → 에이전트)**를 열고 **`Open agents as`(에이전트 열기 방식)**에서 **`Chat`(채팅)**을 선택합니다. 그러면 Claude Code과 Codex을 포함한 지원 에이전트의 새 세션이 채팅으로 열립니다. 이전에 일부 에이전트에 CLI를 선택해 터미널에 계속 남아 있다면 확인 창에서 **`Set all to Chat`(모두 채팅으로 설정)**을 클릭합니다. 이 페이지의 **`Installed`(설치됨)** 목록에서 에이전트마다 `Chat`(채팅) 또는 `CLI`(명령줄 인터페이스)를 계속 선택할 수 있습니다. [`Chat UI`(채팅 UI)](/orca-docs-ko/docs/agents/native-chat/)를 참조합니다.

### [Conductor 대화 재개하기](/orca-docs-ko/docs/migrate-from-conductor/#resume-a-conductor-conversation) `Copy Anchor Link`(앵커 링크 복사)

Conductor 대화를 이어서 진행하려면 워크트리를 선택하고 오른쪽 사이드바의 **`Agents`(에이전트)** 탭([에이전트 세션 기록](/orca-docs-ko/docs/agents/session-history/))을 연 다음 세션을 찾아 **`Resume`(재개)**을 클릭합니다. Orca은 에이전트 CLI가 일반적인 위치에 저장한 모든 대화 기록을 나열합니다. 예를 들어 `~/.claude`은 Claude Code의 저장 위치입니다. Claude Code 또는 Codex 대화를 채팅으로 이어가려면 세션 메뉴에서 **`Resume in New Chat`(새 채팅에서 재개)**을 선택합니다. 워크트리 경로가 유지되므로 해당 터미널에서 `claude --resume`을 사용해도 됩니다. Claude Code은 기본적으로 30일이 지난 세션을 제거하므로 오래된 채팅은 사라졌을 수 있습니다.

모든 Conductor 채팅의 사본을 보관하려면 Conductor의 **`Settings → Account → Export data`(설정 → 계정 → 데이터 내보내기)**를 사용합니다. Orca은 이 내보내기 파일을 가져올 수 없습니다.

## [5\. Conductor 사용 종료하기](/orca-docs-ko/docs/migrate-from-conductor/#5-retire-conductor) `Copy Anchor Link`(앵커 링크 복사)

1.  Conductor를 종료하고 `Trash`(휴지통)로 옮깁니다.
2.  워크트리가 하나라도 남아 있는 동안에는 `~/conductor/workspaces/` 또는 저장소의 `.conductor/` 폴더를 유지합니다. 이 폴더를 삭제하면 작업도 삭제됩니다.
3.  이전 워크트리에서 작업을 마치면 Orca에서 삭제합니다. Orca은 보관 스크립트를 실행하고 폴더를 제거한 뒤 브랜치가 완전히 병합되었다면 삭제합니다. 병합되지 않은 브랜치는 유지됩니다. [보존되는 브랜치](/orca-docs-ko/docs/model/worktrees/#preserved-branches)를 참조합니다.
4.  이전 워크트리를 모두 제거한 후 각 저장소에서 `git worktree prune`을 실행합니다. 그러면 `~/conductor/workspaces/` 및 모든 `.conductor/` 폴더를 삭제할 수 있습니다.

~/conductor/ 삭제 전 확인 사항

Orca에 추가한 프로젝트가 `~/conductor/` 아래에 있다면(**`Transfer to local`(로컬로 전송)** 후에 흔히 발생함), 이 폴더는 모든 워크트리가 의존하는 저장소입니다. 이 폴더를 유지하거나 먼저 작업을 다른 클론으로 옮깁니다.

## [Conductor Cloud 작업 옮기기](/orca-docs-ko/docs/migrate-from-conductor/#move-your-conductor-cloud-work) `Copy Anchor Link`(앵커 링크 복사)

**2026년 11월 13일**에 Conductor Cloud는 읽기 전용으로 전환됩니다. 채팅을 읽고 데이터를 내보낼 수는 있지만 에이전트는 더 이상 메시지를 받지 않습니다. **2026년 11월 20일**에는 서비스가 종료되고 Conductor가 클라우드 데이터를 삭제하기 시작합니다.

Orca은 컴퓨터를 호스팅하지 않습니다. 클라우드 작업은 Mac이나 사용자가 제어하는 상시 가동 컴퓨터로 옮깁니다.

### [작업 저장하기](/orca-docs-ko/docs/migrate-from-conductor/#save-your-work) `Copy Anchor Link`(앵커 링크 복사)

가능하다면 11월 13일 전에 이 작업을 수행합니다.

1.  **모든 브랜치를 푸시합니다.** 새 파일을 포함한 모든 항목을 커밋하고(`git add -A`) 푸시합니다. `.env`처럼 git에서 무시되는 파일은 푸시되지 않으므로 안전한 곳에 복사합니다.
2.  **채팅을 내보냅니다.** Conductor에서 **`Settings → Account → Export data`(설정 → 계정 → 데이터 내보내기)**를 엽니다. 이것이 클라우드 채팅의 유일한 사본입니다.

### [Continue을 Mac에서 사용](/orca-docs-ko/docs/migrate-from-conductor/#continue-on-your-mac) `Copy Anchor Link`(앵커 링크 복사)

1.  Conductor에서 클라우드 워크스페이스를 마우스 오른쪽 버튼으로 클릭하고 **`Transfer to local`(로컬로 전송)**을 선택합니다. 그러면 워크스페이스와 채팅이 Mac으로 이동합니다.
2.  위의 1~4단계를 따릅니다.

전송된 워크스페이스는 사용자의 클론이 아니라 `~/conductor/` 아래에 있는 Conductor 자체 저장소 사본에 연결될 수 있습니다. 해당 워크스페이스 안에서 `git rev-parse --path-format=absolute --git-common-dir`을 실행합니다. 경로가 `~/conductor/` 아래에 있다면 그 폴더를 프로젝트로 추가합니다. 또는 브랜치를 이미 푸시했으므로 평소 사용하는 클론에서 새 워크트리를 만들고 `New Workspace`(새 워크스페이스) 작성 화면의 **`Branch from`(분기 기준)**에서 해당 원격 브랜치를 선택합니다.

### [노트북을 닫아도 에이전트 계속 실행하기](/orca-docs-ko/docs/migrate-from-conductor/#keep-agents-running-with-your-laptop-closed) `Copy Anchor Link`(앵커 링크 복사)

클라우드 워크스페이스는 자리를 비운 동안에도 계속 작동했습니다. Orca에서는 사용자가 소유한 컴퓨터에서 에이전트를 실행합니다. [Orca 실행 방식](/orca-docs-ko/docs/ways-to-run/)을 참조합니다.

-   **[Remote Orca Server](/orca-docs-ko/docs/remote-servers/)** — Mac mini, 홈 서버 또는 클라우드 VM에서 Orca을 계속 실행하고 노트북이나 [휴대전화](/orca-docs-ko/docs/mobile/)에서 연결합니다. 노트북이 절전 상태가 되어도 에이전트는 계속 작동합니다.
-   **[SSH](/orca-docs-ko/docs/ssh/)** — UI는 노트북에 유지하면서 임의의 SSH 호스트에서 워크트리를 실행합니다.
-   **[Cloud VMs](/orca-docs-ko/docs/ways-to-run/#4-cloud-vms-per-workspace-environments)** — Fly, Modal, Vercel Sandbox처럼 이미 사용하는 제공자에서 각 워크트리에 자체 샌드박스나 VM을 제공합니다.

해당 컴퓨터에 `git`과 에이전트 CLI를 설치하고 로그인합니다. 노트북의 로그인 정보는 이전되지 않습니다. 그런 다음 푸시한 브랜치에서 워크트리를 만들고 에이전트에게 어디서부터 이어서 진행할지 알려 줍니다. 예: *"이 브랜치의 작업을 이어서 진행해 주세요(Continue). 먼저 최근 커밋과 열려 있는 PR을 확인해 주세요."*

### [루틴 옮기기](/orca-docs-ko/docs/migrate-from-conductor/#move-your-routines) `Copy Anchor Link`(앵커 링크 복사)

각 Conductor 루틴을 [Orca 자동화](/orca-docs-ko/docs/cli/automations/)로 다시 만들고 Remote Orca Server에서 생성하여 노트북이 꺼져 있어도 일정에 따라 실행되도록 합니다.

## [관련 문서](/orca-docs-ko/docs/migrate-from-conductor/#related) `Copy Anchor Link`(앵커 링크 복사)

-   [3개 에이전트로 진행하는 첫 세션](/orca-docs-ko/docs/first-session/)
-   [워크트리](/orca-docs-ko/docs/model/worktrees/)
-   [에이전트 세션 기록](/orca-docs-ko/docs/agents/session-history/)
-   [Orca 실행 방식](/orca-docs-ko/docs/ways-to-run/)
-   [문제 해결](/orca-docs-ko/docs/troubleshooting/)
