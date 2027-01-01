---
title: "다중 저장소 프로젝트 및 작업 폴더"
sourceUrl: https://orca.dev/docs/model/multi-repo-projects
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Git 저장소와 일반 폴더를 작업 트리가 서로 맞춰지고 저장소별 `Source Control`(소스 제어)을 제공하는 연동된 작업 폴더로 묶습니다.

서로 관련된 저장소와 Git이 아닌 폴더를 하나의 **`Multi-Repo Project`(다중 저장소 프로젝트)**로 묶고, 새 로컬 작업공간마다 필요한 저장소를 선택합니다.

## [다중 저장소 프로젝트 만들기](/orca-docs-ko/docs/model/multi-repo-projects/#creating-a-multi-repo-project)`Copy Anchor Link`(앵커 링크 복사)

다중 저장소 프로젝트는 두 가지 방법으로 만들 수 있습니다.

1.  **중첩 저장소가 있는 상위 폴더 추가** — **`Add project`(프로젝트 추가)**를 선택하고 Git 저장소가 아닌 상위 폴더를 지정합니다. 예를 들어 `~/code/acme-platform` 안에 `api/`, `web/`, `infra/` 및 `AGENTS.md` 또는 `docker-compose.yml` 같은 일반 파일이 있을 수 있습니다. Orca은 루트 `.gitignore`에서 무시된 최상위 하위 저장소를 포함해 중첩된 Git 저장소를 검색하고, 해당 상위 폴더를 기준으로 **`Multi-Repo Project`(다중 저장소 프로젝트)**를 만듭니다.
2.  **기존 프로젝트에 구성원 추가** — **`Project Settings → Repositories & folders`(프로젝트 설정 → 저장소 및 폴더)**를 열고 **`Add`(추가)**를 클릭합니다. 기존 저장소를 연결하거나 디스크에서 저장소 또는 일반 폴더를 추가하고, 폴더 기준 위치를 다시 검색해 새로 복제된 저장소를 찾을 수 있습니다.

## [여러 컴퓨터의 폴더 프로젝트](/orca-docs-ko/docs/model/multi-repo-projects/#folder-projects-on-multiple-machines)`Copy Anchor Link`(앵커 링크 복사)

**`New workspace`(새 작업공간)**에서 해당 호스트의 **`Set project location`(프로젝트 위치 설정)**을 선택하고 폴더를 지정하면 폴더 프로젝트를 다른 호스트의 기존 폴더에 연결할 수 있습니다. 호스트마다 자체 폴더를 사용하며, 프로젝트를 연결해도 파일을 복사하거나 동기화하지 않습니다. 다른 컴퓨터를 연결하는 방법은 [원격 서버](/orca-docs-ko/docs/remote-servers/)를 참조하세요.

## [연동된 작업 트리(Task Folder)](/orca-docs-ko/docs/model/multi-repo-projects/#coordinated-worktrees-task-folders)`Copy Anchor Link`(앵커 링크 복사)

Multi-Repo Project에서 새 작업공간을 만들면 Orca이 선택한 각 저장소에 같은 브랜치의 격리된 Git 작업 트리를 만들고 이를 포함하는 **Task Folder(작업 폴더)**를 구성합니다.

-   **일반 폴더를 기준으로 하는 프로젝트**는 새 작업 디렉터리(예: `checkout-flow/`)를 만들고, 브랜치가 맞춰진 구성원 작업 트리(`checkout-flow/api`, `checkout-flow/web`, `checkout-flow/infra`)를 배치합니다. 또한 상위 및 중간 디렉터리의 `AGENTS.md` 같은 일반 파일을 링크합니다. Orca은 생성 시 `docs/` 같은 작은 일반 디렉터리 안의 파일도 링크합니다. **파일 링크를 통해 쓰면 원본이 변경됩니다.** 링크를 삭제하거나 작업 폴더에 새 파일을 만들어도 상위 디렉터리는 변경되지 않습니다.
-   자동 검색은 심볼릭 링크, 중첩된 체크아웃, 작업 폴더, Orca 메타데이터, 큰 디렉터리를 건너뜁니다. 검색 한도는 하위 트리마다 디렉터리 방문을 포함해 4,096개 항목입니다. 실시간으로 공유할 디렉터리는 폴더를 명시적으로 추가합니다. 해당 공유 디렉터리 안의 변경과 삭제는 원본에도 영향을 줍니다.
-   **Git 저장소를 기준으로 하는 프로젝트**는 기준 작업 트리와 선택한 각 추가 저장소의 동반 작업 트리를 만들고, Git이 아닌 폴더 구성원에는 심볼릭 링크를 만듭니다.
-   에이전트와 터미널은 공유 작업 루트에서 열리므로 한 세션에서 모든 구성원 저장소를 읽고 검색하고 편집할 수 있습니다.
-   작업을 삭제하기 전에 새 파일을 포함해 **각** 체크아웃의 변경 사항을 커밋하거나 stash합니다. 삭제하면 작업의 작업 트리와 링크가 제거됩니다. 공유 파일과 원본 저장소는 디스크에 남습니다.

구성원 변경은 새 작업부터 적용됩니다. 이전 작업 폴더에는 제외한 저장소의 링크가 남아 있을 수 있으므로 파일을 편집하기 전에 링크가 가리키는 위치를 확인합니다. 체크아웃을 옮겼다면 스테이징된 작업을 보존할 수 있도록 원래 디렉터리를 기록된 경로로 되돌리고 Source Control을 새로 고칩니다.

## [구성원별 원격 저장소 및 기준 브랜치](/orca-docs-ko/docs/model/multi-repo-projects/#per-member-remotes--base-branches)`Copy Anchor Link`(앵커 링크 복사)

다중 저장소 프로젝트의 저장소들은 서로 다른 원격 저장소나 기본 브랜치(예: `origin/main`, `upstream/develop`, `origin/master`)를 추적하는 경우가 많습니다.

-   **프로젝트 기본값**: **`Project Settings → Repositories & folders`(프로젝트 설정 → 저장소 및 폴더)**의 각 Git 구성원 카드에서 선택적으로 **`Remote`(원격 저장소)**(기본값 `origin`)와 **`Base branch`(기준 브랜치)**를 설정합니다.
-   **작업공간별 재정의**: **`New workspace`(새 작업공간)** 모달에서 **`Repos`(저장소)**를 펼쳐 저장소를 선택하고 브랜치 선택기로 각각의 시작 브랜치를 설정합니다. 새 브랜치 이름이 연결 저장소에 이미 존재하면 다른 이름을 선택합니다.

CLI에서는 `--member`을 반복 지정해 하나의 작업공간에 포함할 저장소를 선택합니다. 예를 들어 `orca worktree create --project example-app --name add-pagination --member api --member web`는 `api`과 `web`의 체크아웃을 만듭니다. 공유 폴더는 계속 사용할 수 있으며 Git 저장소를 루트로 하는 프로젝트에서는 루트 저장소가 반드시 필요합니다. `--member`를 생략하면 모든 저장소가 포함됩니다.

이름, 경로 또는 ID로 구성원을 선택합니다. 선택자가 여러 구성원과 일치하면 `--member id:<member-id>`을 사용합니다. 실행 호스트가 구성원 선택을 지원하고 프로젝트를 로컬에서 관리해야 합니다.

구성원에 설정한 원격 저장소는 기준 브랜치를 찾을 위치를 결정합니다. 게시할 위치는 Git push 설정으로 결정됩니다. fork를 사용한다면 각 저장소의 push 구성을 확인합니다.

## [작업 폴더의 소스 제어](/orca-docs-ko/docs/model/multi-repo-projects/#source-control-in-task-folders)`Copy Anchor Link`(앵커 링크 복사)

로컬 다중 저장소 작업 폴더에서는 오른쪽 사이드바의 **`Source Control`(소스 제어)** 패널 상단에서 저장소를 선택합니다. 해당 저장소의 브랜치, 변경된 파일, 커밋 상자가 패널에 나타납니다. Orca은 작업 간에 이동해도 선택을 기억합니다.

각 저장소를 개별적으로 스테이징하고 커밋하고 푸시하며 리뷰를 만듭니다. 게시하기 전에 선택한 저장소와 브랜치를 확인합니다. 사용할 수 있는 작업은 [커밋 및 푸시](/orca-docs-ko/docs/review/commit-push/)를 참조합니다.

원래 로컬 상위 폴더를 열면 `Source Control`(소스 제어)에 읽기 전용 개요가 표시됩니다. 격리된 변경 사항을 만들려면 작업공간을 생성합니다.

## [MCP 서버 및 비밀](/orca-docs-ko/docs/model/multi-repo-projects/#mcp-servers--secrets)`Copy Anchor Link`(앵커 링크 복사)

다중 저장소 프로젝트는 **`Settings → MCP servers`(설정 → MCP 서버)**(Orca에 스킬 페이지가 있다면 **`Settings → Skills & MCP`(설정 → 스킬 및 MCP)**)에서 **`All workspaces`(모든 작업공간)**용으로 구성한 전역 MCP 서버를 상속합니다. **`Project Settings → MCP servers`(프로젝트 설정 → MCP 서버)**를 열어 **`Inherited`(상속됨)** 상태인 전역 서버를 확인하고, 이 프로젝트에서 개별 서버를 **`Off here`(여기서 끄기)** 또는 **`Project override`(프로젝트 재정의)**로 재정의하거나 **`Manage global`(전역 관리)**로 바로 이동할 수 있습니다.

[**`Project Settings → Secrets & environment`(프로젝트 설정 → 비밀 및 환경)**](/orca-docs-ko/docs/model/secrets-and-environment/)에서 구성한 프로젝트 전체 환경 변수와 호스트에 연결된 비밀은 프로젝트 작업공간 안에서 시작하는 모든 터미널, 에이전트, 후크에 주입됩니다.

## [폴더 검색 프로젝트 그룹 업그레이드](/orca-docs-ko/docs/model/multi-repo-projects/#upgrading-folder-scan-project-groups)`Copy Anchor Link`(앵커 링크 복사)

상위 폴더를 검색해 만든 기존 폴더 기반 사이드바 그룹은 그룹 메뉴의 **`Upgrade to Multi-Repo Project`(Multi-Repo Project로 업그레이드)** 작업으로 Multi-Repo Project로 업그레이드할 수 있습니다. 열려 있는 작업공간 탭, diff 주석, 후크 신뢰 설정, 작업공간 계보가 유지됩니다. 반면 일반 시각적 사이드바 폴더는 관련 없는 프로젝트를 가볍게 묶는 용도로 그대로 남습니다.

## [작업 폴더와 봇 오케스트레이터](/orca-docs-ko/docs/model/multi-repo-projects/#task-folders-vs-a-bot-orchestrator)`Copy Anchor Link`(앵커 링크 복사)

하나의 에이전트 세션에서 함께 구성된 저장소 작업 트리들을 직접 읽고 편집하려면 **`Task Folder`(작업 폴더)**를 사용합니다. 장기간 실행되는 [오케스트레이터 역할의 봇](/orca-docs-ko/docs/bots/use-cases/#coordinate-a-feature-across-one-or-more-repos)은 각 저장소의 고유 규칙과 `CLAUDE.md`가 있는 자체 작업 트리로 별도의 워커를 배정하는 동안 코디네이터 하나가 몇 주에 걸쳐 프로젝트 맥락을 유지하도록 할 때 사용합니다. [봇 빠른 시작](/orca-docs-ko/docs/bots/)에서 설정 방법을 확인합니다.
