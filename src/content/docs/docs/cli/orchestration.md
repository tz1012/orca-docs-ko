---
title: "오케스트레이션"
sourceUrl: https://orca.dev/docs/cli/orchestration
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca 오케스트레이션 CLI로 다중 에이전트 실행, 작업, 감독되는 워커, 메시지, 결정 게이트를 조정합니다.

오케스트레이션은 Orca의 구조화된 다중 에이전트 계층으로, **실행**(네임스페이스 + 코디네이터 받은 편지함), **작업**, **디스패치**, 감독되는 **워커**, 메시지 및 결정 게이트로 구성됩니다.

소유권, 완료 추적 또는 DAG가 필요할 때 사용합니다. 다른 에이전트에 단방향 메시지를 보내려면 `orca orchestration send --to <terminal handle or orca_session_id:<id>> --subject "<topic>" --body "<message>"`을 사용합니다. 실행이나 작업이 필요하지 않습니다. 감독 없이 소유권 전체를 인계하려면 `orca-cli` 스킬의 `worktree create --agent` 또는 `agent launch`을 사용합니다.

실험적 기능

실험적인 `Orchestration`(오케스트레이션) 패널과 해당 스위치는 일시적으로 사용할 수 없습니다. CLI는 실행 중인 Orca 런타임과 통신하므로 먼저 `orca status --json`이 성공해야 합니다.

이전 명령 사용 중단

`orca orchestration run` 및 `run-stop`와 `coordinator-start` / `coordinator-stop`는 **아무런 효과도 수행하지 않습니다**. 이 명령은 `orca skills get orchestration --full`를 안내하는 복구 텍스트를 반환합니다. 아래의 실행 + 워커 시작 흐름을 사용합니다.

워커는 설정의 **`Worker nesting limit`(워커 중첩 한도)**까지 보조 워커를 시작할 수 있습니다. 기본값은 4입니다. 이전에 1로 설정된 프로필은 한 번 4로 변경되며 이후 설정은 유지됩니다. 워커를 중지하면 보조 워커도 중지됩니다.

## [출력](/orca-docs-ko/docs/cli/orchestration/#output) `Copy Anchor Link`(앵커 링크 복사)

모든 오케스트레이션 명령은 기본적으로 다음 명령에 필요한 ID와 상태를 짧게 표시하며 다음 단계를 마지막에 둡니다. `--json`은 같은 필드를 한 줄짜리 JSON(`{"ok":true,"result":{...}}`)으로 출력합니다. 전체 출력을 지원하는 명령의 경우 `--full --json`은 Orca가 반환한 전체 레코드를 보기 좋은 JSON으로 출력하며 `{"ok":...,"result":{...}}` 엔벌로프를 유지합니다. `--full`만 사용하면 더 긴 텍스트 확인서를 출력합니다. `approve`과 `deny` 같은 일부 명령은 `--full`을 허용하지만 짧은 보기를 계속 출력합니다. `--full`이 없으면 명령이 실패 또는 확인되지 않은 것으로 보고한 결과는 0이 아닌 코드로 종료되고 stderr에 한 줄의 `error: <code>: <message>`을 출력합니다. `worker-start` 및 후속 작업을 시작하는 `send`은 아직 시작 중일 수 있는 워커를 `warning: <code>: <message>`로 보고하고 0으로 종료합니다. `--full`을 사용하면 실패 보고 방식은 명령과 출력 모드에 따라 달라집니다. 실패가 stdout JSON에만 표시되고 stderr에 아무것도 없거나 출력된 확인서에만 표시될 수 있으므로 종료 코드와 함께 확인서 또는 오류를 확인합니다. 다음 섹션에서는 워커 해제 및 중지 명령을 설명합니다.

### [확인되지 않은 워커 해제 및 중지](/orca-docs-ko/docs/cli/orchestration/#unconfirmed-worker-release-and-stop)`Copy Anchor Link`(앵커 링크 복사)

`worker-release`, `worker-keep-open`(또는 이전 이름 `worker-retain`) 및 `worker-stop`은 Orca가 결과를 확인할 수 없다는 확인서를 반환할 수 있습니다.

-   `worker-release`, `worker-keep-open`, `worker-retain`: `state`이 `release_unknown`입니다(코드 `release_unknown`).
-   `worker-stop`: `state`이 `stop_unknown`입니다(코드 `stop_unknown`). 이 상태가 우선합니다. 그렇지 않으면 `helpers`의 항목에 `outcome`가 `unconfirmed`으로 표시되거나 확인서에 비어 있지 않은 `helperStopError`가 있습니다(코드 `helper_stop_unknown`).

이러한 확인서의 경우 모든 출력 모드에서 명령이 1로 종료되며 stderr에 한 줄의 `error: <code>: <message>`을 출력합니다. `--json`은 `"ok": false`을 출력하며 `result`에 명령의 짧은 보기 필드가 표시됩니다. `--full --json`은 최상위 수준에 `"ok": false`, `id`, `_meta`을 출력하고 `result`에 전체 확인서를 담습니다.

이러한 명령 중 하나가 Orca의 확인서 반환 전에 실패하면(예: 잘못된 인수, 거부된 요청, 연결 끊김) 1로 종료됩니다. `--json` 또는 `--full --json`을 사용하면 stdout에 `"ok": false`가 있으며 `error` 객체가 `result`을 대체합니다. `--json`은 stderr에도 한 줄의 `error:` 진단 메시지를 출력하며 `--full --json`은 stderr에 아무것도 쓰지 않습니다. 두 경우를 구분하려면 `result` 또는 `error`을 확인합니다.

`--full --json` 출력을 Orca의 런타임 응답 엔벌로프와 대조해 검증하는 경우(여기서는 `ok: false`에 항상 `error`가 함께 표시됨), 이러한 명령의 경우 `ok: false`와 `result`이 함께 있는 형태도 허용합니다.

## [핵심 모델](/orca-docs-ko/docs/cli/orchestration/#core-model) `Copy Anchor Link`(앵커 링크 복사)

-   **실행** — 지속되는 네임스페이스이자 기본 받은 편지함입니다. 워커를 예약하거나 배치하지 않습니다.
-   **작업** — 명세, 종속성, `pending`, `ready`, `dispatched`, `completed`, `failed`, `blocked` 중 하나의 상태를 가진 작업 항목입니다.
-   **디스패치** — 터미널에서 작업을 한 번 시도하는 단위이며 `worker_done`의 수명 주기 권한을 갖습니다.
-   **메시지** — 받은 편지함 메일(`status`, `dispatch`, `worker_done`, `escalation`, `question`, `heartbeat` 등)입니다.
-   **결정 게이트** — 해결될 때까지 작업을 차단하는 코디네이터 소유 질문입니다.

완료 권한은 활성 디스패치 컨텍스트에서 발생합니다. 워커 완료 메시지에는 `taskId`과 `dispatchId`를 모두 포함해야 합니다.

`task_...`과 같이 터미널에 인쇄된 작업 ID는 클릭 가능한 링크입니다. 하나를 클릭하면 Orca 런타임에 작업의 현재 디스패치를 ​​요청하고 작업이 원격 또는 SSH 런타임에 있는 경우를 포함하여 할당된 터미널에 초점을 맞춥니다.

## [권장 감독 루프](/orca-docs-ko/docs/cli/orchestration/#preferred-supervised-loop) `Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca orchestration run-create --objective "Split checkout QA and summarize blockers"
orca orchestration task-create --spec "Audit billing settings for mobile layout" --task-title "Billing audit"
orca orchestration worker-start --task <taskId> --worktree current --agent codex
# or new worktree:
orca orchestration worker-start --task <taskId> --worktree new-child --name billing-audit --agent codex --setup run
# optional per-worker model / effort (Claude, Codex, Copilot, Cursor, Antigravity, Grok, Muse, Pi; not with --terminal):
orca orchestration worker-start --task <taskId> --worktree current --agent claude --model <opaque-model-id> --effort high
```

`--agent`에는 워커 서버에서 활성화한 모든 Orca 에이전트 ID를 지정할 수 있습니다. 예를 들어 `claude`, `codex`, `copilot`, `cursor`, `antigravity`, `muse`, `opencode`, `opencode2`을 사용할 수 있습니다. `--model`은 Claude, Codex, Copilot, Cursor, Antigravity, Grok, Muse, Pi에 대해 공급자 고유 모델 ID를 받습니다(예: `--agent muse --model muse-spark-1.3`, 또는 `agy models`에서 가져온 Antigravity의 모델 슬러그). Pi는 `provider/id` 선택자를 사용하며 `--effort`를 자체 `--thinking` 수준(off, minimal, low, medium, high, xhigh, max)에 매핑합니다. OpenCode은 실행 호스트가 CLI 버전과 모델 사용 가능 여부를 확인한 경우에만 기존 작업 트리에서 실행별 모델 지정을 허용합니다. 기본 설정을 변경하지 않고 해당 워커에만 적용되며 선택적으로 `--effort`(`none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`, `default`)을 지정할 수 있습니다. 터미널에서 기본값 이외의 추론 강도를 사용하려면 OpenCode 2.x가 필요합니다. OpenCode 2(`opencode2`)는 채팅 모드에서 `provider/model` ID와 선택적 `--effort`을 받습니다. 다른 에이전트는 자체 구성의 모델을 실행합니다. `--effort`에는 `--model`이 필요하며 해당 agent/model가 그 수준을 지원할 때만 적용됩니다. Codex 모델이 Orca의 내장 목록보다 최신이면 `--effort`에 `max`, `ultra`를 포함한 알려진 모든 값을 지정할 수 있습니다. 단, 설치된 Codex가 해당 값을 지원해야 합니다. 두 플래그 모두 기존 창을 재사용하는 `--terminal`과 함께 사용할 수 없습니다. 재정의 값은 해당 실행에만 적용되며 시작 결과에 `model` / `effort`로 표시됩니다(`--full --json`는 `launch.requested` / `launch.effective`을 표시합니다). Copilot의 경우 `launch.effective.savedArguments`에는 실행할 때 전달한 저장된 `Arguments`(인수) 설정의 플래그가 나열됩니다. 값에 비밀 정보가 들어 있을 수 있으므로 이름만 표시합니다. `[]`는 전달된 플래그가 없음을 뜻하며, Orca가 확인할 수 없거나 이전 버전 서버인 경우 필드가 생략됩니다. 터미널 워커에서는 저장된 `--model` 또는 `--reasoning-effort`이 여기에 포함되며 채팅 워커에서는 각각 `model` / `effort`로 표시됩니다. Orca이 `Permission`(권한) 설정에 따라 추가한 플래그는 나열되지 않습니다. 연합 실행에는 실행 환경설정 지원을 알리는 워커 호스트가 필요합니다.

새 워크트리의 경우 `--name`을 생략하면 Orca가 이름을 생성합니다. 동일한 저장소에서 완료되지 않은 워커가 같은 `--name`으로 시작되었더라도 새 워커는 `billing-audit-2`처럼 번호가 붙은 워크트리에서 시작되며, 확인서의 `warning`에 다른 디스패치가 표시됩니다.

새 워커는 일반적으로 새 탭에 대한 에이전트의 [채팅 또는 CLI 기본 설정](/orca-docs-ko/docs/agents/native-chat/)을 따릅니다. 봇의 홈 채팅에서 시작한 워커는 CLI를 선택했더라도 에이전트와 호스트에서 지원하는 경우 구조화된 채팅을 사용합니다. 이 워커가 시작하는 워커, 재시도 및 후속 작업에도 같은 규칙이 적용됩니다. 시작 결과에서 모드와 Orca가 터미널로 전환한 경우 그 이유를 확인합니다.

하나 이상의 저장소에서 지속적으로 실행되는 봇으로 기능 개발을 조율하는 단계별 안내는 [하나 이상의 저장소에서 기능 개발 조율](/orca-docs-ko/docs/bots/use-cases/#coordinate-a-feature-across-one-or-more-repos)을 참조합니다.

기존 터미널 에이전트를 사용하려면 `--terminal <handle>`로 해당 핸들을 전달합니다. 이렇게 하면 실행 중인 에이전트를 재사용합니다. `worker-start`에는 새 터미널을 강제로 시작하는 플래그가 없습니다.

Orca은 로컬 Antigravity 하위 워크트리의 워커를 시작하기 전에 해당 워크트리의 신뢰 설정을 준비합니다. SSH를 통한 Antigravity 감독은 이 신뢰 설정에서 지원되지 않습니다. 일반 에이전트 기능은 [지원되는 에이전트](/orca-docs-ko/docs/agents/supported/)를 참조합니다.

워커를 시작한 뒤 턴을 종료합니다. 워커가 보고하거나 질문하거나 중지되면 Orca이 코디네이터를 깨웁니다. 채팅에서는 각 메시지가 전체 내용 그대로 도착하므로 바로 처리합니다. 깨우기 알림에 `check` 명령이 표시되면(터미널이거나 전체 내용을 한 번에 전달하기에 너무 큰 채팅 메시지인 경우) 해당 명령을 실행하고 출력되는 모든 메시지를 처리합니다.

`Copy Text`(텍스트 복사)

```
orca orchestration check --run <runId>
```

워커 완료 시 다음을 실행합니다(워커 창에서 실행하며 주입된 ID를 포함합니다).

`Copy Text`(텍스트 복사)

```
orca orchestration send \
  --type worker_done \
  --subject "Completed mobile audit" \
  --body "Fixed footer overlap; no follow-ups." \
  --task-id <taskId> \
  --dispatch-id <dispatchId> \
  --outcome succeeded \
  --files-modified "src/app/settings/Billing.tsx"
```

`worker_done`에는 `--outcome succeeded|failed`가 필요합니다. `failed`은 워커가 작업을 완료할 수 없었다는 의미입니다(예: 저장소에 접근할 수 없음). 결과가 좋지 않더라도(예: 테스트에서 버그가 발견됨) 완료된 작업은 `succeeded`로 표시하고 문제는 본문에 나열합니다.

검사하거나 복구하려면 다음을 실행합니다.

`Copy Text`(텍스트 복사)

```
orca orchestration worker-show --dispatch <dispatchId>
orca orchestration worker-read --dispatch <dispatchId> --limit 50
orca orchestration worker-stop --dispatch <dispatchId>
# After an accepted worker_done: reuse the same terminal for a follow-up Dispatch, or release it
# (closes only that coordinator-owned agent terminal):
orca orchestration worker-release --dispatch <dispatchId>
# Keep a worker open after it finishes (or start it with worker-start --keep-open):
orca orchestration worker-keep-open --dispatch <dispatchId>
# --retry-of reuses the failed worker's workspace unless --worktree is passed (repeat --on for another computer):
orca orchestration worker-start --task <taskId> --retry-of <dispatchId> --agent codex
```

워커가 권한 프롬프트에서 중지되면 에스컬레이션에 해당 프롬프트가 표시됩니다. 사람만 허용할 수 있으므로 종료 메시지가 도착할 때까지 다른 작업을 계속합니다. 해당 프롬프트가 작업을 지연시키면 이유와 함께 거부해 워커가 다른 방법으로 진행하도록 합니다.

`Copy Text`(텍스트 복사)

```
orca orchestration deny --dispatch <dispatchId> --prompt <approvalId> --reason "<what to do instead>"
```

사용자가 Orca의 오케스트레이션 설정에서 **`Let coordinators approve worker permissions`(코디네이터의 워커 권한 승인 허용)**을 켜면 코디네이터도 사유와 함께 승인할 수 있습니다. 사용자에게는 `Allow`(허용)와 `Deny`(거부)가 계속 표시되며 먼저 응답한 결과가 적용됩니다. 워커를 실행하는 머신은 자체 설정을 적용합니다.

`Copy Text`(텍스트 복사)

```
orca orchestration approve --dispatch <dispatchId> --prompt <approvalId> --reason "<reason>"
```

광범위한 `terminal close`으로 대체하지 않습니다. 해제 명령이 `release_pending` 또는 `release_unknown`을 반환하면 확인서의 복구 작업을 따릅니다.

## [연합 워커(선택 사항)](/orca-docs-ko/docs/cli/orchestration/#federated-workers-optional) `Copy Anchor Link`(앵커 링크 복사)

다른 프로젝트나 이름이 지정된 컴퓨터에 새 워크트리를 만들려면 `orca host list --json`을 실행합니다. `kind: environment` 행만 페어링된 서버입니다. 사용자가 지정한 이름이 SSH 대상과 서버처럼 여러 호스트 유형과 일치하면 사용자에게 확인합니다. 각 페어링된 서버에서 `orca project setups --environment local --json`과 `orca project setups --environment <server-id> --json`을 비교합니다. `projectId`으로 일치시키고, 응답하는 컴퓨터에서 `setupState: ready`, 비어 있지 않은 `repoId`, `folder`이 아닌 `kind`, `hostId: local`을 갖춘 행을 선택합니다. 해당 행의 `repoId`을 `--repo id:<repoId>`으로 전달합니다. `hostId`이 `local`이 아닌 행은 서버 뒤의 SSH 대상을 설명하며 `--on`을 통해 새 워크트리를 호스팅할 수 없습니다. 이것이 유일한 설정이거나 고정된 컴퓨터에 사용할 수 있는 설정이 없다면 시작하지 말고, 등록 위치와 사용할 수 없는 이유를 사용자에게 알립니다. 기존 워크스페이스에서 작업할 때는 `--repo` 없이 정확한 워크트리 선택자를 사용합니다.

사용자가 선택한 컴퓨터를 따릅니다. 전체 선택 순서와 작업 명세에 배치 정보를 기록하는 방법은 `orca skills get orchestration --reference references/placement-and-remote.md`을 실행하여 확인합니다.

`Copy Text`(텍스트 복사)

```
orca orchestration worker-start \
  --task <taskId> \
  --on windows \
  --worktree new-top-level \
  --repo id:<repoId> \
  --name remote-worker \
  --agent codex \
  --setup run
orca orchestration send --to dispatch:<dispatchId> --subject "Follow-up" --body "…"
```

사이드바에서 서버의 워크트리를 사용자 워크스페이스 아래에 중첩하려면 대신 `--worktree new-child`을 사용합니다. 컴퓨터 간 중첩을 지원하기에 너무 오래된 서버도 워커를 최상위에서 시작하며 확인서에 `warning`을 표시합니다.

이후 명령은 디스패치 ID로 라우팅되므로 `--on`을 반복하지 않습니다.

## [저수준 디스패치(사용자 지정 토폴로지)](/orca-docs-ko/docs/cli/orchestration/#low-level-dispatch-custom-topology) `Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca worktree create --name billing-audit --agent codex --json
orca terminal wait --terminal <workerHandle> --for tui-idle --timeout-ms 60000 --json
orca orchestration dispatch --task <taskId> --to <workerHandle> --inject
```

## [메시징 참고 사항](/orca-docs-ko/docs/cli/orchestration/#messaging-notes) `Copy Anchor Link`(앵커 링크 복사)

-   기본 `check`은 바인딩된 실행의 다음 미확인 메일 묶음을 하나의 Delivery로 반환하고 처리됨으로 표시합니다. 긴급, 높음, 보통 우선순위 순으로 묶음을 채우며 같은 우선순위에서는 오래된 메일이 먼저 선택됩니다. 묶음은 도착 순서로 나열되므로 오래된 보통 메일이 이후 `check`에서 도착할 수 있습니다. `--ack <deliveryId>`은 처리됨으로 표시하지 않는 이전 Orca 버전의 Delivery를 확인합니다. 단독으로 사용하면 새 메일을 읽지 않으며 `--wait`와 함께 사용하면 다음 Delivery를 기다렸다가 가져옵니다.
-   `--peek` / `--all`은 메일을 소비하지 않고 `deliveryId`을 반환하지 않으므로 단독으로는 편지함을 비우지 않습니다. `--all`과 실행의 `--peek`는 최대 100개 행을 표시합니다. 편지함을 비우려면 일반 `check`이 `No messages.`을 출력할 때까지 반복합니다(`--json`을 사용하는 경우 `messages`가 빌 때까지). 이전 Orca 버전에서 `--ack <deliveryId>`을 요구하면 각 Delivery를 먼저 확인하지 않을 경우 `check`가 다시 반환합니다.
-   그룹 주소: `@all`, `@idle`, `@claude`, `@codex`, `@opencode`, `@gemini`, `@droid`, `@grok`, `@cursor`, `@worktree:<id>` — `worker_done`에는 절대 사용하지 않습니다.
-   `@worktree:<id>`을 제외한 모든 그룹은 발신자 자신의 실행에 속한 활성 디스패치를 가리키며 각 디스패치의 편지함으로 전달됩니다(중첩 코디네이터의 경우 하위 실행 편지함). 어떤 실행에도 속하지 않은 발신자는 거부됩니다. `--run`은 수신 대상과 일치해야 하며 구성원 자격을 부여하지 않습니다.
-   실행 그룹에는 해당 실행을 소유하는 코디네이터가 포함되지 않습니다. 차단 요인을 보고하는 워커는 `run:<id>`에 보냅니다. `@worktree:<id>`에는 해당 워크스페이스의 코디네이터가 포함됩니다.
-   PowerShell 그룹 주소는 `--to "@all"`처럼 따옴표로 묶습니다.
-   메시지나 깨우기 알림 없이 일상적인 진행 상황을 남기려면 활성 워커가 `orca orchestration task-update --note "..."`을 사용할 수 있습니다(최대 500자). 메모는 워커 보기에 표시됩니다. 이전 런타임에서는 이 기능이 지원되지 않을 수 있습니다.

`Copy Text`(텍스트 복사)

```
orca orchestration send --to @all --subject "Heads up" --body "Pausing dispatches for a review."
orca orchestration send --to @idle --subject "Anyone free?"
orca orchestration send --to @codex --subject "Codex workers in this Run only"
```

대기가 활성화된 동안 CLI는 15초마다 작은 JSON 하트비트 줄을 stderr에 내보냅니다. stdout에는 최종 명령 결과만 유지됩니다.

## [워커 계약](/orca-docs-ko/docs/cli/orchestration/#worker-contract) `Copy Anchor Link`(앵커 링크 복사)

디스패치된 워커는 코디네이터와 통신하는 방법을 안내하는 서문을 받습니다.

-   실패하더라도 `--outcome`와 함께 `worker_done`을 정확히 한 번 보냅니다.
-   수행한 내용, 발견한 내용, 남은 내용을 담은 짧은 `--body` 요약을 포함합니다.
-   오래된 재시도가 잘못된 디스패치를 완료하지 않도록 작업 ID와 디스패치 ID를 모두 포함합니다.
-   질문에는 로컬 TUI 프롬프트 대신 `orca orchestration ask`을 사용한 뒤 턴을 종료합니다. Orca은 답변을 메일로 보내 워커를 깨웁니다. 채팅에서는 메시지 하나로 전달하기에 너무 큰 경우가 아니면 전체가 도착합니다. 깨우기 알림에 `check` 명령이 표시되면 항상 실행합니다.

`Copy Text`(텍스트 복사)

```
orca orchestration ask \
  --question "Should I update the shared component or only this page?" \
  --options "shared,page-only"
```

`ask`은 질문을 기록하고 `pending: true`과 함께 즉시 반환합니다. 대신 답변이 올 때까지 차단하려면 `--wait` 또는 `--resume <message_id>`을 추가합니다. `--json`을 사용했다면 `jq -r .result.answer`으로 읽습니다.

## [결정 게이트](/orca-docs-ko/docs/cli/orchestration/#decision-gates) `Copy Anchor Link`(앵커 링크 복사)

작업자와 코디네이터 간의 질문에는 `ask`을 사용하세요. 코디네이터가 작업 DAG를 생성했고 결정이 기록될 때까지 작업을 차단하려는 경우 명시적 게이트를 사용합니다.

`Copy Text`(텍스트 복사)

```
orca orchestration gate-create \
  --task <taskId> \
  --question "Merge the shared button change into the task branch?" \
  --options '["yes","no"]'

orca orchestration gate-resolve --id <gateId> --resolution "yes"
```

첫 번째 해결 결과가 유지됩니다. 같은 결과를 반복하면 성공하고, 다른 결과는 `answer_conflict`과 함께 실패합니다.

## [복구](/orca-docs-ko/docs/cli/orchestration/#recovery) `Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca orchestration dispatch-show --task <taskId>
orca orchestration dispatch-show --task <taskId> --preamble
orca orchestration task-list
orca orchestration task-update --id <taskId> --status blocked --result '{"reason":"waiting on credentials"}'
```

오케스트레이션 상태를 의도적으로 포기할 때만 초기화합니다.

`Copy Text`(텍스트 복사)

```
orca orchestration reset --tasks
orca orchestration reset --messages
orca orchestration reset --all
```

`reset`은 런타임 전역 오케스트레이션 상태에 영향을 줍니다. 의도한 정리 작업이 아니라면 다른 코디네이터가 활성 상태일 때 실행하지 않습니다.

## [워커가 종료될 때](/orca-docs-ko/docs/cli/orchestration/#when-a-worker-ends) `Copy Anchor Link`(앵커 링크 복사)

-   **`Settled`(확정됨)**은 Dispatch 시도와 `worker_done`에서의 Task 결과가 정해졌음을 뜻합니다. `worker_done`은 완료(`succeeded`)와 실패(`failed`)를 모두 확정합니다. 터미널 워커가 보고 없이 종료되면 Orca는 Dispatch를 실패 처리하고 Task를 `ready`으로 돌려보내거나 회로 차단기가 작동한 경우 실패 처리한 뒤 조정자에게 메일을 보냅니다. `exited` `stopReason`은 프로세스 종료를 확인합니다. `lost` `stopReason`은 패널 닫기, 종료 또는 계속 실행을 확인하지 못한 재시작 복구, 기타 연결 상실 경로 뒤에 발생할 수 있습니다. 원래 에이전트가 계속 실행 중일 수 있으므로 메일을 보내거나 재시도하기 전에 `worker-show`을 확인합니다.
-   **`Ended`(종료됨)**는 세션이 폐기된 것이 아니라 휴면 상태임을 뜻합니다. 완료된 워커는 열어 두도록 설정하지 않은 경우(`--keep-open` 또는 `worker-keep-open`) 에이전트가 쉬는 동안 자동으로 닫힐 수 있으며 Task 결과는 바뀌지 않습니다. 기록은 유지됩니다. 로컬 Orca와 `orchestration.remote-owned-workers.v1`를 알리는 페어링 서버에서 `send --to dispatch:<id>`은 적격한 열린 에이전트를 재사용하거나, 재개 가능한 세션을 다시 열거나, 후속 Task를 시작할 수 있으며 영수증에 수행된 작업이 표시됩니다. 레거시 페어링 서버 연결만 `send`을 `dispatch_inactive`과 함께 거부합니다. 이 경우 `worker-start --on <server>`으로 새 작업을 시작합니다.
-   **`Destroyed`(폐기됨)**에는 프로세스가 사라졌다는 증명이 필요합니다. `worker-stop`은 중지 또는 종료가 확인된 경우에만 확정되지 않은 워커를 확정합니다. 그렇지 않으면 `stop_unknown`과 함께 종료 코드 1을 반환하므로 다시 작업하기 전에 `worker-show`을 확인합니다. `worker-start --terminal`으로 연결된 워커가 시작 명령이 생성하지 않은 터미널(예: `orca terminal create`에서 만든 터미널)에 속하면 `processAction: none`로 격리되며 터미널은 열린 상태로 남습니다. 중지하려면 `orca terminal close --terminal <handle>`을 실행하고 `worker-show`의 핸들을 전달합니다. `worker-release`은 확정된 워커의 완료 후 정리를 수행하고, 시작 실패로 남은 활성 터미널도 회수합니다. `release_pending`은 인벤토리 확인이나 재연결 후 재시도하지만 `release_unknown`은 종료 코드 1을 반환합니다. `worker-show`을 확인하고 새 요청 ID인 `--retry-request` 없이 다시 시도합니다. 확정된 워커 정리 작업은 종료가 증명된 항목만 해제합니다.

응답 없음, 시간 초과 또는 `unverifiable` 활성 상태는 종료 증거가 아닙니다. 확정된 작업에도 여전히 활성 상태이거나 확인할 수 없는 리소스가 있을 수 있습니다. `worker-abandon`은 프로세스를 종료하거나 종료를 입증하지 않고 할당을 차단합니다. 전체 상태 용어집은 `orca skills get orchestration --reference references/worker-teardown.md`을 실행하여 확인합니다.

## [올바른 명령 선택](/orca-docs-ko/docs/cli/orchestration/#choosing-the-right-command) `Copy Anchor Link`(앵커 링크 복사)

다른 에이전트에 단방향 메시지를 보내려면 `orca orchestration send`을 사용합니다. 일반 메일의 경우 채팅에는 발신자 헤더와 함께 전체 메시지가 도착합니다. 메시지 하나로 전달하기에 너무 크면 대신 `orca orchestration check`을 실행하라는 안내가 표시됩니다. Orca은 터미널 에이전트의 입력에 사용자의 단어를 입력하지 않으며, 에이전트는 `check`을 통해 메일을 읽습니다. 확인서는 메일이 저장되었다는 뜻이지 읽었다는 뜻이 아닙니다. 완료된 워커의 `dispatch:<id>`에 보내면 로컬 Orca 또는 `orchestration.remote-owned-workers.v1`을 갖춘 페어링된 서버에서 후속 작업을 시작할 수도 있으며, 확인서에 수행된 작업이 표시됩니다. 디스패치 후속 작업에는 `--on`을 전달하지 않습니다. 레거시 페어링 서버 연결만 `send`을 `dispatch_inactive`과 함께 거부합니다. 이 경우 `worker-start --on <server>`으로 새 작업을 시작합니다. 셸, 개발 서버, REPL에는 `orca terminal send`을 사용하며 에이전트 메시지에는 사용하지 않습니다.

워커가 `worker_done`을 보고하고 코디네이터를 통해 질문하며 작업 ID로 추적되어야 하면 `orca orchestration worker-start` 또는 `dispatch --inject`를 사용합니다.

지속되는 실행 네임스페이스와 감독되는 다중 에이전트 루프가 필요하면 사용 중단된 `orchestration run` 명령이 아니라 `orca orchestration run-create` + 작업 + 워커를 사용합니다.

## [전체 가이드](/orca-docs-ko/docs/cli/orchestration/#full-guide) `Copy Anchor Link`(앵커 링크 복사)

명령 플래그는 앱과 함께 변경됩니다. 설치 후 에이전트는 다음을 실행해야 합니다.

`Copy Text`(텍스트 복사)

```
orca skills get orchestration --full
```
