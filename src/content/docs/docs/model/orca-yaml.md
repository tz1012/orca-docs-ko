---
title: "orca.yaml 및 .worktreeinclude 구성"
sourceUrl: https://orca.dev/docs/model/orca-yaml
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

로컬 작업 트리 설정, 터미널 기본값, 공유 디렉터리, 복사할 파일을 설명합니다.

`orca.yaml`과 `.worktreeinclude`를 저장소 루트에 둡니다. `orca.yaml`는 프로젝트 기본값을 제공하고, `.worktreeinclude`는 새 작업 트리로 가져올 무시된 파일을 나열합니다. 다른 사용자도 같은 규칙을 사용할 수 있도록 이 구성 파일들을 커밋합니다. 비밀 정보는 이 파일들이 가리키는 무시된 파일에 보관합니다.

이 문서는 **로컬 Git 작업 트리**를 다룹니다. [폴더 작업공간](/orca-docs-ko/docs/model/worktrees/#multi-repo-project-groups--folder-workspaces)은 Git 체크아웃을 만들거나 이러한 copy/share 단계를 실행하지 않습니다. 다른 실행 대상은 [Orca 실행 방법](/orca-docs-ko/docs/ways-to-run/)을 참조하세요.

## [예](/orca-docs-ko/docs/model/orca-yaml/#example)`Copy Anchor Link`(앵커 링크 복사)

pnpm을 사용하는 프로젝트에서는 다음과 같이 설정 중에 종속성을 설치하고 에이전트 탭과 Git 상태 탭을 엽니다.

`Copy Text`(텍스트 복사)

```
scripts:
  setup: |
    pnpm install
  archive: |
    echo Workspace archived
setupAgentStartupPolicy: wait-for-setup
defaultTabs:
  - title: Agent
  - title: Git status
    command: git status --short
worktree:
  sharedDirectories:
    - .cache
```

`.cache` 디렉터리는 미리 존재해야 하며 기본 체크아웃에서 Git 무시 대상으로 지정되어 있어야 합니다. 첫 번째 탭에는 의도적으로 명령을 지정하지 않습니다. 데스크톱 생성 작성기가 에이전트를 시작하면 그 시작 명령이 첫 번째 탭에 구성된 명령보다 우선하기 때문입니다.

## [허용되는 키 및 기본값](/orca-docs-ko/docs/model/orca-yaml/#accepted-keys-and-defaults)`Copy Anchor Link`(앵커 링크 복사)

모든 키는 선택 사항입니다. 스크립트, 제목, 명령, 경로 값은 문자열이어야 합니다. Orca는 문자열의 앞뒤 공백을 제거하고 비어 있거나 크기 제한을 넘는 값은 버립니다. 잘못된 필드는 건너뛰지만 같은 수준의 유효한 필드는 계속 적용됩니다. 알 수 없는 키를 추가해도 별도의 동작이 구성되지는 않습니다.

| 키 | 허용되는 값 | 생략한 경우 |
| --- | --- | --- |
| `scripts.setup` | YAML 블록 스칼라(`|`)를 포함한 비어 있지 않은 스크립트 문자열입니다. 설정이 활성화되어 있으면 새 작업 트리에서 실행됩니다. | 프로젝트 설정 스크립트를 실행하지 않습니다. |
| `scripts.archive` | 비어 있지 않은 스크립트 문자열입니다. 후크가 활성화되어 있으면 작업 트리에서 archive/removal 전에 실행됩니다. | 프로젝트 아카이브 스크립트를 실행하지 않습니다. |
| `setupAgentStartupPolicy` | 정확히 `start-immediately` 또는 `wait-for-setup`이어야 합니다. | `start-immediately`이며, 로컬 **대기** 설정이 있으면 그 설정이 우선합니다. |
| `issueCommand` | 생성 작성기에서 연결된 GitHub/GitLab 항목에 사용할 비어 있지 않은 명령 템플릿입니다. | 프로젝트 템플릿을 사용하지 않습니다. 작성기는 내장 에이전트 프롬프트를 계속 제공할 수 있습니다. |
| `defaultTabs` | 선택적 `title`, `command`, `color`가 포함된 매핑 목록입니다. 각 항목에는 유효한 필드가 하나 이상 있어야 합니다. `color`에는 `#RGB` 또는 `#RRGGBB`을 사용할 수 있습니다. | 일반적인 초기 터미널 동작을 사용합니다. |
| `worktree.sharedDirectories` | 저장소를 기준으로 한 디렉터리 경로 목록입니다. 현재 존재하며 Git에서 무시되는 디렉터리만 공유됩니다. | 사용자의 `Settings`(설정)에 지정된 공유 경로만 적용됩니다. |
| `environmentRecipes` | 작업공간별 환경 레시피 목록입니다. 레시피 필드와 수명 주기 명령은 [Cloud VMs](/orca-docs-ko/docs/ways-to-run/#4-cloud-vms-per-workspace-environments)와 `orca-per-workspace-env` 스킬을 참조하세요. | 프로젝트 레시피를 사용하지 않습니다. |

`scripts`과 `worktree`는 매핑이어야 하며, `defaultTabs`, `environmentRecipes`, `sharedDirectories`는 목록이어야 합니다. `setupRunPolicy`과 `commandSourcePolicy`은 **`Settings`(설정) 값**이며, 허용되는 `orca.yaml` 키가 아닙니다.

### [구문 분석 실패 및 제한](/orca-docs-ko/docs/model/orca-yaml/#parse-failures-and-limits)`Copy Anchor Link`(앵커 링크 복사)

**YAML이 잘못되었거나 어느 위치에든 매핑 키가 중복되면 파일 전체가 거부됩니다.** Orca는 마지막 중복 값을 남기지 않습니다. 루트가 매핑이 아니거나, 별칭이 지나치게 확장되거나, 파일이 크기 제한을 넘어도 구성이 적용되지 않습니다. 중복 키를 허용하는 YAML 검사기를 통과했다고 해서 Orca가 그 파일을 허용한다는 뜻은 아닙니다.

| 제한 | 초과했을 때 결과 |
| --- | --- |
| 전체 파일: 256 KiB(UTF-8 262,144바이트) **및** UTF-16 코드 단위 262,144개 | 파일 전체를 거부합니다. |
| 각 문자열 필드: 64 KiB(UTF-8 65,536바이트) **및** UTF-16 코드 단위 65,536개(앞뒤 공백 제거 전 기준) | 해당 필드를 버립니다. |
| `defaultTabs`: 입력 항목 256개 | 탭 목록 전체를 버립니다. |
| `environmentRecipes`: 입력 항목 256개 | 레시피 진단을 표시하고 레시피 목록 전체를 버립니다. |
| `worktree.sharedDirectories`: 처음 100개 입력 항목 | 앞선 항목이 잘못되었거나 중복되어도 이후 항목은 무시합니다. |
| YAML 별칭 확장: 파서 `maxAliasCount` 100 | 파서의 확장 예산을 넘으면 파일 전체를 거부합니다. 이는 별칭 토큰 수를 단순히 세는 제한이 아닙니다. |

## [어떤 체크아웃이 구성을 제공합니까?](/orca-docs-ko/docs/model/orca-yaml/#which-checkout-supplies-the-configuration)`Copy Anchor Link`(앵커 링크 복사)

**기본 체크아웃**은 Orca에 등록된 저장소 폴더입니다. 새 작업 트리와 다른 브랜치에 있을 수 있습니다.

| 구성 | 읽어 오는 위치 |
| --- | --- |
| 설정 스크립트, 설정 시작 정책, `defaultTabs` | **새 작업 트리**의 `orca.yaml` |
| 공유 디렉터리 규칙과 원본 디렉터리 | **기본 체크아웃**의 `orca.yaml` 및 파일 시스템 |
| 복사 규칙과 원본 파일 | **기본 체크아웃**의 `.worktreeinclude` 및 파일 시스템 |
| 아카이브 스크립트 | **기본 체크아웃**의 `orca.yaml`. 작업 트리를 작업 디렉터리로 삼아 실행합니다. |
| 이슈 명령 | **기본 체크아웃**의 `.orca/issue-command`, 그 안의 `orca.yaml` |

기능 분기의 `.worktreeinclude` 또는 공유 디렉터리 목록을 변경해도 기본 체크아웃이 업데이트되지 않습니다. 다른 작업 트리를 만들기 전에 기본 체크아웃에 의도한 규칙이 있고 무시된 소스 경로가 있는지 확인하세요. 대신 설정 및 탭 기본값은 새 작업 트리에서 체크아웃된 개정을 따릅니다. 이러한 기본값은 생성 중에 적용됩니다. 기존 탭이나 파일을 동기화하지 않습니다.

## [설정, 보관 및 명령 선택](/orca-docs-ko/docs/model/orca-yaml/#setup-archive-and-command-selection)`Copy Anchor Link`(앵커 링크 복사)

**`Project Settings → Hooks & cleanup`(프로젝트 설정 → 후크 및 정리)**에서 설정을 자동으로 실행할지, 매번 물을지, 기본적으로 건너뛸지 정할 수 있습니다. 새 저장소는 기본적으로 설정을 실행합니다. [CLI](/orca-docs-ko/docs/cli/reference/#worktrees)는 `--setup run|skip|inherit`를 받으며, `inherit`는 해당 `Settings`(설정) 정책을 따릅니다. 파일이 유효하더라도 Orca의 명령 승인을 우회하지는 않습니다.

**`Command source & orca.yaml`(명령 원본 및 해당 항목)**은 설정 및 아카이브 스크립트를 제어합니다.

| `Settings`(설정) 선택 | 사용하는 스크립트 |
| --- | --- |
| **`orca.yaml only`(해당 항목만)** (`shared-only`) | YAML 후크만 사용하며 로컬 후크는 무시합니다. |
| **`Local only`(로컬만)** (`local-only`) | 로컬 후크만 사용하며 YAML 후크는 무시합니다. |
| **`Run both`(둘 다 실행)** (`run-both`) | YAML을 먼저 실행한 뒤 로컬 후크를 이어 붙여 하나의 스크립트로 실행합니다. |

저장된 소스 선택이 없으면 비어 있지 않은 로컬 후크는 해당 후크에 대해 `Local only`(로컬 전용)를 선택합니다. 그렇지 않으면 Orca는 `orca.yaml only`(해당 항목만)를 사용합니다. 공유 디렉터리는 이 명령 소스 선택과 무관합니다.

설정은 **`Setup`(설정)** 터미널에서 실행됩니다. macOS/Linux에서 Orca는 `set -e`를 사용하는 Bash 실행기를 만들고, 맨 앞의 `#!` 줄에 있는 지원 셸 옵션을 다시 적용합니다. 네이티브 Windows에서는 실행기가 `.cmd` 구문을 사용합니다. `if`, `for`, `( )` 블록, `rem`, `::`, 레이블, `^` 연속 구문은 작성된 그대로 실행됩니다. Orca는 각 명령 앞에 `call`를 넣어 npm과 pnpm의 `.cmd` 심이 스크립트로 돌아오도록 합니다. 블록 안의 줄을 포함해 어느 줄이든 실패하면 설정이 중지되며, 한 줄짜리 `for`는 마지막 반복이 끝난 뒤 검사됩니다. `exit /b N`는 설정 종료 코드를 지정합니다. 맨 앞의 POSIX 셸 `#!` 줄은 Git Bash가 구성되어 있고 사용 가능할 때만 Bash 사용을 선택합니다. 그렇지 않으면 `.cmd` 실행기가 어떤 명령도 실행하기 전에 스크립트를 거부합니다. 터미널을 PowerShell로 선택해도 설정 스크립트가 PowerShell 코드로 바뀌지는 않습니다.

Windows 작업공간에서 연결된 여러 저장소의 설정을 실행하면 모든 스크립트가 하나의 셸을 공유합니다. Git Bash를 사용하려면 Orca에서 선택하고 각 설정 스크립트를 `#!/usr/bin/env bash`로 시작합니다. cmd를 사용하려면 각 스크립트를 배치 구문으로 작성하고 인터프리터 지정 줄을 생략합니다. 스크립트에 두 형식이 혼재하면 Orca는 설정을 실행하기 전에 중단합니다.

다중 저장소 배치에서는 각 저장소가 서브루틴으로 실행됩니다. 저장소 전체에서 고유한 레이블 이름을 사용합니다. Orca는 일반 `exit`의 범위를 현재 서브루틴으로 한정합니다. 중첩된 `call :label` 안에서는 `exit 0`가 호출자로 돌아가며 그곳에서 설정이 계속됩니다. 해당 저장소의 설정을 종료하려면 스크립트 최상위 수준에서 `exit /b 0`를 실행합니다.

설정 실행기는 다음을 수신합니다.

| 변수 | 값 |
| --- | --- |
| `ORCA_ROOT_PATH` | 설정을 실행하는 저장소의 기본 체크아웃 경로입니다. |
| `ORCA_WORKTREE_PATH` | 해당 저장소의 새 체크아웃 경로입니다. |
| `ORCA_WORKSPACE_NAME` | 작업 트리 디렉터리의 기본 이름 또는 폴더 작업공간의 표시 이름입니다. |
| `CONDUCTOR_ROOT_PATH`, `GHOSTX_ROOT_PATH`, `SUPERSET_ROOT_PATH` | `ORCA_ROOT_PATH`의 별칭입니다. |
| `CONDUCTOR_WORKSPACE_PATH`, `SUPERSET_WORKSPACE_PATH` | `ORCA_WORKTREE_PATH`의 별칭입니다. |
| `CONDUCTOR_WORKSPACE_NAME`, `SUPERSET_WORKSPACE_NAME` | `ORCA_WORKSPACE_NAME`의 별칭입니다. |

경로와 셸 구문은 플랫폼에 따라 다릅니다. Bash에서는 `$ORCA_WORKTREE_PATH`을 사용하고 `%ORCA_WORKTREE_PATH%`는 `.cmd` 스크립트에서 사용합니다. `wait-for-setup`는 에이전트 시작 전에 설정이 성공적으로 완료될 때까지 기다립니다. YAML 또는 로컬 대기 설정에서 이를 활성화할 수 있습니다. 이 옵션은 시작 순서를 제어하며 설정 실행 여부에는 영향을 주지 않습니다.

아카이브 후크는 로컬 제거 전에 실행되며, CLI에서는 `--run-hooks`를 지정해야 활성화됩니다. 설정과 마찬가지로 macOS, Linux, WSL에서는 `set -e`를 사용해 실행하고 Windows에서는 처음 실패한 줄에서 중지합니다. 따라서 호출자가 실패를 명시적으로 허용하지 않으면 처리되지 않은 0이 아닌 종료 코드가 제거를 막습니다. 예상된 실패를 무시하려면 `|| true` 또는 `set +e`를 사용하세요.

### [터미널 기본값과 이슈 명령](/orca-docs-ko/docs/model/orca-yaml/#terminal-defaults-and-issue-commands)`Copy Anchor Link`(앵커 링크 복사)

`defaultTabs`는 새 작업 트리에 대해 터미널 탭을 한 번 생성합니다. 명령을 건너뛰어도 제목과 색상은 계속 적용됩니다. 탭 명령은 설정 실행 결정을 따르며 `Local only`(로컬 전용)(설정 명령 소스 정책 사용)에 의해 억제됩니다.

**데스크톱 생성 작성기**에서는 agent/startup 명령이 첫 번째 템플릿 탭을 사용하므로 **첫 번째 탭의 템플릿 명령은 실행되지 않습니다.** 이 탭은 에이전트용으로 남겨 두고 다른 명령은 뒤쪽 탭에 배치하세요. 반면 `--agent`를 사용한 로컬 CLI 생성은 구성된 탭과 별도로 시작 터미널을 하나 만들므로 허용된 템플릿 명령을 모두 실행할 수 있습니다. 탭 명령은 설정 완료를 기다리지 않으므로 설치된 종속성이 필요한 명령은 설정이 끝난 뒤 실행해야 합니다. 예제의 Git 상태 명령은 설치에 의존하지 않습니다.

`issueCommand`에는 자체 재정의가 있습니다. 비어 있지 않은 `.orca/issue-command` 콘텐츠가 YAML보다 우선합니다. 해당 로컬 파일을 지우면 공유 템플릿이 복원됩니다. 이는 setup/archive 명령 소스 선택과 별개입니다. 템플릿은 연결된 항목의 URL에 대해 `{{artifact_url}}`를 지원하고 해당 항목의 번호에 대해 레거시 `{{issue}}`를 지원합니다. 작성기는 템플릿을 사용할지 여부를 결정합니다. 공유 YAML 명령은 저장된 신뢰를 재사용할 수 있는 Orca의 승인 흐름을 사용합니다. 로컬 재정의는 사용자가 작성한 것으로 처리되며 해당 공유 명령 프롬프트를 트리거하지 않습니다.

`Copy Text`(텍스트 복사)

```
issueCommand: |
  echo "Linked item: {{artifact_url}}"
```

## [무시된 경로 공유 및 복사](/orca-docs-ko/docs/model/orca-yaml/#sharing-versus-copying-ignored-paths)`Copy Anchor Link`(앵커 링크 복사)

세 가지 방식 모두 기본 체크아웃을 기준으로 한 경로를 사용하며, 대상이 이미 있으면 그대로 둡니다. 먼저 `Settings`(설정) 경로를 적용하고, 그다음 YAML 공유 디렉터리, 마지막으로 include 복사를 적용합니다. 공유로 이미 존재하는 경로는 다시 복사하지 않습니다.

| 방식 | 원본 항목 | 새 로컬 작업 트리에서의 결과 |
| --- | --- | --- |
| **`Project Settings → Worktrees & files → Worktree shared paths`(프로젝트 설정 → 작업 트리 및 파일 → 작업 트리 공유 경로)** | 개인 저장소 설정에 지정한 기존 파일 또는 디렉터리 | 가능하면 macOS에서 APFS 클론 복사를 사용하고, 그렇지 않으면 링크를 만듭니다. 클론의 내용은 독립적이지만 링크를 통한 편집은 공유됩니다. |
| `worktree.sharedDirectories` | 기본 `orca.yaml`에 나열된, 현재 존재하며 **Git에서 무시되는 디렉터리**입니다. `Settings`(설정) 경로에 추가로 적용됩니다. | APFS에서도 항상 기본 디렉터리로 연결되는 링크를 만듭니다. Windows에서는 심볼릭 링크보다 디렉터리 정션을 먼저 시도합니다. 편집하면 공유 원본에 영향을 줍니다. |
| `.worktreeinclude` | 기본 체크아웃에 나열된, 현재 존재하며 **Git에서 무시되는 파일 또는 디렉터리**입니다. | 가능하면 APFS 클론 복사를 사용하고, 그렇지 않으면 일반 복사를 하는 비공유 사본입니다. 공유 링크로 대체하지 않습니다. |

YAML 공유 경로는 백슬래시를 `/`로 정규화하고 선행 `./` 및 후행 `/`를 제거하고 중복을 제거합니다. 절대 경로, 드라이브 접두사가 붙은 경로, 빈 경로 세그먼트, `.`/`..` 세그먼트 및 모든 `.git` 세그먼트는 거부됩니다. 파일, 누락된 디렉터리 또는 무시되지 않은 디렉터리는 건너뜁니다.

### [.worktreeinclude 형식과 복사 예산](/orca-docs-ko/docs/model/orca-yaml/#worktreeinclude-format-and-copy-budget)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
# .worktreeinclude
.env
.env.local
.vscode/settings.json
**/.envrc
**/generated-src/jooq/**
```

**한 줄에 항목 하나씩** 작성합니다. 빈 줄과 `#`으로 시작하는 줄은 무시하며 인라인 주석은 제거하지 않습니다. 실제로 존재하고 Git에서 무시하도록 지정한 항목만 복사합니다.

-   **리터럴 경로**는 `*`, `?` 또는 맨 앞의 `!`가 없는 줄입니다. 저장소 루트를 기준으로 하므로 `.env`와 `/.env`는 모두 루트의 `.env`만 의미합니다. 백슬래시, 맨 앞의 `./` 또는 `/`, 맨 뒤의 `/`는 정규화되며 중복은 제거됩니다. 상위 경로 탐색이나 `.git`이 없는 상대 경로를 사용합니다.
-   **패턴**은 나머지 모든 줄입니다. Git은 자체 `.gitignore` 규칙으로 패턴을 일치시킵니다. `**/.envrc`는 깊이와 관계없이 일치하고, 맨 앞의 `/`는 루트를 기준으로 지정하며, 맨 뒤의 `/`는 디렉터리만 일치시키고, `!`는 앞선 패턴과 일치하는 항목을 제외합니다. 구분자로는 `/`를 사용합니다. `.gitignore`에서와 같이 `!`로는 이미 일치한 디렉터리 내부의 파일을 제외할 수 없으므로 `cache/*`를 `cache/` 대신 사용한 뒤 `!cache/secret.json`을 작성합니다. `!`는 Git에서 무시하는 리터럴 경로를 제거하지 않습니다.

Orca는 패턴에 해당 디렉터리 또는 상위 디렉터리 중 하나의 이름이 명시된 경우에만 gitignore로 제외된 디렉터리 내부를 검색합니다. 이름이 명시된 상위 디렉터리 아래에서는 패턴이 일치할 수 있는 깊이까지만 조회합니다. `apps/*/.env`는 gitignore로 제외된 `apps/web/` 내부를 조회하지만 `apps/web/dist/` 내부는 조회하지 않습니다. `node_modules/`는 패턴에 자체 이름이 명시된 경우에만 검색하므로 `**/.envrc`은 그 내부를 조회하지 않으며, `**/generated-src/jooq/**`은 `generated-src/` 내부를 조회합니다. 다른 작업 트리를 포함하는 디렉터리는 패턴으로 복사되지 않습니다.

포함 파일은 256 KiB 이하의 일반 파일이어야 합니다. Orca는 유효한 리터럴 경로를 최대 1,000개까지 고려하며 패턴에 일치하는 항목을 최대 10,000개까지 복사합니다.

일반 include 복사는 복사 전에 측정한 값을 기준으로 새 작업 트리마다 **총 파일 바이트 2 GiB 및 파일 시스템 항목 50,000개**로 제한됩니다. APFS 클론은 바이트 예산은 사용하지 않지만 항목 예산은 사용하며, 일반 복사로 대체할 때는 바이트 예산 안에 들어야 합니다. 남은 예산을 초과하는 항목은 건너뛰고 생성 과정에서 경고를 표시합니다. 앞에서 거부된 항목도 제한된 크기 측정 순회를 소진할 수 있어 뒤의 항목은 측정되지 않을 수 있습니다. 이는 복사 중 파일 증가를 제한하는 할당량이 아니라 복사 허용 여부를 판단하는 한도입니다.

최상위 소스 심볼릭 링크를 복사하면 대상의 콘텐츠가 사용됩니다. 중첩된 심볼릭 링크는 링크로 유지되므로 심볼릭 링크를 통해 편집하면 해당 참조 대상에 여전히 영향을 미칠 수 있습니다. 큰 종속성 트리는 일반적으로 `.worktreeinclude`보다는 설정 단계에서 처리합니다.

## [구성이 아무 것도 하지 않는 것처럼 보일 때](/orca-docs-ko/docs/model/orca-yaml/#when-configuration-appears-to-do-nothing)`Copy Anchor Link`(앵커 링크 복사)

1.  위 표에서 올바른 체크아웃을 사용했는지 확인하고, 키 철자, 값 형식, 중복 키, 제한을 점검합니다. 구문 분석에 실패하면 설정, 탭, 공유 디렉터리가 모두 비활성화될 수 있습니다.
2.  설정 실행 정책, 명령 원본 선택, 승인, 첫 번째 탭 시작 동작을 확인합니다. `--setup run`는 실행 여부만 바꾸며 **`Local only`(로컬만)**를 재정의하지 않습니다.
3.  원본 경로가 기본 체크아웃에 존재하는지, `sharedDirectories`에 지정한 경로가 디렉터리인지 확인합니다. 그 위치에서 `git check-ignore -- path/to/entry`를 실행해 Git 무시 상태를 확인하세요. 추적되거나 무시되지 않은 경로는 YAML 공유나 include 복사 대상이 아닙니다.
4.  대상이 이미 존재하는지 또는 복사 예산 경고가 있는지 확인합니다. 누락된 공유 디렉터리는 경고 없이 건너뛰며, 건너뛴 field/path마다 눈에 보이는 오류가 표시되는 것은 아닙니다. 경고가 없다고 해서 항목이 허용됐다고 단정할 수 없습니다.

생성 흐름은 [작업 트리](/orca-docs-ko/docs/model/worktrees/#shared-directories--gitignored-files)를, 저장소 기본 설정은 [설정](/orca-docs-ko/docs/settings/#repository)를 참조하세요.
