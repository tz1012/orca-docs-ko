---
title: "Hermes Agent 설정"
sourceUrl: https://orca.dev/docs/agents/hermes
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Hermes Agent를 설치하고 로그인한 뒤 Orca의 `Chat`(채팅) 보기에서 사용합니다. 권한 모드, 게이트웨이, 알려진 제한 사항도 설명합니다.

Orca은 터미널 또는 [Chat 보기](/orca-docs-ko/docs/agents/native-chat/)에서 [Hermes Agent](https://hermes-agent.nousresearch.com/docs/)를 실행합니다. Chat은 Hermes의 Agent Client Protocol 서버인 `hermes acp`를 통해 Hermes와 통신하며, Hermes 0.23.0 이상이 필요합니다.

## [설치 및 로그인](/orca-docs-ko/docs/agents/hermes/#install-and-sign-in)`Copy Anchor Link`(앵커 링크 복사)

작업공간을 실행하는 컴퓨터에 Hermes을 설치합니다.

`Copy Text`(텍스트 복사)

```
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

설치 프로그램은 `hermes` 명령을 `~/.local/bin`에 배치합니다. Windows에서는 `%LOCALAPPDATA%\hermes`의 `bin` 폴더에 배치합니다. 해당 폴더가 `PATH`에 없어도 Orca은 그 위치를 확인합니다.

그런 다음 모델 제공자를 선택하고 로그인합니다.

`Copy Text`(텍스트 복사)

```
hermes model
```

Hermes에 제공자를 설정하기 전에 시작한 채팅에는 같은 명령을 실행하는 **`Sign in`(로그인)** 카드가 표시됩니다. 채팅을 시작하지 않고 설치 상태를 확인하려면 `hermes acp --version`와 `hermes acp --check`를 실행합니다.

## [Chat에서 사용](/orca-docs-ko/docs/agents/hermes/#use-it-in-chat)`Copy Anchor Link`(앵커 링크 복사)

**`Settings → Agents`(설정 → 에이전트)**를 열고 **`Hermes`(해당 에이전트)** 행에서 **`Chat`(채팅)**을 선택하면 새 Hermes 탭이 채팅으로 열립니다. 또는 `New Tab`(새 탭) 메뉴에서 **`Hermes → Launch chat`(해당 에이전트 → 채팅 시작)**을 선택합니다.

모델 및 추론 강도 선택기에는 Hermes이 현재 제공자에 대해 보고하는 항목이 표시됩니다. 사용자 지정 OpenAI 호환 엔드포인트에서는 설정된 모델 하나만 표시됩니다.

권한 모드는 Hermes 자체의 승인 설정에 다음과 같이 대응합니다.

| Orca 모드 | Hermes의 동작 |
| --- | --- |
| `Ask for approval`(승인 요청) | 파일을 편집할 때마다, 그리고 승인 규칙에서 표시한 명령을 실행하기 전에 승인을 요청합니다. |
| `Accept edits`(편집 허용) | 작업공간과 임시 폴더 안의 편집을 허용하지만, 민감한 경로와 표시된 명령에는 계속 승인을 요청합니다. |
| `Full access`(전체 액세스) | 파일 편집을 허용하며 Orca은 Hermes가 보내는 모든 요청을 승인합니다. |

승인이 필요한 명령은 채팅별 설정이 아니라 Hermes 프로필 설정(`config.yaml`의 `approvals.mode`)입니다. Orca는 `--yolo`를 사용해 Hermes를 시작하지 않으므로 채팅을 **`Ask for approval`(승인 요청)**로 되돌리면 다시 승인을 요청합니다.

**/compact**은 Hermes의 `/compress`를 실행하고, **/clear**는 새 대화를 시작합니다. Hermes의 다른 슬래시 명령은 작성기의 명령 메뉴에 표시됩니다. 단, 채팅의 대화 기록 아래에 있는 대화 내용을 비우는 `/reset`는 제외됩니다.

## [Hermes 게이트웨이](/orca-docs-ko/docs/agents/hermes/#the-hermes-gateway)`Copy Anchor Link`(앵커 링크 복사)

Hermes은 프로필별 게이트웨이 프로세스에서 대화와 도구를 실행합니다. 첫 번째 `hermes acp`가 게이트웨이를 시작하며, 마지막 클라이언트가 연결을 끊은 뒤에도 약 10분 동안 계속 실행됩니다. 이에 따라 다음과 같이 동작합니다.

-   게이트웨이가 중지된 뒤 처음 여는 채팅은 시작하는 데 약 1분이 걸릴 수 있습니다.
-   도구는 게이트웨이를 시작한 프로세스의 환경에서 실행됩니다. 따라서 Hermes 행의 **`Environment`(환경)**에 추가한 변수는 게이트웨이가 다시 시작된 뒤에야 도구에 전달됩니다. `hermes gateway stop`로 게이트웨이를 중지합니다.
-   채팅을 닫거나 **`Stop`(중지)**을 누르면 게이트웨이에서 해당 턴이 취소됩니다.
-   게이트웨이 하나가 프로필의 모든 채팅을 처리합니다. 따라서 Orca의 Hermes 플러그인은 도구가 시작될 때 각 도구에 해당 채팅의 Orca ID를 전달합니다. 그러면 `orca` 명령은 Hermes 도구 안에서 해당 도구를 실행한 채팅 또는 봇으로 동작합니다. 오케스트레이션, `orca bot`, `orca slack`, 봇의 Google 권한은 다른 채팅에서와 똑같이 작동합니다. 이 기능에는 Hermes 0.23.1 이상과 Orca의 Hermes용 에이전트 상태 후크가 필요합니다. 후크는 Hermes 홈과 실행 프로필(`hermes profile use`)에 설치됩니다. 프로필을 전환한 뒤에는 Orca을 다시 시작하거나 후크를 껐다가 켜 새 프로필에 설치합니다. Orca은 다음 채팅을 시작할 때 이미 실행 중인 게이트웨이의 플러그인을 그 자리에서 다시 불러옵니다. 다시 불러오지 못하면 `hermes gateway stop`을 실행합니다.
-   인라인 시각 자료(`::orca-visual{file=...}`)도 Orca의 Hermes 플러그인을 통해 전달됩니다. 각 채팅은 자체 스크래치 폴더(`ORCA_CHAT_SCRATCH_DIR`)와 인라인 시각 자료 프롬프트 섹션을 사용하며 작업공간에 `.hermes.md`를 쓰지 않습니다. Orca의 Hermes용 에이전트 상태 후크와 **`Settings → Chat & voice → Inline visuals`(설정 → 채팅 및 음성 → 인라인 시각 자료)**를 켭니다. 플러그인 프롬프트 섹션을 지원하는 Hermes 0.23.1 이상이 필요합니다.

## [원격 호스트](/orca-docs-ko/docs/agents/hermes/#remote-hosts)`Copy Anchor Link`(앵커 링크 복사)

워크스페이스를 실행하는 컴퓨터에 Hermes를 설치하고 로그인합니다. 예로 [SSH 호스트](/orca-docs-ko/docs/ssh/)에서 Orca의 관리형 서버를 실행하는 경우나 [원격 Orca 서버](/orca-docs-ko/docs/remote-servers/)를 사용하는 경우가 있습니다. Hermes 채팅은 관리형 Orca 서버가 없는 직접 SSH 워크스페이스에서 사용할 수 없습니다.

## [알려진 제한 사항](/orca-docs-ko/docs/agents/hermes/#known-limits)`Copy Anchor Link`(앵커 링크 복사)

-   Hermes은 ACP를 통해 질문 도구를 제공하지 않으므로 `Chat`(채팅)에서 객관식 질문을 할 수 없습니다.
-   `delegate_task` 하위 에이전트는 백그라운드에서 실행되고 이후 턴에 결과를 보고합니다. `Chat`(채팅)에는 하위 에이전트 카드가 아니라 호출만 표시됩니다.
-   `Session History`(세션 기록)에는 아직 Hermes 0.23 세션이 표시되지 않으므로 닫은 Hermes 채팅을 그곳에서 다시 열 수 없습니다.
