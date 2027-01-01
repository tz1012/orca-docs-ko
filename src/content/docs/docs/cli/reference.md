---
title: "Orca CLI 참조"
sourceUrl: https://orca.dev/docs/cli/reference
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

선택자, 호스트, 워크트리, 터미널, 에이전트, 브라우저 자동화, Linear, 아티팩트, 자동화를 다루는 전체 Orca CLI 참조입니다.

`orca` CLI는 실행 중인 Orca 런타임과 통신합니다. 셸 스크립트나 에이전트가 작업 트리를 검사하고, 터미널을 실행하고, 파일을 열고, 내장 브라우저를 자동화하거나 진행 상황을 Orca에 다시 보고해야 할 때 이 기능을 사용하세요.

## [런타임 확인](/orca-docs-ko/docs/cli/reference/#verify-the-runtime)`Copy Anchor Link`(앵커 링크 복사)

[`Settings → General → Command line`(설정 → 일반 → 명령줄)](/orca-docs-ko/docs/settings/)에서 CLI를 등록한 다음 Orca에 연결할 수 있는지 확인합니다.

Linux에서는 명령이 orca-ide입니다.

대부분의 GNOME 데스크톱에 포함된 화면 읽기 프로그램인 GNOME Orca이 이미 `/usr/bin/orca`을 사용하므로 Orca의 Linux CLI는 `orca-ide`로 설치됩니다. `command -v orca`로 확인하지 않습니다. GNOME 데스크톱에서는 이 명령이 성공하지만 Orca이 아니라 화면 읽기 프로그램을 가리킵니다. 이 페이지에서는 계속 `orca`로 표기하며 Linux에서는 `orca-ide`로 읽습니다. [`Install → Linux`(설치 → Linux)](/orca-docs-ko/docs/install/#linux)를 참조합니다.

macOS 및 Windows:

`Copy Text`(텍스트 복사)

```
command -v orca
orca status --json
```

Linux:

`Copy Text`(텍스트 복사)

```
command -v orca-ide
orca-ide status --json
```

Orca이 아직 실행 중이 아니라면 다음을 실행합니다.

`Copy Text`(텍스트 복사)

```
orca open --json
orca status --json
```

`orca open`은 현재 사용하는 앱에서 키보드 포커스를 빼앗지 않고 Orca을 시작합니다. Orca 창이 이미 열려 있으면 아무 작업도 하지 않습니다.

다른 도구에서 결과를 파싱할 때는 `--json`을 사용합니다. 사람이 읽기 쉬운 출력은 터미널에서 빠르게 확인할 때 사용합니다.

## [선택자](/orca-docs-ko/docs/cli/reference/#selectors)`Copy Anchor Link`(앵커 링크 복사)

대부분의 명령은 긴 ID를 요구하는 대신 선택기를 허용합니다.

`Copy Text`(텍스트 복사)

```
orca repo show --repo id:<repoId> --json
orca worktree show --worktree active --json
orca worktree show --worktree path:/abs/path/to/worktree --json
orca worktree show --worktree branch:feature-name --json
orca worktree show --worktree issue:123 --json
```

`active` 및 `current`는 셸의 현재 디렉터리나 터미널 컨텍스트를 기준으로 이를 포함하는 Orca 관리 작업 트리로 해석됩니다. 대상 작업 트리 외부에서 실행될 수 있는 스크립트에서는 명시적 선택기를 사용합니다. 원격 런타임에서는 로컬 셸의 현재 디렉터리가 런타임 호스트에 존재하지 않을 수 있으므로 `id:<repoId>::<absolute-worktree-path>` 또는 `path:<absolute-server-path>`와 같은 전체 서버 측 선택기를 사용하는 것이 좋습니다.

## [호스트 선택](/orca-docs-ko/docs/cli/reference/#choose-a-host)`Copy Anchor Link`(앵커 링크 복사)

현재 Orca 호스트가 대상으로 지정할 수 있는 모든 시스템과 각 시스템의 선택자를 나열합니다:

`Copy Text`(텍스트 복사)

```
orca host list --json
```

결과에는 현재 머신, 등록된 [SSH 대상](/orca-docs-ko/docs/ssh/), 페어링된 [Remote Orca Servers](/orca-docs-ko/docs/remote-servers/)가 포함됩니다. 현재 머신에는 `--host local`, SSH 대상에는 `--host ssh:<target-id>`, 페어링된 서버에는 `--environment <server-name>`을 사용합니다. SSH 행은 대상이 연결된 뒤 감지된 원격 플랫폼(`linux`, `darwin`, `win32`)을 포함하며 이전 버전이거나 연결이 끊긴 대상은 `platform unknown`으로 보고됩니다. 또한 `connected`과, 확인된 경우 SSH 수명 주기 `connectionStatus`를 포함합니다. 잘못된 선택자에 머신 이름을 지정하면 Orca은 빈 결과 대신 일치하는 머신과 사용해야 할 플래그를 알려 줍니다.

기본적으로 `orca host list` 명령은 해당 데스크톱에 접속하지 않고 저장된 페어링을 읽습니다. 페어링된 각 서버는 Windows의 `win32`와 같이 마지막으로 보고된 플랫폼을 표시합니다. 플랫폼을 알 수 없으면 `orca host name --environment <server-name>`을 실행해 새로 고칩니다.

`orca host list --include-wsl`을 실행하면 페어링된 Windows 서버의 WSL 호스트가 `wsl` 행으로 표시되며 행 이름은 `<distro> on <server>`입니다. 행에 출력된 선택자인 `--environment relayed-wsl:<server-id>:<host-id>`로 대상을 지정하면 호출이 해당 서버로 전달되고, 서버가 데스크톱 앱에서 여는 것과 같은 방식으로 WSL 호스트에 중계합니다. `orca host list --include-wsl` 명령은 각 서버의 호스트 목록만 읽으므로 중지된 배포판을 시작하지 않습니다. 행의 `state` 값은 `ready`, `idle`, `stopped`, `needs-update` 또는 `unavailable` 중 하나입니다. `idle` 호스트는 유휴 상태여서 중지된 것이며 이름을 지정하는 명령으로 깨울 수 있습니다. `orca status --environment relayed-wsl:…` 명령은 상태만 읽으므로 유휴 호스트를 유휴 또는 중지 상태로 보고하고 깨우지 않습니다. 셸에서 `ORCA_ENVIRONMENT=relayed-wsl:…`을 설정하면 그곳에서 실행하는 모든 `orca` 명령에 해당 호스트가 지정되어 유휴 상태일 때마다 호스트를 깨웁니다. 해당 호스트에 도달해야 하는 명령에만 `--environment` 플래그를 전달하는 편이 좋습니다. WSL 호스트를 실행하는 컴퓨터에서만 호스트를 시작할 수 있으므로 중지된 호스트를 호출하면 시작해야 할 컴퓨터 이름과 함께 실패합니다. `relayedWslUnknown`에는 연결할 수 없어 WSL 호스트를 읽지 못한 서버가 표시됩니다. `orca worktree activate`처럼 데스크톱 창을 여는 명령은 중계된 WSL 호스트를 거부합니다.

`--host` 옵션에는 두 축 모두에서 `name` 열에 표시된 일반 이름도 사용할 수 있습니다. `--host trader-local` 선택자는 `--host ssh:ssh-1783599077486-fyasux`와 같은 머신에 연결됩니다. 이름은 고유할 때만 해석됩니다. 동일한 이름을 가진 SSH 대상 둘, 페어링 서버 둘 또는 각각 하나씩 있으면 요청이 거부되고 오류에서 각 후보의 ID 형식을 반환합니다. SSH 대상의 ID 형식은 `--host ssh:<target-id>`이고 페어링 서버의 ID 형식은 `--host runtime:<environment-id>`입니다. `--environment <server-name>`으로는 같은 이름의 서버 둘을 구분할 수 없으므로 이 ID를 사용합니다.

`orca host list`에서 출력한 ID로 저장된 SSH 대상을 제거합니다.

`Copy Text`(텍스트 복사)

```
orca host rm --host ssh:<target-id> --json
```

이 명령은 `Settings`(설정)에서와 같은 방식으로 대상을 제거하므로 다음 실행 때 수동 `~/.ssh/config` 가져오기가 별칭을 다시 추가하지 않습니다. 데이터를 삭제하므로 일반 이름이 아닌 `ssh:<target-id>` 형식만 허용합니다. `--host local`, 페어링된 서버(`orca environment rm` 사용), 현재 Orca 호스트에 없는 ID는 거부합니다.

## [런타임 명령](/orca-docs-ko/docs/cli/reference/#runtime-commands)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca open --json
orca status --json
orca serve --port 6768 --bind 100.64.1.20 --pairing-address 100.64.1.20 --json
orca serve --supervise --json
orca serve service install --port 6768 --dry-run
orca serve service status --json
orca serve service uninstall --json
orca serve restore resume --json
```

`orca serve`은 데스크톱 창을 열지 않고 포그라운드에서 런타임 서버를 시작합니다. [Remote Orca Servers](/orca-docs-ko/docs/remote-servers/) 또는 헤드리스 환경에서 사용하고 `Ctrl-C`로 중지합니다. localhost, LAN, Tailscale 주소의 클라이언트를 허용하며 공용 인터넷 주소도 허용하려면 `--allow-public`를 추가합니다. 수신 인터페이스는 `--bind <literal-ip>`으로 선택하고 클라이언트에 알리는 주소는 `--pairing-address`로 변경합니다.

`orca serve --supervise`은 서비스 관리자용입니다. 서버가 중지되면 종료하지 않고 점점 길어지는 지연 후 다시 시작하며, 업데이트로 앱이 교체되는 동안 기다리고, 반복해서 실패하면 중단합니다. `orca serve service install`는 이 프로필에서 `orca serve --supervise --no-pairing`을 실행하는 사용자별 LaunchAgent(macOS) 또는 systemd 사용자 유닛(Linux)을 작성합니다. `orca serve service status`는 실행 여부를 보고하고 `orca serve service uninstall`는 중지한 뒤 제거합니다. `orca serve restore resume`은 자동 터미널 복원 일시 중지를 해제하고 이전 클라이언트가 요청한 복원을 나열합니다. 아직 Windows에서는 사용할 수 없으며 서비스 및 supervisor 명령을 사용하려면 머신에 Orca 앱이 설치되어 있어야 합니다. [Remote Orca Servers → `orca serve` 서비스로 실행](/orca-docs-ko/docs/remote-servers/#orca-serve-as-a-service)을 참조합니다.

## [저장소](/orca-docs-ko/docs/cli/reference/#repos)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca repo list --json
orca repo add --path /abs/path/to/repo --json
orca repo add --path /abs/path/to/folder --kind folder --json
orca repo show --repo id:<repoId> --json
orca repo set-base-ref --repo id:<repoId> --ref origin/main --json
orca repo search-refs --repo id:<repoId> --query main --limit 10 --json
orca repo hide --repo id:<repoId> --json
orca repo unhide --repo id:<repoId> --json
```

많은 작업 트리를 생성하기 전에 저장소 기본 참조를 설정하여 기본적으로 새 작업이 올바른 위치에서 분기되도록 합니다.

`repo list --json` 및 `project list --json`는 `repoIcon.src`에서 내장 이미지를 생략하고, `repo show --json`는 내장 이미지를 포함합니다.

`repo hide`은 실행 중인 항목을 중지하지 않고 사이드바, 프로젝트 선택기, 작업 공간 전환기에서 프로젝트를 숨깁니다. 터미널, 에이전트, 자동화는 계속 실행되고 `repo list`에도 `hiddenAt`이 설정된 상태로 표시되며 프로젝트를 지정하는 명령도 계속 작동합니다. 숨김은 한 호스트의 프로젝트 사본에 적용되므로 여러 호스트에 설정된 경우 `--host <host>`를 추가해 사본을 선택합니다. 페어링된 Orca 서버에서는 설정이 서버에 저장되므로 그곳에서 프로젝트를 숨기면 연결된 모든 사용자에게 숨겨집니다. `repo unhide` 또는 사이드바 아래쪽의 `Hidden projects`(숨겨진 프로젝트) 목록에서 다시 표시할 수 있습니다.

`repo add`의 기본값은 `--kind git`입니다. 각각 별도의 Git 저장소가 들어 있는 repo-tool 루트를 포함한 일반 디렉터리를 Git 워크트리나 소스 제어가 없는 폴더 작업 공간으로 열려면 `--kind folder`을 사용합니다. `--environment`와 함께 사용할 때는 해당 Orca 서버의 절대 경로를 지정합니다.

## [세션 검색](/orca-docs-ko/docs/cli/reference/#session-search)`Copy Anchor Link`(앵커 링크 복사)

셸에서 선택한 Orca 호스트의 인덱싱된 에이전트 대화 기록을 검색합니다.

`Copy Text`(텍스트 복사)

```
orca search "rate limit" --scope conversation --limit 20 --json
orca search "migration" --agent codex --since 2026-08-01T00:00:00Z --sort newest --json
orca search --index-status --json
```

여러 단어로 된 쿼리는 따옴표로 묶거나 `--query "<text>"`을 전달합니다. `--scope conversation`와 `--scope all`(기본값)은 사용자 및 어시스턴트 대화 차례를 검색하며 도구 출력은 제외합니다. `--fresh`는 검색 전에 인덱스를 새로 고칩니다. `--limit`, `--cursor`, `--agent`, `--path`, `--since`(오프셋이 포함된 ISO 8601 타임스탬프), `--sort relevance|newest`으로 결과 범위를 좁히거나 페이지를 나눕니다. `--index-status`은 쿼리를 실행하지 않고 인덱싱 상태를 보고합니다. 검색은 기본적으로 현재 머신인 하나의 호스트에서 실행되며 `--environment <selector>`로 페어링된 서버를 지정할 수 있습니다.

## [워크트리](/orca-docs-ko/docs/cli/reference/#worktrees)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca worktree list --repo id:<repoId> --json
orca worktree ps --json
orca worktree current --json
orca worktree show --worktree active --json
orca worktree create --repo id:<repoId> --name fix-login --json
orca worktree create --name child-task --agent codex --prompt "Investigate the flaky login test" --json
orca worktree set --worktree active --comment "reproduced failure; testing token refresh fix" --json
orca worktree set --worktree active --workspace-status in-review --unread --json
orca worktree rm --worktree "id:<worktreeId>" --json
```

`worktree create`을 Orca에서 관리하는 워크트리 안에서 실행하면 Orca은 관계를 추론할 수 있을 때 새 워크트리를 자식으로 기록합니다. 관계를 명시하려면 `--parent-worktree active`, 새 작업이 독립적이면 `--no-parent`를 전달합니다.

설정된 브랜치 접두사를 적용하지 않고 Git 브랜치 이름을 직접 지정하려면 `--branch DAT-111-fix-login`을 전달합니다. `--name`는 계속 작업 공간 이름을 설정하고 `--base-branch`은 시작 ref를 설정합니다. 해당 브랜치가 이미 있어 재사용할 수 없거나 작업 공간 경로가 이미 사용 중이면 새 작업 공간 작성기와 마찬가지로 Orca이 둘 다에 숫자 접미사를 붙입니다. 따라서 `exact`이 비어 있어도 `--name task --branch exact`가 브랜치 `exact-2`을 만들 수 있습니다.

`worktree set --unread`은 에이전트가 완료될 때 Orca가 표시하는 것과 같은 읽지 않음 점을 사이드바의 작업 공간에 표시하며 `--read`은 이를 지웁니다.

Git에서 해당 경로에 체크아웃이 있다고 보고하거나 확인할 수 없어 Orca이 작업 공간을 유지하면 `worktree rm`은 종료 코드 1을 반환합니다. `--json`에는 계속 `replacementCheckoutAtPath: true`와 함께 `removed: false`가 보고됩니다.

Git 작업 트리에서는 아카이브 훅과 Git 검사를 통과하면 `worktree rm`이 `--force` 없이도 터미널과 에이전트 세션을 중지한 뒤 종료 여부를 확인합니다. `--force`이 없으면 Orca가 종료를 증명하지 못할 때 거부하며, 그 전에 일부 세션이 이미 중지되었을 수 있습니다. 종료 증명 없이 계속하려면 `--force`를 전달합니다. 폴더 작업공간의 세션은 최선 노력 방식으로 중지하며 종료 여부는 확인하지 않습니다.

`worktree rm`은 제거할 작업공간 내부의 터미널이나 에이전트 세션에서도 실행할 수 있습니다. Orca는 먼저 아카이브 훅과 커밋되지 않은 변경 검사를 실행하고 `removing: true` 및 `stopsCaller: true`으로 응답한 뒤에만 호출자를 포함한 해당 작업공간의 터미널과 에이전트 세션을 중지하고 작업공간을 제거합니다. 검사에서 거부되면 호출자도 응답을 받으며 아무것도 중지되지 않습니다. 응답 이후에 발생하는 실패, 예를 들어 `--force` 없이는 중지되지 않는 터미널, Git의 삭제 거부 또는 컴패니언 정리 오류는 Orca 로그에만 기록되며 작업공간이 그대로 남거나 일부만 제거될 수 있습니다. 먼저 응답하기에 너무 오래된 Orca는 대신 요청을 거부하고 아무것도 제거하지 않습니다.

에이전트 시작 플래그:

`Copy Text`(텍스트 복사)

```
orca worktree create --name review-api --agent claude --setup run --json
orca worktree create --name quick-check --agent codex --prompt "Summarize the diff" --setup skip --json
orca worktree create --name hidden-setup --setup inherit --json
```

`--agent`은 첫 번째 터미널에서 선택한 에이전트를 시작합니다. `--prompt`는 해당 에이전트에 초기 작업을 보냅니다. `--setup run|skip|inherit`은 저장소 설정 훅을 제어하며 `inherit`은 저장소 정책을 따릅니다.

기존 작업공간 메타데이터를 사용해 이슈와 검토를 연결합니다:

`Copy Text`(텍스트 복사)

```
orca worktree create --repo id:<repoId> --name review-task --pr 123 --json
orca worktree create --repo id:<repoId> --name gitlab-task --gitlab-issue 42 --gitlab-mr 77 --json
orca worktree set --worktree active --gitlab-issue '#42' --gitlab-mr '!77' --json
orca worktree set --worktree active --gitlab-issue https://gitlab.example.com/group/project/-/work_items/42 --json
orca worktree set --worktree active --pr null --gitlab-mr null --json
```

`--pr`은 GitHub 풀 리퀘스트 번호입니다. `--gitlab-issue`은 이슈 번호 또는 `#42`을 받고, `--gitlab-mr`는 병합 요청 번호 또는 `!77`을 받습니다. 번호는 양의 안전 정수여야 합니다. GitLab 플래그는 자체 호스팅 인스턴스와 중첩 그룹을 포함한 HTTP(S) 이슈 또는 병합 요청 URL도 받습니다. URL의 호스트와 프로젝트는 작업공간에 저장된 GitLab 원본 컨텍스트 또는 저장소에 저장된 원격과 일치해야 합니다. 해당 신원이 없거나 다르면 메타데이터를 갱신하기 전에 명령이 실패합니다. URL로 다른 프로젝트를 선택하거나 체크아웃을 바꾸거나 검토 브랜치를 가져올 수 없습니다.

플래그를 생략하면 해당 링크는 바뀌지 않습니다. `set`에서 리터럴 `null`은 지정된 링크만 지우며 `create`은 `null`을 거부합니다. 공급자마다 필드가 따로 있으므로 GitLab 이슈나 병합 요청을 설정해도 GitHub 및 Linear 링크는 유지됩니다.

폴더 기반 저장소도 이 명령으로 숫자 링크를 저장할 수 있지만 번호만으로는 공급자 호스트나 프로젝트가 정해지지 않습니다. 기존 원본 컨텍스트나 저장된 원격이 없으면 붙여 넣은 GitLab URL을 거부하며 공급자 세부 정보나 클릭 가능한 링크를 사용하지 못할 수 있습니다. 이 플래그는 런타임이 이미 지원하는 필드를 사용합니다. 해당 필드보다 오래된 런타임은 이를 무시할 수 있으므로 오래된 호스트에 기록한 뒤에는 `worktree show --json`을 확인합니다.

### [작업 공간 정리](/orca-docs-ko/docs/cli/reference/#workspace-cleanup)`Copy Anchor Link`(앵커 링크 복사)

아무 항목도 삭제하지 않고 정리 대상을 확인합니다. 페어링된 서버를 대상으로 하려면 `--environment <selector>`을 추가합니다.

`Copy Text`(텍스트 복사)

```
orca workspace cleanup rules --json
orca workspace cleanup preview --json
orca workspace cleanup report --json
```

`rules`은 호스트 전역 규칙을 표시합니다. 프로젝트별 재정의는 계속 적용됩니다. `preview`는 규칙이 제거하거나 유지할 항목과 그 이유를 표시합니다. `report`은 최근 실행과 다음 실행 예정 시각을 나열합니다.

텍스트 미리 보기에 작업공간이 없으면 `orca workspace cleanup preview --json`을 사용하여 호스트가 반환한 모든 행을 확인합니다. 텍스트 보기에는 기본 작업공간과 정리 기능을 꺼 둔 프로젝트 등 규칙의 감시 대상이 아닌 작업공간이 표시되지 않습니다.

**정리를 실행하면 작업공간과 채팅 기록이 삭제될 수 있습니다.** `orca workspace cleanup run`은 활성화된 규칙을 즉시 적용합니다. `--json`를 추가하면 출력만 변경됩니다. Orca는 제거 전에 각 작업공간을 다시 검사하며 강제로 제거하지 않습니다. 모든 작업공간 규칙이 꺼져 있어도 정리 과정에서 이전에 삭제된 작업공간의 채팅이 영구 삭제될 수 있습니다. [채팅 기록 설정](/orca-docs-ko/docs/model/worktrees/#automatic-workspace-cleanup)을 확인합니다.

## [포트](/orca-docs-ko/docs/cli/reference/#ports)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca ports --json
orca ports --worktree branch:feature/login --json
orca ports --all
```

`ports`은 작업 공간이 실행되는 호스트에서 Orca이 작업 공간에 연결한 수신 포트를 나열합니다. 기본값은 현재 디렉터리가 속한 작업 공간입니다. 각 행에는 `port`, `pid`, `processName`, `connectHost`, `protocol`, Orca이 일치한 방식(`owner.confidence`: `cwd` 또는 `command`), 개발 서버가 Orca 터미널에서 출력한 경우 `advertisedUrl`가 포함됩니다. `--all`은 해당 호스트의 모든 리스너를 나열합니다. 네이티브 폴더 작업 공간은 Orca이 포트를 연결하지 않으므로 `--all`가 필요합니다. `unavailableReason`이 설정되어 있으면 해당 호스트에서 스캔을 실행할 수 없었다는 뜻입니다. 현재 데스크톱에서 직접 연 SSH 작업 공간은 이 상태로 보고되지만 관리형 Orca 서버의 작업 공간은 해당 서버에서 스캔됩니다.

## [참조](/orca-docs-ko/docs/cli/reference/#references)`Copy Anchor Link`(앵커 링크 복사)

작업 공간은 저장소 밖의 소스를 포함하여 여러 검토와 이슈를 연결할 수 있습니다.

`Copy Text`(텍스트 복사)

```
orca reference list --worktree name:api --json
orca reference add https://github.com/acme/api/pull/5123 https://linear.app/acme/issue/STA-1234 --worktree name:api --json
orca reference remove https://github.com/acme/api/pull/5123 --worktree name:api --json
orca reference remove --key '<key-from-list>' --worktree name:api --json
orca worktree create --name fix --reference https://github.com/acme/api/pull/5123 --reference https://linear.app/acme/issue/STA-1234 --json
orca reference find STA-1234 --json
```

-   **쓰기:** 전체 URL만 허용하며 사용자 지정 축약형은 허용하지 않습니다. `remove --key`은 URL이 없는 이전 항목을 지원합니다. 소스를 알 수 없는 기존 링크는 정확한 URL과 일치시킬 수 없지만 저장된 네이티브 이슈 키는 계속 검색할 수 있습니다. 중복 추가와 존재하지 않는 항목 제거는 아무 작업도 하지 않습니다. 관련 없는 링크와 현재 선택은 유지됩니다. 안전한 델타 병합을 지원하지 않는 이전 호스트는 쓰기를 거부합니다.
-   **만들기:** `--reference`를 반복해서 사용합니다. `--pr`, `--issue`, `--linear-issue`, `--gitlab-issue`, `--gitlab-mr`과 함께 사용할 수 없습니다. 참조는 설정 또는 에이전트 시작 전에 저장됩니다.
-   **찾기:** 전체 URL 또는 네이티브 이슈 키를 사용하며 숫자만 지정할 수 없습니다. 키는 일치하는 모든 소스를 검색합니다. 제공자 요청이나 대화 검색 없이 저장된 메타데이터를 읽습니다. 대화 텍스트에는 `orca search`을 사용합니다.
-   **범위:** `--worktree`은 워크트리 또는 폴더 작업 공간을 선택합니다. 찾기에서는 대신 `--repo`과 `--include-archived`, `--limit`(기본값 50개 작업 공간)도 허용합니다. `truncated: true`은 더 많은 항목이 일치했다는 뜻입니다. 원격 선택자는 실행 호스트를 가리키며 `current`은 로컬 전용입니다.
-   **출력:** 목록은 불투명한 `key` 및 `selected`이 있는 `references`를 반환하고 쓰기는 `changes`도 반환합니다. 워크트리 show/list/ps는 `linkedItems`을 유지합니다. 찾기는 작업 공간 일치 항목과 `linked`, `liveness`, 사용 가능한 `terminal`/`mailbox` 주소가 있는 에이전트를 반환합니다. `linked: false`는 소유권을 알 수 없다는 뜻이며 작업 공간 공유만으로는 충분한 근거가 되지 않습니다.

`find`에서 에이전트를 선택한 다음 정확한 주소를 사용합니다.

`Copy Text`(텍스트 복사)

```
orca orchestration send --to '<terminal-from-find>' --subject 'Status' --body 'Status?' --type question
orca orchestration send --to '<mailbox-from-find>' --subject 'Status' --body 'Status?' --type question
```

메일함은 `dispatch:<id>` 또는 `orca_session_id:<id>`이며 `run:<id>`은 코디네이터를 가리킵니다. 찾기는 메시지를 보내거나 소유권을 할당하지 않습니다. 셸에서 참조를 추가해도 셸이 에이전트와 연결되지 않습니다.

## [터미널](/orca-docs-ko/docs/cli/reference/#terminals)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca terminal list --worktree active --json
orca terminal show --terminal <handle> --json
orca terminal read --terminal <handle> --json
orca terminal read --terminal <handle> --screen --json
orca terminal read --terminal <handle> --cursor <cursor> --limit 1000 --json
orca terminal send --terminal <handle> --text "npm test" --enter --json
orca terminal wait --terminal <handle> --for tui-idle --timeout-ms 300000 --json
orca terminal create --worktree active --title "tests" --command "npm test" --json
orca terminal split --terminal <handle> --direction horizontal --command "npm run dev" --json
orca terminal rename --terminal <handle> --title "runner" --json
orca terminal set-pane-title --terminal <handle> --title "reviewer" --json
orca terminal switch --terminal <handle> --json
orca terminal close --terminal <handle> --json
orca terminal close --worktree active --all --json
```

현재 작업 트리의 활성 터미널을 대상으로 하려면 `--terminal`을 생략하세요. 단말기가 무엇을 기다리고 있는지 확실하지 않은 경우 보내기 전에 읽어보십시오.

닫기는 터미널 제거 과정에서 프로세스를 중지합니다. 터미널 하나에는 `--terminal <handle>`, 정확히 해당 작업 공간의 모든 터미널에는 `--worktree <selector> --all`를 사용합니다. 후자는 저장된 레이아웃과 에이전트 재개 레코드까지 영구적으로 닫습니다. 나중에 터미널을 재개하려면 작업 공간의 `Sleep`(절전)을 사용합니다. 실행 호스트에서 모든 PTY가 중지되었는지 확인할 수 없으면 일괄 닫기는 프로세스가 종료되었다고 표시하지 않고 실패한 `unverifiable` 결과를 반환합니다. `terminal stop`는 이전 도구와의 호환성을 위해서만 유지됩니다.

터미널 핸들

`orca terminal create --json`은 `result.terminal.handle`에 핸들을 반환합니다. 같은 호스트의 `--terminal`에 이 값을 전달합니다. 핸들은 해당 Orca 런타임에 속합니다. Orca가 다시 시작되거나 오래된 핸들을 보고하면 해당 호스트에서 `orca terminal list --json`을 실행합니다. 현재 핸들을 사용하기 전에 터미널이 여전히 존재하는지 확인합니다.

`terminal list`은 Orca이 확인할 수 있을 때 각 터미널의 `executionHostId`를 보고하고, 결과 수준의 `hostScope`에는 포함된 호스트 ID와 제외된 호스트 ID를 표시합니다. 호스트 ID나 범위가 없으면 로컬로 간주하지 말고 **확인할 수 없음**으로 처리합니다. 존재하지 않는 터미널이 종료되었다는 근거가 되려면 실행 호스트가 `hostScope.hostIds`에 포함되어 있어야 합니다.

기본적으로 `terminal read`은 누적 출력 스트림에서 터미널 이스케이프를 제거하여 반환합니다. 줄을 다시 그리는 프로그램은 여러 조각이 쌓인 것처럼 보일 수 있습니다. 현재 렌더링된 프레임이 필요하면 `--screen`를 사용합니다. 응답의 `source`은 `stream`, `screen`, `screen-unavailable` 중 하나를 나타냅니다. 화면 읽기에는 페이지를 나눌 기록이 없으므로 `--screen`과 `--cursor`은 함께 사용할 수 없습니다.

출력이 길면 커서 읽기를 사용합니다. 한 스트림 읽기에서 `nextCursor`을 저장한 다음 `--cursor`와 함께 다시 전달하여 새 출력만 가져옵니다.

## [설치된 에이전트](/orca-docs-ko/docs/cli/reference/#installed-agents)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca agent installed --json
orca agent installed --worktree active
```

호스트에서 시작할 수 있도록 Orca이 감지한 에이전트 CLI를 나열합니다. `Settings → Agents`(설정 → 에이전트)에서 끈 에이전트는 제외되고 사용자 지정 명령으로 설정한 에이전트는 포함됩니다. 각 `id`는 `--agent`이 `orca agent launch` 및 `orca worktree create`에서 받는 값이며 `default`은 기본 에이전트를 표시합니다. 실행 중인 에이전트에는 `agent list`을 사용합니다. `--worktree`은 해당 작업 공간이 에이전트를 실행하는 위치(예: SSH 호스트 또는 WSL 배포판)를 확인합니다. 중지된 WSL 배포판은 확인을 위해 시작하지 않습니다.

## [기존 작업 공간에서 에이전트 시작](/orca-docs-ko/docs/cli/reference/#launch-an-agent-in-an-existing-workspace)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca agent launch --agent codex --json
orca agent launch --agent codex --model <model-id> --effort high --prompt "Write the design doc" --json
orca agent launch --agent claude --worktree path:/projects/myapp --focus --json
```

`agent launch`은 새 에이전트 탭과 같은 방식으로 에이전트를 시작합니다. [`Chat UI`(채팅 UI)](/orca-docs-ko/docs/agents/native-chat/) 설정이 켜져 있고 에이전트와 호스트가 지원하면 구조화된 채팅으로, 그렇지 않으면 터미널로 시작합니다. 결과에는 열린 인터페이스(`outcome.kind`)와 그 이유가 표시됩니다. `--worktree`의 기본값은 현재 디렉터리를 포함하는 워크트리 또는 폴더 작업 공간입니다. 새 체크아웃에는 `orca worktree create --agent`를 사용합니다. `--model`과 `--model`이 필요한 `--effort`은 두 인터페이스에 모두 적용됩니다. `--focus`를 전달하지 않으면 탭이 포커스를 빼앗지 않고 열립니다. 시작 응답을 잃었다면 두 번째 에이전트를 시작하지 말고 같은 호스트의 같은 디렉터리에서 `--retry-launch <operationId>`과 함께 같은 명령을 다시 실행합니다.

## [ID로 에이전트 지정](/orca-docs-ko/docs/cli/reference/#agents-by-id)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca agent list --json
orca agent show orca_session_id:3540ecf3-47c3-4876-b825-81bf5d6b3595 --json
orca agent read orca_session_id:3540ecf3-47c3-4876-b825-81bf5d6b3595 --limit 10
orca agent read orca_session_id:3540ecf3-47c3-4876-b825-81bf5d6b3595 --json
orca agent send orca_session_id:3540ecf3-47c3-4876-b825-81bf5d6b3595 "Run the tests again" --json
orca agent wait 0d6f3f0e-6b0d-4b8e-9d4c-3f2a1b0c9d8e --timeout 300 --json
```

모든 에이전트, 채팅, 터미널에는 Orca 세션 ID(`orca_session_id:<id>`)가 있으며 `Copy Orca Session ID`(세션 ID 복사)에서 이 값을 복사합니다. `agent list`는 현재 호스트 작업 공간의 에이전트와 ID를 나열합니다. 터미널 에이전트는 Orca에 처음 보고하기 전까지 ID가 표시되지 않습니다. 채팅은 `/clear` 후에도 ID를 유지하지만 터미널 에이전트는 새 ID를 받습니다. ID는 에이전트를 실행하는 호스트에 속합니다. 다른 호스트의 에이전트는 나열되지 않으며 출력에는 해당 호스트를 나열하는 `--environment`과 함께 호스트 이름이 표시됩니다. 완료된 터미널 에이전트는 Orca을 재시작한 뒤에도 절전 상태에서는 `done`로 계속 표시됩니다. 단, 다시 열었다가 새 작업 없이 다시 절전한 경우는 제외됩니다. 대화 차례 도중 절전한 에이전트는 표시되지 않습니다. 다시 연 터미널 에이전트는 Orca에 보고한 뒤에만 다시 나타납니다. Codex은 다음 대화 차례에 보고합니다. `agent read`는 이러한 경우에도 계속 읽을 수 있습니다. `agent show`은 목록에 있는 절전 에이전트의 마지막 상태와 작업 공간을 다시 열 때 깨어날 위치를 표시합니다.

`agent list --json`과 `agent show --json`에서 `state`은 전체 세션의 상태를 나타냅니다. 예를 들어 `state: "working"`, `workingMode: "monitoring"`, `mainAgentState: "done"`을 통해 백그라운드 작업이 남은 채 종료된 주 턴과 아직 실행 중인 주 턴을 구분합니다. 호스트는 알 수 없는 세부 정보를 생략하므로 필드가 없다고 해서 주 턴이 완료된 것은 아닙니다.

`agent read`은 채팅 기록 또는 터미널 에이전트 자체의 대화 기록을 읽습니다. 에이전트가 실행 중일 필요가 없으며 읽기로 에이전트가 시작되지도 않습니다. 화면에는 접근하지 않습니다. Orca가 대화 기록 위치를 알고 있으면 터미널 에이전트의 기록을 읽을 수 있습니다. 즉, 열려 있거나 작업공간에서 절전 중인 경우이며 Windows의 절전 WSL 에이전트는 탭을 다시 연 뒤에만 가능합니다. 읽기 결과의 첫 부분에 자체 기록에 저장된 최신 턴의 상태(`state`, `--json`에서 표시)가 포함될 수 있습니다. `working`는 기록상 턴이 끝나지 않아 응답이 아직 없을 수 있다는 뜻이며 `done`은 턴이 응답과 함께 완료되었음을 뜻합니다. 턴 도중 종료된 터미널 에이전트는 계속 `working`으로 표시될 수 있으므로 `orca agent show`을 확인합니다. 상태가 없으면 알 수 없다는 뜻이며 완료를 나타내지 않습니다. `agent list`와 `agent show`은 Orca에 알려진 마지막 상태를 보고하며 실제와 다를 수 있습니다. 에이전트에 Orca 메일을 보내려면 `orca orchestration send`에 터미널 핸들(터미널 에이전트) 또는 `orca_session_id:<id>`(채팅)를 지정합니다. 이 용도로 `orca terminal send`를 사용하지 않습니다. 절전 중인 터미널 에이전트에는 메시지를 보낼 수 없으므로 먼저 작업공간을 다시 엽니다.

`agent send`은 채팅 에이전트가 실행되는 호스트에서 메시지를 보냅니다(페어링된 호스트에는 `--environment <host>`을 추가). 사용 중인 채팅은 메시지를 대기열에 추가합니다. 턴이 실패하면 메시지는 보류된 메시지 뒤에 대기합니다. 이전 버전의 페어링된 호스트는 대기열보다 먼저 메시지를 보낼 수 있습니다. 순서를 유지하려면 호스트의 Orca를 업데이트합니다. 사용할 수 있는 경우 Orca에서 `Resume`(재개)을 선택하여 순서대로 계속합니다. 별도 복구 메시지를 보내거나 진행 중인 턴에 개입하려면 `--now`을 사용합니다. 메시지가 승인되었다고 보고되면 채팅이 메시지를 수락했다는 뜻이며 에이전트가 읽거나 답변했다는 뜻은 아닙니다. 요청 ID도 출력합니다. 터미널 에이전트는 거부됩니다. 응답이 유실되면 `--retry-request <request-id>`으로 동일한 명령을 다시 실행합니다. 해당 전송을 재현하며 중복 전송하지 않습니다. 호스트가 확인서를 더 이상 보관하지 않으면 거부됩니다(일반적으로 동일 호스트 및 호출자에서 약 30일 동안 유지).

`agent wait <request-id>`은 전송한 호스트에서 메시지를 수락한 턴을 최대 `--timeout`초(기본 60초, 최대 600초) 동안 기다립니다. `done`은 턴이 결과와 함께 종료되었음을 나타냅니다. `success`만 답변이 있었음을 나타내며 `shared`은 다른 메시지가 시작한 턴에 메시지가 합류했음을 의미합니다. `timed_out`은 아직 대기 중이거나 실행 중임을 나타내고, `unproven`은 Orca가 어느 턴에서 처리했는지 확인할 수 없음을 나타냅니다. `fenced`은 채팅의 대화가 대체되었음을, `refused`은 에이전트가 턴 시작 전에 거부했음을 나타냅니다. 대기만으로는 일시 중지된 대기열이 재시작되지 않습니다. Orca에서 채팅을 열고 사용할 수 있는 경우 `Resume`(재개)을 선택한 뒤 같은 요청 ID로 다시 기다립니다. `done`일 때만 0, `timed_out`일 때는 2, 그 외에는 1로 종료됩니다.

## [Bots](/orca-docs-ko/docs/cli/reference/#bots)`Copy Anchor Link`(앵커 링크 복사)

봇 명령은 현재 런타임에서 선택한 호스트를 대상으로 실행됩니다. 앱 흐름은 [Bots 빠른 시작](/orca-docs-ko/docs/bots/)을 참조합니다.

`Copy Text`(텍스트 복사)

```
orca bot list --json
orca bot set --bot <name> --model <provider/model-id> --effort high --json
orca bot chats --bot <name> --json
orca bot chats close <chat-id>... --bot <name> --json # history stays
orca bot chats open <chat-id> --bot <name> --json     # opens a closed chat again
```

특정 봇의 채팅 목록에서 호출한 채팅을 찾으려면 봇의 호스트에서 다음 읽기 전용 명령을 실행합니다.

`Copy Text`(텍스트 복사)

```
orca bot chats --bot "Review" --json
```

`result.bot`에서 선택한 봇의 이름을 확인합니다. `result.chats`에서 `self: true`인 행 하나를 찾습니다. CLI는 환경에서 세션 ID를 전달하며, 호스트는 이를 채팅의 루트와 대조하므로 `/clear`이 발생해도 채팅을 식별할 수 있습니다.

-   `home: true`과 `homeOf: "owner"`는 소유자의 홈 채팅을 식별합니다. 팀 구성원의 홈 채팅에는 `homeOf`에 계정 객체가 포함됩니다.
-   봇이 시작한 워커는 봇의 홈 채팅이 되지 않습니다. 최신 버전은 Orca 워커를 이 목록에서 제외하므로 일반적으로 워커에는 `self: true`인 행이 없습니다. 이전 호스트에서는 홈 채팅이 아닌 행으로 나열될 수 있으므로 해당 행만으로 호출자가 워커인지 별도 채팅인지 알 수 없습니다.
-   일치하는 행이 없다고 호출자가 워커인 것은 아닙니다. 세션 컨텍스트가 없는 별도의 셸에도 일치하는 행이 없습니다.

이 정보는 라우팅에만 사용합니다. 자식 프로세스도 같은 세션 컨텍스트를 상속할 수 있습니다. 선택한 봇이나 일치하는 행만으로는 누가 CLI를 호출했는지 검증할 수 없습니다. 조회에 실패했거나 일치 항목이 없거나 모호한 경우 또는 이전 호스트에서 `homeOf`을 생략하는 경우 호출자의 역할을 알 수 없는 것으로 처리합니다. 소유자만 실행할 수 있는 작업은 별도의 승인을 요구하거나 거부합니다.

`orca bot set`은 기존 봇의 모델, 추론 강도 또는 둘 다를 변경합니다. 플래그를 생략하면 현재 값이 유지되며 `--model`, `--effort` 또는 둘 다를 전달할 수 있습니다. 봇 설정을 열린 채팅에 동기화하는 호스트에서는 봇 기본값을 사용하는 채팅이 다음 대화 차례에 변경 사항을 반영합니다.

## [채팅](/orca-docs-ko/docs/cli/reference/#chats)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca chat rename --session <sessionId> --name "Release notes" --json
orca chat rename --name "Migrate auth"
```

채팅 탭의 이름을 수동으로 바꾸는 것과 같이 변경합니다. `--session`은 `orca agent launch`에서 출력한 `sessionId`을 받습니다. 채팅 안에서 실행하면 해당 채팅이 기본값이고 `--environment`를 사용하면 반드시 지정해야 합니다.

## [파일](/orca-docs-ko/docs/cli/reference/#files)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca file open src/App.tsx --worktree active --json
orca file open src/App.tsx --line 42 --column 7 --worktree active --focus --json
orca file diff src/App.tsx --staged --worktree active --json
orca file open-changed --mode both --worktree active --json
```

경로는 선택한 워크트리를 기준으로 하며 앞에 `./`을 붙이면 로컬의 현재 디렉터리에서 해석합니다. `--line`와 `--column`은 1부터 시작하며 열 번호를 사용하려면 줄 번호가 필요합니다. 파일을 선택할 때 위치를 적용하며 `--focus`를 사용하면 즉시 적용합니다. 위치를 지정하면 Markdown은 소스 보기로 전환됩니다. 이전 호스트는 위치를 지정하지 않고 파일만 엽니다. `open-changed`는 git 상태를 읽고 변경된 파일을 편집, diff 또는 두 모드 모두로 엽니다. 탭은 현재 보기를 바꾸지 않고 열리며 탭으로 이동하려면 `--focus`을 전달합니다.

`orca file open`은 심볼릭 링크와 Windows 접합점이 가리키는 위치를 확인합니다. 링크가 작업 트리 안에 있더라도 대상이 허용된 디렉터리 밖에 있으면 호스트가 거부합니다. 해당 파일을 신뢰한다면 그 호스트의 데스크톱 앱에서 직접 선택합니다.

## [내장 브라우저](/orca-docs-ko/docs/cli/reference/#built-in-browser)`Copy Anchor Link`(앵커 링크 복사)

브라우저 명령은 선택한 작업 트리에서 Orca의 내장 브라우저 탭을 제어합니다. Chrome, Safari 또는 Orca 데스크톱 UI를 제어하지는 않습니다. 채팅 에이전트에서 대상을 지정하지 않은 명령은 에이전트가 해당 폴더 밖에서 실행되더라도 Orca가 채팅 작업공간을 확인할 수 있으면 그 작업공간을 사용합니다. 작업공간을 확인할 수 없으면 `--worktree`를 전달하거나 원하는 작업공간 폴더에서 실행합니다. 기존 페이지에 대한 명령에는 대신 `--page`를 `orca browser tab list --json`에서 얻은 ID와 함께 사용할 수 있습니다.

설치된 Orca 버전에서 `orca browser goto`를 알 수 없는 명령으로 보고하면 Orca를 업데이트하거나 `browser`를 생략합니다.

스냅샷 -> 작업 -> 스냅샷 루프를 사용하세요.

`Copy Text`(텍스트 복사)

```
orca browser goto --url http://localhost:3000 --worktree active --json
orca browser snapshot --worktree active --json
orca browser click --element @e3 --worktree active --json
orca browser fill --element @e1 --value "[email protected]" --worktree active --json
orca browser wait --text "Welcome" --worktree active --json
orca browser screenshot --worktree active --json
```

`@e3` 같은 ref는 `snapshot`에서 가져옵니다. 탐색, 탭 전환, 페이지를 변경하는 클릭, 오래된 ref 오류 후에는 다시 스냅샷을 만듭니다. 지원되는 페이지 작업에 `--expect-url <absolute-url>`을 추가하면 페이지가 다른 URL로 이동했을 때 작업을 거부합니다. 비교에는 경로, 쿼리, 프래그먼트, 후행 슬래시가 포함됩니다. 이는 URL 사전 조건일 뿐 잠금이나 페이지 ID 증명이 아니며 iframe 콘텐츠는 확인하지 않습니다. 적용할 수 없는 이전 호스트는 이 플래그를 거부합니다.

`snapshot --interactive`은 컨트롤과 링크만 나열하고 `--delta`는 마지막 `--delta` 스냅샷 이후 변경된 내용만 반환하며 `--selector <css>` 또는 `--depth <n>`는 트리 범위를 좁힙니다. `screenshot`, `full-screenshot`, `pdf`은 CLI가 실행되는 위치에 파일을 저장하고 경로를 출력합니다. `screenshot`은 Orca의 데스크톱 브라우저에서 CSS 픽셀 단위입니다.

탭 및 캡처 명령:

`Copy Text`(텍스트 복사)

```
orca browser tab list --worktree active --json
orca browser tab create --url http://localhost:3000 --worktree active --json
orca browser tab switch --index 1 --worktree active --json
orca browser capture start --worktree active --json
orca browser console --limit 50 --worktree active --json
orca browser network --limit 50 --worktree active --json
orca browser full-screenshot --worktree active --json
orca browser pdf --worktree active --json
```

`orca browser exec --command "<agent-browser command>" --json`은 아직 타입이 지정된 Orca 명령이 없는 브라우저 작업에만 사용합니다. 큰따옴표 안에서 `\"`은 문자 그대로의 따옴표를 뜻합니다. 따라서 백슬래시로 끝나는 값은 작은따옴표로 감싸거나(예: `'C:\my files\'`), 데스크톱에서 닫는 큰따옴표 앞의 마지막 백슬래시를 두 번 쓰거나(`\\"`), `orca browser fill`과 같이 타입이 지정된 명령을 사용합니다.

브라우저 기기 에뮬레이션:

`Copy Text`(텍스트 복사)

```
orca browser set device --name "iPhone 12" --worktree active --json
orca browser screenshot --worktree active --json
```

## [데스크톱 컴퓨터 사용](/orca-docs-ko/docs/cli/reference/#desktop-computer-use)`Copy Anchor Link`(앵커 링크 복사)

내장 브라우저 외부의 기본 데스크톱 앱에는 `orca computer`을 사용하세요.

`Copy Text`(텍스트 복사)

```
orca computer permissions --json
orca computer list-apps --json
orca computer launch-app Safari --json
orca computer get-app-state --app com.apple.Safari --json
orca computer click --app com.apple.Safari --element-index 12 --json
orca computer paste-text --app com.apple.Safari --text "hello" --json
```

전체 워크플로와 권한 설정은 [컴퓨터 사용](/orca-docs-ko/docs/cli/computer-use/)을 참조합니다.

## [모바일 에뮬레이터](/orca-docs-ko/docs/cli/reference/#mobile-emulator)`Copy Anchor Link`(앵커 링크 복사)

모바일 에뮬레이터 명령은 Orca의 작업 트리 범위 브리지를 통해 iOS 시뮬레이터 장치를 제어합니다. 에이전트가 Orca 내부에서 작동 중일 때 원시 `serve-sim` 또는 `simctl` 대신 이를 사용하면 수명 주기 및 활성 장치 상태가 현재 작업 트리에 계속 연결됩니다.

`Copy Text`(텍스트 복사)

```
orca emulator list --worktree active --json
orca emulator attach "<device-name-or-udid>" --worktree active --json
orca emulator tap 0.5 0.7 --worktree active --json
orca emulator tap --label "Log in" --worktree active --json
orca emulator wait --label "Welcome" --worktree active --json
orca emulator type "hello" --worktree active --json
pass show test-app/login | orca emulator type --text-stdin --device <udid-or-serial> --json
orca emulator key Backspace --worktree active --json
orca emulator gesture '[{"type":"begin","x":0.5,"y":0.8},{"type":"move","x":0.5,"y":0.4},{"type":"end","x":0.5,"y":0.2}]' --worktree active --json
orca emulator button home --worktree active --json
orca emulator rotate landscape_left --worktree active --json
orca emulator exec --command "tap 0.5 0.7" --worktree active --json
orca emulator kill --worktree active --json
orca emulator shutdown --worktree active --json
orca emulator tabs --worktree all --json
orca emulator close-tab --worktree active --json
```

`attach --split`은 터미널 옆에 에뮬레이터 탭을 엽니다. `kill`와 `shutdown`은 `--close-tab`을 지정해 탭까지 닫을 수 있습니다. 고정된 탭은 닫히지 않으며 명령은 어떤 동작도 중지하기 전에 거부됩니다.

좌표는 `0`에서 `1` 범위로 정규화됩니다. 단일 탭 동작에는 `tap`을, 드래그 또는 여러 단계의 터치 입력에는 `gesture`를 사용합니다. 스크립트가 워크트리의 활성 에뮬레이터 이외의 특정 시뮬레이터를 대상으로 해야 하는 경우 `--device <udid-or-name>` 또는 `--emulator <id>`을 전달합니다.

## [Linear](/orca-docs-ko/docs/cli/reference/#linear)`Copy Anchor Link`(앵커 링크 복사)

`orca linear` 인터페이스는 에이전트가 `orca-linear` 스킬을 통해 사용합니다(이전 설치 이름 `linear-tickets`도 계속 작동함). `--json`를 우선 사용합니다. 연결된 작업 트리는 `--current`로 확인합니다.

### [연결](/orca-docs-ko/docs/cli/reference/#connect)`Copy Anchor Link`(앵커 링크 복사)

각 Orca 호스트는 자체 Linear 연결을 유지합니다. 페어링된 서버에서는 `Host`(호스트) 메뉴에서 해당 서버를 선택한 상태로 Orca의 `Settings > Integrations > Linear`(설정 > 통합)에서 추가합니다. 또는 API 키를 stdin으로 전달하여 페어링된 서버, 헤드리스 서버 또는 레시피 VM의 자체 셸에서 연결합니다.

`Copy Text`(텍스트 복사)

```
printf %s "$LINEAR_API_KEY" | orca linear connect
printf %s "$LINEAR_API_KEY" | orca linear connect --json
# PowerShell
$env:LINEAR_API_KEY | orca linear connect
```

### [읽기](/orca-docs-ko/docs/cli/reference/#read)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca linear issue --current --full --json
orca linear issue ENG-123 --comments --children --relations --activity --json
orca linear search "auth bug" --workspace all --json
orca linear list --filter assigned --limit 10 --json
orca linear list-issues --team ENG --state started --assignee me --json
orca linear list-issues --query auth --updated-at -P7D --cursor <cursor> --workspace <id> --json
orca linear team list --json
orca linear team states --team ENG --json
orca linear team labels --team ENG --json
orca linear project list --query launch --json
orca linear view list --model issue --json
orca linear view show https://linear.app/acme/view/release-blockers-b2d9e46c90d1 --json
orca linear view issues <view-id|url> --limit 50 --json
orca linear view projects <view-id|url> --json
```

`--full`은 댓글, 하위 항목, 첨부 파일, 관계 및 활동을 확장합니다. 섹션 플래그(`--comments`, `--children`, `--attachments`, `--relations`, `--activity`)는 개별적으로 작동합니다.

`orca linear view`은 Linear 사용자 지정 보기를 읽습니다. `view show`, `view issues`, `view projects`는 보기 UUID, slug 또는 `https://linear.app/<org>/view/...` URL을 받습니다. `view issues`에는 이슈 보기가, `view projects`에는 프로젝트 보기가 필요합니다.

### [MCP 방식 쓰기](/orca-docs-ko/docs/cli/reference/#mcp-style-write)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
# Create or update (omit id/--current to create; requires --team and --title on create)
orca linear save-issue --team ENG --title "Fix auth" --priority high --json
orca linear save-issue ENG-123 --state "In Progress" --assignee me --json
orca linear save-issue --current --project null --due-date null --json

orca linear relation add ENG-1 --related ENG-2 --type blocks --json
orca linear relation remove ENG-1 --related ENG-2 --type related --json
```

`save-issue` 레이블은 전체 레이블 집합을 **대체**합니다(Linear MCP의 `save_issue` 의미 체계). 리터럴 `null`는 담당자, 추정치, 기한, 프로젝트 또는 상위 항목을 지웁니다.

### [필드 도우미(계속 사용 가능)](/orca-docs-ko/docs/cli/reference/#field-helpers-still-valid)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca linear status set --current --to "In Progress" --json
orca linear assignee set --current --me --json
orca linear priority set ENG-123 --to high --json
orca linear estimate set --current --to 3 --json
orca linear due-date set --current --to 2026-08-01 --json
orca linear label add --current --label backend --json
orca linear comment add --current --body "Investigating regression" --json
orca linear comment edit <commentId> --body "Investigating the regression" --json
orca linear comment delete <commentId> --json
orca linear attach --current --url https://example.com/repro --title "Repro" --json
orca linear create --title "Flaky login test" --team ENG --priority high --json
```

`comment edit`와 `comment delete`는 정확한 Linear 댓글 ID를 대상으로 하며, `comment rm`은 삭제의 별칭입니다. 대체 텍스트를 파일이나 표준 입력에서 가져오는 경우 편집할 때 `--body-file <path|->`를 사용합니다.

버전이 일치하는 목록을 확인하려면 `orca linear --help` 또는 `orca skills get orca-linear`를 실행합니다. Orca에 연결된 작업 트리 외부에서 스크립트가 실행될 수 있으면 명시적인 이슈 ID(예: `ENG-123`)를 전달합니다.

## [스킬(로컬, 런타임 불필요)](/orca-docs-ko/docs/cli/reference/#skills-local-no-runtime-required)`Copy Anchor Link`(앵커 링크 복사)

데스크톱 `Settings`(설정) UI 없이 번들 가이드 목록을 확인하고, 버전에 맞는 가이드를 출력하거나 하이브리드 스킬 패키지를 install/update합니다.

`Copy Text`(텍스트 복사)

```
orca skills list
orca skills get orca-cli
orca skills get orchestration --references
orca skills get orchestration --reference recovery-and-cleanup
orca skills get orchestration --full
orca skills install --skill orca-cli --skill orchestration
orca skills install --all --dry-run
orca skills update --all
```

`install` / `update`는 명령을 실행하는 머신에서 Orca 자체 스킬 설치 프로그램을 실행합니다. 앱의 **`Update skills`(스킬 업데이트)**와 같은 플래너입니다. Orca 런타임에 연결하지 않으며 `npx`도 필요하지 않습니다. [Orca 스킬](/orca-docs-ko/docs/cli/skills/#keep-skills-up-to-date)을 참조합니다.

## [계정(호스트 로컬 런타임)](/orca-docs-ko/docs/cli/reference/#account-host-local-runtime)`Copy Anchor Link`(앵커 링크 복사)

Orca가 실행 중인 헤드리스 호스트(`orca serve` 또는 데스크톱 앱)에서는 해당 호스트의 셸에서 관리형 Claude/Codex 계정을 추가할 수 있습니다.

`Copy Text`(텍스트 복사)

```
orca account list
orca account add                 # Claude by default
orca account add --agent codex
```

`account add`는 호스트의 **현재** 터미널에서 `claude login` / `codex login`을 실행한 다음, 수집한 자격 증명을 로컬 런타임에 등록합니다. Codex는 기기 인증을 사용하므로 다른 시스템의 브라우저에서 인증을 완료할 수 있습니다. 클라이언트 전용 원격 세션을 통하지 말고 계정을 소유하는 시스템에서 이 명령을 실행합니다.

저장된 계정이 있는 제공자(Claude, Codex, OpenCode, Devin, Antigravity)에 대해 새 에이전트가 시작할 때 사용할 저장 계정을 전환합니다.

`Copy Text`(텍스트 복사)

```
orca account list                                               # ids, emails/labels, and the active one
orca account select --agent claude --account [email protected]    # id, email or label
orca worktree create --name task --agent claude --prompt "..."
orca account select --agent claude --account system             # back to your own sign-in
orca account rm --agent codex --account [email protected]         # forget a saved account
```

선택은 해당 호스트에서 이후 시작되는 해당 제공자의 모든 에이전트에 적용됩니다. 상태 표시줄 계정 메뉴와 같은 전환이며 특정 작업 공간 하나에만 적용되지 않습니다. 여러 계정에서 공유하는 이메일(두 조직에 속한 로그인 하나)은 거부되므로 대신 ID를 전달합니다. Antigravity에는 `system` 기본값이 없으며 `account rm`은 시스템 자격 증명을 제거하지 않습니다.

## [아티팩트](/orca-docs-ko/docs/cli/reference/#artifacts)`Copy Anchor Link`(앵커 링크 복사)

로그인한 Orca 계정을 통해 HTML 또는 Markdown을 게시합니다. 공개 링크를 보는 데는 로그인이 필요하지 않지만 create/list/update/delete에는 필요합니다. 게시는 기기의 **`Settings → Sharing → Artifacts → Allow publishing public artifact links`(설정 → 공유 → 아티팩트 → 공개 아티팩트 링크 게시 허용)**를 따릅니다. 새 프로필에서는 기본으로 켜지고 이 기본값 이전에 만든 프로필은 기존 설정을 유지합니다. 사람만 변경할 수 있으며 이 제한을 허용하는 CLI 플래그는 없습니다. 게시를 끈 뒤에도 링크를 감사하거나 철회할 수 있도록 `list`, `unshare`, `delete`는 계속 사용할 수 있습니다.

`Copy Text`(텍스트 복사)

```
orca artifacts share ./report.html --json
orca artifacts share ./notes.md --json
orca artifacts update ./notes.md --json
orca artifacts unshare ./notes.md --json
orca artifacts list --json
orca artifacts list --cursor <cursor> --json
orca artifacts delete <id> --json
```

-   허용되는 파일: `.html`, `.htm`, `.md`, `.markdown`.
-   공유 아티팩트 콘텐츠는 파일당 **10 MiB**로 제한됩니다.
-   `share`는 편집 토큰을 활성 Orca 프로필에 저장하며 출력하지 않습니다. `update` / `unshare`은 파일을 처음 공유한 로컬 경로와 프로필을 기준으로 확인합니다.
-   `list`은 페이지로 나뉩니다(`nextCursor` → `--cursor`). `delete`는 `list`의 아티팩트 ID를 받으며 원본 파일이 필요하지 않습니다.
-   상대 HTML 자산은 업로드되지 않습니다. 자체 포함 HTML 또는 절대 자산 URL을 공유합니다.
-   거부된 publish/update는 `artifact_sharing_disabled`와 함께 실패합니다. 다시 시도하는 대신 설정에서 게시를 켜거나 팀에서 차단한 경우 팀 관리자에게 요청합니다.
-   Orca 서버에서는 해당 서버에 로그인된 Orca 계정으로 아티팩트와 스킬을 게시합니다. 설정에서 그 서버를 선택해 게시를 켭니다. 게시하기에 너무 오래된 호스트는 `sharing_unavailable_on_host`과 함께 실패하므로 해당 호스트의 Orca를 업데이트합니다.
-   데스크톱: 로컬 HTML 또는 Markdown 파일을 열고 **`Share as artifact`(아티팩트로 공유)**를 사용하거나 사이드바의 **`Artifacts`(아티팩트)** 페이지에서 링크를 관리합니다.

## [자동화, 환경 및 훅](/orca-docs-ko/docs/cli/reference/#automations-environments-and-hooks)`Copy Anchor Link`(앵커 링크 복사)

예약된 프롬프트:

`Copy Text`(텍스트 복사)

```
orca automations list --json
orca automations create --name "Daily review" --trigger daily --time 09:00 --prompt "Review open changes" --provider claude --repo id:<repoId> --extra-agent-args="--model opus" --disabled --json
orca automations run <automationId> --json
```

`--extra-agent-args`은 호스트 기본값을 변경하지 않고 한 자동화의 새 실행에 적용할 모델 또는 추론 강도를 설정합니다. [예약 자동화](/orca-docs-ko/docs/cli/automations/#extra-agent-arguments)를 참조합니다.

관리형 SSH 서버:

`Copy Text`(텍스트 복사)

```
orca environment list --json
orca environment status --environment <selector> --json
orca environment update --environment <selector> --json
orca environment rollback --environment <selector> --json
orca environment recover --environment <selector> --json
orca environment stop --environment <selector> --yes --json
orca environment forget --environment <selector> --yes --json
```

`--environment`은 이 머신이 SSH를 통해 배포한 관리형 Orca 서버를 지정합니다(**`Settings → Remote hosts`(설정 → 원격 호스트)**와 같은 작업). `stop`은 서버를 폐기하고 `forget`는 호스트가 사라진 서버의 연결을 해제합니다. [SSH 워크트리 → 관리형 Orca 서버](/orca-docs-ko/docs/ssh/#managed-orca-server)를 참조합니다.

원격 런타임 환경:

`Copy Text`(텍스트 복사)

```
orca environment add --name work-laptop --pairing-code "orca://pair?code=..." --json
orca environment list --json
orca environment rm --environment <selector> --json
```

이미 저장된 서버의 코드와 함께 `environment add`을 사용하면 서버가 응답하고 코드를 수락한 뒤 이름과 ID를 유지한 채 해당 서버를 갱신합니다. 서버에서 `orca pair --grant-desktop-control`를 실행한 다음 이 방법으로 새 코드를 추가해 데스크톱 제어를 적용합니다.

에이전트 상태 훅:

`Copy Text`(텍스트 복사)

```
orca agent hooks status --json
orca agent hooks on --json
orca agent hooks off --json
```

## [에이전트 작업 습관](/orca-docs-ko/docs/cli/reference/#agent-habits)`Copy Anchor Link`(앵커 링크 복사)

-   자동화 및 에이전트 호출에는 `--json`을 우선 사용합니다.
-   UI 레이블을 파싱하지 말고 선택자를 우선 사용합니다.
-   다음 입력이 명확하지 않다면 입력을 보내기 전에 터미널 상태를 읽습니다.
-   진행 상황 체크포인트에는 워크트리 댓글을 사용합니다. [워크트리 체크포인트](/orca-docs-ko/docs/cli/worktree-checkpoints/)를 참조합니다.
-   임시 터미널 프롬프트 대신 추적되는 다중 에이전트 작업 분배에는 [Orchestration](/orca-docs-ko/docs/cli/orchestration/)을 사용합니다.
