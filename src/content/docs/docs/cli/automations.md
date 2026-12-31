---
title: "예약된 자동화"
sourceUrl: https://orca.dev/docs/cli/automations
checkedAt: "2026-12-31T01:04:59.473Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

cron 또는 RRULE 트리거, 사전 검사, 세션 재사용, 추가 에이전트 인수를 사용하여 CLI에서 예약된 Orca 자동화를 만들고 검사하고 실행합니다.

Orca 자동화는 CLI에서 일정에 따라 프롬프트를 실행하므로 워크트리를 직접 열지 않아도 반복 분류, 검토, 유지 관리 작업을 시작할 수 있습니다. 이 페이지에서는 비활성화된 자동화를 만들고 검사한 다음 준비가 되면 실행합니다.

## [안전한 첫 자동화 만들기](/orca-docs-ko/docs/cli/automations/#create-a-safe-first-automation) `Copy Anchor Link`(앵커 링크 복사)

프롬프트와 대상을 조정하는 동안 `--disabled`로 시작하세요.

`Copy Text`(텍스트 복사)

```
orca automations create \
  --name "Weekday triage" \
  --trigger weekdays \
  --time 09:00 \
  --prompt "Triage new issues and summarize blockers" \
  --provider codex \
  --repo my-repo \
  --disabled \
  --json
```

`--trigger`은 `hourly`, `daily`, `weekdays`, `weekly` 같은 프리셋과 cron 표현식 또는 RRULE 문자열을 받습니다. RRULE 문자열은 `FREQ=HOURLY|DAILY|WEEKLY`, `BYDAY`(주간 전용), `BYHOUR`(일간 및 주간), `BYMINUTE`으로 구성합니다. `INTERVAL`이나 `COUNT` 같은 다른 RRULE 부분은 거부됩니다. 런타임 기본 시간대 대신 특정 IANA 시간대를 따르게 하려면 `--timezone <tz>`을 사용합니다. Tuesday/Thursday/Saturday처럼 프리셋 레이블이 없는 여러 요일 규칙은 데스크톱 UI에 저장된 일정 그대로 표시됩니다.

## [실행 위치 선택](/orca-docs-ko/docs/cli/automations/#choose-where-runs-happen) `Copy Anchor Link`(앵커 링크 복사)

실행할 때마다 저장소에서 작업을 만들거나 선택해야 하면 `--repo <selector>`을 사용합니다. 자동화가 기존 Orca 작업 트리나 폴더 작업 공간 안에서 실행되어야 하면 대신 `--workspace <selector>`를 사용합니다.

`Copy Text`(텍스트 복사)

```
orca automations create \
  --name "Nightly status" \
  --trigger "0 18 * * 1-5" \
  --prompt "Summarize today's changes" \
  --provider claude \
  --workspace active \
  --disabled
```

두 대상 플래그를 모두 생략하면 Orca은 가능한 경우 현재 셸 디렉터리에서 바깥쪽 작업 트리를 확인합니다.

Orca 서버의 기존 워크스페이스에서 예약 실행이 이루어지면 Orca은 시작 후 프롬프트를 읽는 에이전트(Aider, Goose, Amp 등)가 준비된 뒤 유휴 상태로 남지 않도록 자동화 프롬프트를 입력합니다. Claude 및 Codex처럼 명령줄에서 프롬프트를 받는 에이전트에는 시작할 때 전달합니다.

## [예약 실행 전 사전 검사](/orca-docs-ko/docs/cli/automations/#precheck-before-a-scheduled-run) `Copy Anchor Link`(앵커 링크 복사)

예약 실행 직전에만 셸 명령을 실행하려면 `--precheck <command>`을 사용합니다. 종료 코드 `0`이면 계속 진행하고, 그 밖의 종료 코드, 오류, 시간 초과가 발생하면 실행을 건너뜁니다. 제한 시간은 `--precheck-timeout <seconds>`으로 설정하며 기본값은 `60`입니다. 건너뛴 실행은 Orca 실행 기록과 `orca automations runs --id <automationId> --json`에 `skipped_precheck` 상태로 표시됩니다.

`Copy Text`(텍스트 복사)

```
orca automations create \
  --name "PR review" \
  --trigger hourly \
  --precheck "gh pr list --json number -q .[0].number" \
  --prompt "Review requested PRs" \
  --provider codex \
  --repo my-repo \
  --disabled \
  --json
```

## [프로젝트 호스트/설정 대상](/orca-docs-ko/docs/cli/automations/#project-host--setup-targets) `Copy Anchor Link`(앵커 링크 복사)

자동화를 `--repo` / `--workspace`에서만 실행하지 않고 특정 프로젝트 호스트 설정에서 실행해야 하는 경우 다음을 사용합니다.

`Copy Text`(텍스트 복사)

```
orca automations create \
  --name "Remote triage" \
  --trigger daily \
  --time 09:00 \
  --prompt "Triage open issues" \
  --provider claude \
  --project <projectId> \
  --host <host> \
  --disabled \
  --json
```

`--project`에는 `orca project list`의 프로젝트 ID 또는 표시 이름을 지정합니다. `--host`에는 `orca host list`의 `local`, `ssh:<target-id>`, `runtime:<environment-id>` 또는 기본 이름을 지정합니다. 프로젝트가 한 호스트에만 설정되어 있으면 이 값을 완전히 생략할 수 있으며 Orca은 해당 호스트를 사용합니다. 여러 호스트에 설정되어 있으면 오류에 각 호스트와 선택할 플래그가 표시됩니다.

설정 ID가 이미 있으면 `--project-host-setup <id>`을 사용합니다. 선택 사항인 `--source-context '<json>'`는 task/provider 데이터를 host/account에 고정합니다. 고정을 해제하려면 편집할 때 `null`를 전달합니다.

## [여러 호스트의 자동화 관리](/orca-docs-ko/docs/cli/automations/#manage-automations-across-hosts) `Copy Anchor Link`(앵커 링크 복사)

데스크톱 **`Automations`(자동화)** 페이지는 이 컴퓨터와 지원되는 연결 Orca 호스트의 일정을 하나의 표로 불러옵니다. **`Host`(호스트)** 열에는 각 자동화가 저장되고 예약된 위치가 표시됩니다. 하나 이상의 호스트를 표시하려면 **`Filters → Host`(필터 → 호스트)**를 사용하고, 전체를 표시하려면 **`All hosts`(모든 호스트)**로 돌아갑니다.

데스크톱 UI에서 자동화를 만들 때는 프로젝트를 선택하기 전에 **`Create on`(생성 위치)**에서 호스트를 선택합니다. 그러면 프로젝트 선택기에 해당 대상에서 사용할 수 있는 프로젝트가 표시됩니다. 최신 Orca 서버가 필요한 연결 호스트는 선택기에서 사라지지 않고 **`Update server`(서버 업데이트)** 메시지와 함께 비활성화된 상태로 계속 표시됩니다.

## [누락된 실행의 유예 시간](/orca-docs-ko/docs/cli/automations/#missed-run-grace) `Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca automations edit <automationId> --missed-run-grace-minutes 30 --json
```

## [기존 자동화 세션 재사용](/orca-docs-ko/docs/cli/automations/#reuse-an-existing-automation-session) `Copy Anchor Link`(앵커 링크 복사)

기존 작업 트리를 대상으로 하는 자동화의 경우 매번 빈 터미널에서 시작하는 대신 나중에 실행이 이전 라이브 자동화 터미널에서 계속되어야 하는 경우 `--reuse-session`을 추가하세요.

`Copy Text`(텍스트 복사)

```
orca automations create \
  --name "Inbox digest" \
  --trigger hourly \
  --prompt "Summarize unread mail" \
  --provider codex \
  --workspace active \
  --reuse-session \
  --disabled
```

실행할 때마다 자동화를 새로운 터미널로 다시 전환하려면 `orca automations edit <automationId> --fresh-session --json`을 사용하세요.

## [추가 에이전트 인수](/orca-docs-ko/docs/cli/automations/#extra-agent-arguments) `Copy Anchor Link`(앵커 링크 복사)

예를 들어 다른 모델을 사용하도록 특정 자동화의 에이전트 명령에 인수를 추가합니다.

`Copy Text`(텍스트 복사)

```
orca automations create \
  --name "Docs pass" \
  --trigger daily \
  --prompt "Tidy the docs" \
  --provider claude \
  --extra-agent-args="--model opus --add-dir docs" \
  --disabled
```

데스크톱 자동화 편집기에서 같은 필드는 **`Advanced → Extra agent arguments`(고급 → 추가 에이전트 인수)**입니다. 새로 실행할 때마다 Orca은 해당 에이전트에 설정된 호스트의 기본 `Arguments`(인수)에서 시작하여 추가 인수를 덧붙입니다. 추가 인수의 모델 또는 추론 강도 옵션은 기본값의 해당 옵션을 대체합니다. 값이 `--`으로 시작하므로 `=`을 사용해 전달합니다.

저장된 추가 인수는 Windows를 포함한 모든 호스트에서 같은 따옴표 규칙을 사용합니다. 공백이 포함된 값은 작은따옴표나 큰따옴표로 감싸고, `--add-dir 'C:\work\my docs'`처럼 경로의 백슬래시를 유지하려면 작은따옴표를 사용합니다. Orca은 이를 리터럴 인수로 전달하며 셸 명령과 확장은 지원하지 않습니다.

추가 인수에는 모델 및 추론 강도 옵션과 함께 Claude의 `--add-dir`, Copilot의 `--context`(`default` 또는 `long_context`)만 허용되며, 지원 대상은 Antigravity, Claude, Codex, CodeBuddy, Copilot, Cursor, Grok, OMP, Pi입니다. Pi에는 `--model`과 `--thinking`을 사용합니다. 기본 `--provider`은 유지되며 모델의 범위를 지정합니다. 권한, 구성, 프롬프트, 세션 옵션은 거부됩니다. 추가 인수를 사용하려면 실행할 때마다 새 세션이 필요하므로 `--reuse-session`과 함께 사용할 수 없습니다. 추가 인수를 지우려면 `orca automations edit <automationId> --extra-agent-args=`을 사용합니다.

## [검토 및 활성화](/orca-docs-ko/docs/cli/automations/#review-and-enable) `Copy Anchor Link`(앵커 링크 복사)

활성화하기 전에 자동화를 나열하고 검사하십시오.

`Copy Text`(텍스트 복사)

```
orca automations list --json
orca automations show <automationId> --json
orca automations edit <automationId> --enabled --json
```

데스크톱 자동화 목록에 일정이 많으면 검색 필드를 사용하여 **`name`(이름)**, **`project`(프로젝트)** 또는 **`prompt`(프롬프트)** 텍스트로 필터링합니다. SSH 호스트에 저장된 외부 자동화는 해당 호스트의 연결이 끊겨도 삭제를 포함하여 관리할 수 있는 작업으로 계속 표시됩니다. 일정을 제거하기 위해 활성 SSH 세션을 유지할 필요가 없습니다.

**`Filters`(필터)**를 사용하여 **`Host`(호스트)**, **`Enabled`(활성화됨)** 또는 **`Paused`(일시 중지됨)** 상태, 마지막 실행 결과인 **`Failed`(실패)**, **`Succeeded`(성공)** 또는 **`Never ran`(실행 기록 없음)**, 하나 이상의 **`Agents`(에이전트)**를 기준으로 목록을 좁힙니다. 목록이 길면 에이전트 하위 메뉴에서 검색합니다. 활성 필터는 표 위에 개별적으로 제거할 수 있는 필로 표시됩니다. 표에는 각 자동화의 호스트, 마지막 실행 결과 및 상대 시간이 표시됩니다. **`Name`(이름)** 또는 **`Last run`(마지막 실행)** 열을 클릭하여 정렬합니다. 이름은 사전순으로 정렬되며, 마지막 실행은 기본적으로 최신순으로 정렬됩니다.

자동화 목록이 열려 있을 때 검색 필드에 입력하고 **`ArrowUp`(위쪽 화살표)** 또는 **`ArrowDown`(아래쪽 화살표)**을 눌러 표시된 일치 행 사이에서 선택 항목을 이동합니다. 목록은 선택된 행이 보이도록 유지합니다. 보조 키와 함께 입력하거나 IME 조합 중일 때에는 일반적인 커서 동작을 유지합니다.

자동화 세부 정보에서도 키보드 탐색을 사용할 수 있습니다. **`Enter`(Enter 키)**를 눌러 선택한 자동화 또는 실행을 열고, **`ArrowUp`(위쪽 화살표)** / **`ArrowDown`(아래쪽 화살표)**으로 실행 기록을 이동하며, **`ArrowLeft`(왼쪽 화살표)** / **`ArrowRight`(오른쪽 화살표)**으로 `Overview`(개요)와 `Runs`(실행) 사이를 전환합니다. **`Escape`(Escape 키)**를 누르면 세부 정보 보기에서 목록으로 돌아갑니다. 개별 실행 페이지에서는 이전 및 다음 실행 화살표나 **`J`(J 키)** / **`K`(K 키)**로 실행 사이를 이동합니다.

이름, 프롬프트, 공급자, 대상, 일정 또는 활성화 상태를 변경하려면 `edit`을 사용합니다. `remove`는 자동화와 실행 기록을 삭제합니다.

## [요청 시 실행](/orca-docs-ko/docs/cli/automations/#run-on-demand) `Copy Anchor Link`(앵커 링크 복사)

자동화를 생성한 후 다음 예약 시간을 기다리기 전에 수동으로 트리거하여 프롬프트와 대상을 확인하세요.

Orca의 **`Run now`(지금 실행)**와 `orca automations run`은 의도적으로 사전 검사를 우회하므로 자동화를 테스트하거나 예약 조건을 무시할 수 있습니다.

`Copy Text`(텍스트 복사)

```
orca automations run <automationId> --json
orca automations runs --id <automationId> --json
```

워크스페이스를 열거나 대상에 다시 연결하기 전에 실행이 실패하면 Orca에서 해당 실행을 열고 **`Rerun`(다시 실행)**을 클릭해 재시도합니다. 재시도는 원래 예약 시간, 시간대 및 이벤트를 유지하고 이를 에이전트에게 알려 주므로 일간 보고서의 “어제”는 여전히 실패한 실행의 전날을 의미합니다. `/goal clear`과 같은 슬래시 명령인 프롬프트는 실행에 이벤트가 없으면 이러한 안내 없이 저장된 그대로 전송합니다. 실행에 이벤트가 있는 경우(**`Run now`(지금 실행)**로 재생한 이벤트도 포함), 명령 뒤에 이벤트 세부 정보와 안내를 추가합니다. **`Run now`(지금 실행)**와 `orca automations run`은 항상 현재 시간을 기준으로 새 실행을 시작합니다.

## [다음 단계](/orca-docs-ko/docs/cli/automations/#next-steps) `Copy Anchor Link`(앵커 링크 복사)

-   [Orca CLI 개요](/orca-docs-ko/docs/cli/overview/) — 워크트리, 터미널, 브라우저 제어를 포함한 나머지 CLI 기능을 살펴봅니다.
-   [스킬 레지스트리 및 MCP](/orca-docs-ko/docs/cli/skills/) — 에이전트가 같은 명령을 호출할 수 있도록 Orca CLI 스킬을 설치합니다.
