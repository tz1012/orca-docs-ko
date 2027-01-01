---
title: "Bots 빠른 시작"
sourceUrl: https://orca.dev/docs/bots
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

봇을 만들고 작업과 일정을 지정한 뒤, 요청할 수 있는 사람을 결정합니다.

봇은 채팅, Slack, Linear, GitHub 또는 일정에서 작업을 받습니다. 사용자의 컴퓨터에서 사용자의 Claude Code, Codex 또는 다른 지원 에이전트로 작업하고 요청한 곳에 결과를 보고합니다. 결정이 필요하면 Orca에서 사용자를 기다립니다.

이 페이지에서는 봇이 없는 상태에서 첫 작업과 일정이 있고 팀원이 접근할 수 있는 봇을 만드는 과정을 안내합니다. 아이디어는 [사용 사례](/orca-docs-ko/docs/bots/use-cases/)를 참조합니다.

각 봇에는 이름, 목적, 메모리, 자동화가 있으며 한 컴퓨터의 폴더에 저장됩니다.

## [시작하기 전에](/orca-docs-ko/docs/bots/#before-you-start)`Copy Anchor Link`(앵커 링크 복사)

-   컴퓨터에 최신 버전 Orca이 있어야 합니다.
-   해당 컴퓨터에 Claude Code, Codex 또는 다른 지원 에이전트가 설치되고 로그인되어 있어야 합니다. 봇이 이 에이전트에서 실행되므로 작업량은 해당 요금제에 포함됩니다.
-   Slack, GitHub 또는 Linear에서 봇에 접근하려면 Orca에 로그인합니다. 채팅, 일정, Google은 로그인 없이 작동합니다.

## [봇 만들기](/orca-docs-ko/docs/bots/#create-a-bot)`Copy Anchor Link`(앵커 링크 복사)

1.  사이드바의 **`Bots`(봇)** 섹션에서 **`+`**(**`New bot, group chat or folder`(새 봇, 그룹 채팅 또는 폴더)**)를 선택한 다음 **`New bot`(새 봇)**을 선택합니다. 24개 템플릿 중 하나로 시작하려면 **`Browse templates`(템플릿 찾아보기)**를 선택합니다.
2.  이름과 사진을 지정합니다.
3.  *`Who it is and what it does`(봇의 역할 및 작업)* 상자에 봇의 역할을 한 문장으로 설명합니다. 이는 선택 사항이며 첫 채팅에서 알려줄 수도 있습니다.
4.  실행 위치를 나타내는 행에서 컴퓨터, 에이전트, 모델 및 추론 옵션을 확인합니다. 다른 항목을 선택하려면 **`Change`(변경)**를 선택합니다. 봇은 선택한 컴퓨터에서 계속 실행됩니다.
5.  **`Create`(만들기)**를 선택합니다. 이 버튼을 선택하면 봇이 만들어집니다.

## [폴더에서 봇 구성](/orca-docs-ko/docs/bots/#organize-bots-in-folders)`Copy Anchor Link`(앵커 링크 복사)

사이드바의 **`Bots`(봇)** 섹션에서 **`+`**를 선택한 다음 **`New folder`(새 폴더)**를 선택합니다. 폴더의 **`…`** 메뉴에서 봇이나 그룹 채팅을 추가하거나, 항목을 마우스 오른쪽 버튼으로 클릭하고 **`Move to folder`(폴더로 이동)**를 선택합니다. 행을 폴더 사이로 끌어 놓습니다. 수동 정렬을 사용하는 경우 같은 정렬 범위 내의 다른 봇이나 폴더 앞뒤에도 놓을 수 있습니다. 폴더 메뉴에서는 아이콘 변경, 이름 변경, 이동 또는 삭제를 할 수 있습니다. 폴더를 삭제해도 그 안의 봇과 대화는 유지됩니다. 접힌 폴더에는 사용자의 확인이 필요한 항목 수가 표시되며, 사이드바 검색에서도 그 내용을 찾을 수 있습니다. 폴더는 이 컴퓨터에 저장됩니다.

폴더 안에 봇을 바로 만들려면 폴더의 **`…`(더 보기)** 메뉴를 사용합니다. 봇, 그룹 채팅 또는 폴더 메뉴에서 **`Pin`(고정)**을 선택하면 사이드바 상단에 유지되며, 고정된 항목을 끌어 순서를 변경할 수 있습니다. 고정 섹션에서 제거하려면 **`Unpin`(고정 해제)**을 선택합니다.

사이드바 항목의 배지에는 사용자 응답이 필요한 요청 수가 표시됩니다. 폴더를 펼치지 않고 요청을 검토하려면 폴더에 표시된 숫자를 선택합니다. 요청을 찾는 다른 방법은 [알림 및 받은 편지함](/orca-docs-ko/docs/notifications/)을 참조합니다.

## [실행 설정 변경](/orca-docs-ko/docs/bots/#change-its-launch-settings)`Copy Anchor Link`(앵커 링크 복사)

봇의 **`Home Chat`(홈 채팅)**에서 에이전트 선택기를 사용해 에이전트를 변경합니다. 확인하면 대화가 새 에이전트로 계속되고 이 선택이 자동화와 새 채팅의 기본값이 됩니다. 대화, 메모리, 스킬, 도구, 항목은 계속 사용할 수 있으며 기존의 다른 채팅은 원래 에이전트를 유지합니다. 휴대전화에서도 `Home Chat`(홈 채팅) 에이전트를 전환할 수 있습니다. [Mobile companion](/orca-docs-ko/docs/mobile/)을 참조합니다.

`Bots`(봇)가 보이지 않나요?

`Bots`(봇)는 기본적으로 켜져 있습니다. 사이드바에 **`Bots`(봇)** 섹션이 없다면 **`Settings → Bots → Enable bots`(설정 → 봇 → 봇 활성화)**를 켭니다. `Bots`(봇)를 끄면 숨겨지고 새 메시지와 자동화 실행이 중지되지만 폴더, 메모리, 채팅은 그대로 유지됩니다.

## [첫 작업 주기](/orca-docs-ko/docs/bots/#give-it-a-first-job)`Copy Anchor Link`(앵커 링크 복사)

처음부터 만든 봇은 인사한 뒤 첫 작업을 묻습니다. 다음과 같은 실제 작업 하나로 답합니다.

-   "매일 아침 acme/web의 변경 사항과 검토가 필요한 항목을 요약합니다."
-   "풀 리퀘스트에서 CI가 실패하면 간헐적 실패인지 실제 실패인지 알려 줍니다."

봇은 작업에 필요한 항목을 확인하고 작은 부분 하나를 즉시 수행해 결과를 보여 줍니다. 그런 다음 자신의 목적을 기록해 이후 채팅이 같은 출발점에서 시작되게 합니다. 학습한 내용은 메모리에 보관하므로 매번 설명을 반복하지 않고 작업마다 새 채팅을 시작할 수 있습니다.

기본적으로 봇은 코드 작업을 워커에 맡깁니다. 워커는 자체 새 작업공간(Git 작업 트리)에서 실행되는 Claude Code 또는 Codex 세션이므로 해당 변경 사항이 사용자의 체크아웃에 영향을 주지 않습니다. 워커는 사이드바의 봇 아래에 표시되며 생성한 풀 리퀘스트는 봇으로 전달됩니다.

해당 컴퓨터의 봇이 코드 작업을 직접 수행하도록 하려면 **`Settings → Bots`(설정 → 봇)**에서 **`Use worker agents`(워커 에이전트 사용)**를 끕니다. 작업과 질문을 **`Needs you`(사용자 확인 필요)** 및 **`In progress`(진행 중)**에 나열하지 않고 채팅에 유지하려면 **`Track tasks and questions`(작업 및 질문 추적)**를 끕니다. 개별 봇 설정에서도 두 옵션을 변경할 수 있으며 휴대폰에서도 가능합니다. 봇 자체의 설정이 해당 컴퓨터의 기본값보다 우선합니다.

템플릿에는 목적이 지정되어 있으며 일부 템플릿에는 기능과 일정도 포함됩니다. 일정은 처음에는 꺼져 있습니다. 저장소 또는 채널을 선택하면 봇의 첫 채팅에서 자동화와 커넥터를 설정합니다.

## [봇과 대화하기](/orca-docs-ko/docs/bots/#talk-to-it)`Copy Anchor Link`(앵커 링크 복사)

사이드바에서 봇을 선택해 채팅을 열고 무엇이든 요청합니다. 다른 에이전트의 채팅에서 `@`을 입력해 봇을 멘션합니다. 그러면 해당 에이전트가 봇에 대해 알아보고 메시지를 보내는 방법을 알게 되지만 봇이 시작되지는 않습니다. 에이전트에게 봇에 메시지를 보내 달라고 요청하거나 봇의 자체 채팅에 입력합니다.

기본적으로 Orca에서 작업 중인 봇에 보내는 후속 메시지는 현재 대화 차례에 합류합니다. 봇이 끝날 때까지 기다리려면 **`Settings → Bots`(설정 → 봇)**에서 **`Queue follow-ups while a bot works`(봇 작업 중 후속 메시지 대기열에 추가)**를 켭니다. 이 설정은 그룹 방에서 작업 중인 봇에 답하는 게시물에도 적용되며 [Chat UI 후속 메시지 설정](/orca-docs-ko/docs/agents/native-chat/)과 별개입니다.

macOS와 Linux에서는 지원되는 로컬 봇 채팅이 Orca 재시작이나 업데이트 중에도 계속 실행되고 도구를 유지할 수 있습니다. Orca이 다시 시작되는 동안 실행한 도구 호출은 재시도가 필요할 수 있습니다. 이 기능은 에이전트와 백그라운드 서비스에 따라 달라지며 Windows 또는 원격 호스트의 채팅은 앱과 함께 종료됩니다.

봇이 결정, 로그인 또는 승인을 위해 사용자를 필요로 하면 이를 알리고 사용자가 답할 때까지 봇의 **`Home`(홈)**에 있는 **`Needs you`(사용자 확인 필요)** 아래에서 요청이 기다립니다. 제안된 답변을 선택하거나 직접 답합니다. CI, 검토, 배포처럼 다른 항목을 기다리는 작업은 이유와 함께 **`Waiting`(대기 중)**으로 표시될 수 있습니다.

`Items`(항목) 패널에서 **`Needs you`(응답 필요)** 항목 위에 마우스를 올려 해당 카드에서 답하거나, 다른 항목 위에 마우스를 올려 설명을 미리 봅니다. 항목을 찾으려면 검색 컨트롤을 사용하거나 패널에 포커스가 있는 상태에서 macOS는 `Cmd+F`, Windows와 Linux는 `Ctrl+F`를 누릅니다.

[![봇 채팅 옆의 `Home`(홈) 패널입니다. `Home`(홈)에는 `Needs you`(사용자 확인 필요) 아래 항목 한 개, 진행 중 세 개, 계획됨 두 개, 종료됨 두 개와 자동화 두 개가 표시됩니다. 자동화는 새 Linear 버그 분류와 평일 오전 9시 버그 요약입니다.](/orca-docs-ko/assets/mirror/b7304842005d52d6ce1a74e862ccdb874b157abb3d43868033e8c2d2b8aee278.webp)](/orca-docs-ko/assets/mirror/b7304842005d52d6ce1a74e862ccdb874b157abb3d43868033e8c2d2b8aee278.webp "Open full size")

간소화된 봇의 `Home`(홈)은 사용자 확인 필요 항목, 작업 중 항목, 자동화 순으로 보여 줍니다. 데모 데이터입니다.[`Full size`(전체 크기)](/orca-docs-ko/assets/mirror/b7304842005d52d6ce1a74e862ccdb874b157abb3d43868033e8c2d2b8aee278.webp)

## [`Home Chat`(홈 채팅) 또는 별도 채팅?](/orca-docs-ko/docs/bots/#home-chat-or-a-separate-chat)`Copy Anchor Link`(앵커 링크 복사)

간단한 요청, 전반적인 진행 상황 확인 및 자동화 설정에는 **`Home Chat`(홈 채팅)**을 사용합니다. 진행 중인 각 기능 개발이나 여러 단계로 구성된 프로젝트마다 **별도 채팅**을 시작합니다. 별도 채팅에는 봇의 메모리, 페르소나 및 스킬이 공유되며 각 컨텍스트 창이 하나의 작업에 집중할 수 있어 불필요한 컨텍스트와 작업 도중 컨텍스트가 압축될 위험이 줄어듭니다.

## [항목 재할당](/orca-docs-ko/docs/bots/#reassign-an-item)`Copy Anchor Link`(앵커 링크 복사)

열린 항목에서 **`Assignee`(담당자)**를 사용해 자신이나 같은 호스트의 다른 봇에 할당합니다. 항목의 링크, 댓글, 상태는 유지됩니다. 봇에 재할당하면 인계와 함께 봇이 깨어나지만 자신에게 할당하면 봇이 깨어나지 않습니다.

## [그룹에서 함께 작업](/orca-docs-ko/docs/bots/#work-together-in-a-group)`Copy Anchor Link`(앵커 링크 복사)

봇 그룹에는 이 컴퓨터와 페어링된 컴퓨터의 봇을 포함할 수 있습니다. 최소 한 봇은 그룹을 호스팅하는 컴퓨터에 있어야 하며 구성원 이름은 서로 달라야 합니다. 그룹에서 원격 봇을 멘션하면 해당 컴퓨터로 질문을 보내고 답변은 게시물 아래에 표시됩니다. 호스팅 컴퓨터의 Orca 창에서 게시합니다. 휴대전화와 페어링된 창은 그룹을 읽을 수 있지만 원격 구성원이 있는 그룹에는 게시할 수 없습니다. 게시물의 이미지는 원격 구성원에게 전달되지 않으며 방을 중지해도 원격 봇의 작업은 중지되지 않습니다. 봇을 추가하기 전에 Orca이 요청하면 페어링된 컴퓨터를 업데이트합니다. [Remote Orca Server](/orca-docs-ko/docs/remote-servers/)를 참조합니다.

그룹 방에서 만든 자동화는 해당 방에서 실행할 수 있습니다. 실행 중인 구성원은 방의 다른 구성원을 멘션할 수 있으며, 그 구성원이 방을 나가면 실행이 거부됩니다. [예약 자동화](/orca-docs-ko/docs/cli/automations/)를 참조합니다.

## [일정에 추가](/orca-docs-ko/docs/bots/#put-it-on-a-schedule)`Copy Anchor Link`(앵커 링크 복사)

채팅에서 봇에 일정에 따라(예: "평일마다 9시") 또는 특정 일이 발생할 때(예: "acme/web에서 풀 리퀘스트가 열릴 때") 작업하도록 요청합니다. 봇이 자동화를 설정하고 실행 위치와 결과가 전달될 곳을 알려 줍니다. 자동화는 봇 패널에 표시되며 일시 중지하거나 재개할 수 있습니다.

일정은 매시간, 매일, 평일, 매주, cron 또는 RRULE로 지정할 수 있습니다. 봇을 시작할 수 있는 이벤트는 추가한 커넥터에 따라 달라집니다. [커넥터](/orca-docs-ko/docs/bots/connectors/)와 [예약 자동화](/orca-docs-ko/docs/cli/automations/)를 참조합니다.

[![작업이 봇에 전달되는 네 가지 방법입니다. #eng의 Slack 멘션, bot:scout 레이블이 있는 Linear 이슈, GitHub의 CI 실패, 평일 오전 9시 일정입니다.](/orca-docs-ko/assets/mirror/19c8081c9388db9b2a3374d61cd27dc3ac33a734547e456f43d5977383f824ee.webp)](/orca-docs-ko/assets/mirror/19c8081c9388db9b2a3374d61cd27dc3ac33a734547e456f43d5977383f824ee.webp "Open full size")

작업은 Slack, Linear, GitHub 또는 일정에서 시작할 수 있습니다. 데모 데이터입니다.[`Full size`(전체 크기)](/orca-docs-ko/assets/mirror/19c8081c9388db9b2a3374d61cd27dc3ac33a734547e456f43d5977383f824ee.webp)

컴퓨터가 켜져 있어야 합니다

봇은 해당 컴퓨터가 활성 상태이고 온라인일 때 작동합니다. Orca의 **`Keep computer awake`(컴퓨터 절전 방지)** 설정은 에이전트가 작업하는 동안 유휴 절전을 방지합니다. Mac에서는 덮개를 닫으면 여전히 절전 상태가 됩니다. 요청 대기 시간은 [커넥터에 따라 다릅니다](/orca-docs-ko/docs/bots/connectors/#how-a-request-reaches-your-computer). 봇에 계속 연결할 수 있도록 [Orca와 페어링한 서버](/orca-docs-ko/docs/remote-servers/)에서 실행하고 해당 서버를 활성 상태로 유지합니다.

## [직접 개입](/orca-docs-ko/docs/bots/#step-in)`Copy Anchor Link`(앵커 링크 복사)

봇의 작업은 Orca에 유지되므로 언제든 이어서 진행할 수 있습니다.

-   **워커의 작업 공간:** 사이드바의 봇 아래에서 워커를 선택합니다. 워커가 중단한 편집기, 터미널, 브라우저가 있는 작업 트리를 엽니다.
-   **Slack, GitHub 또는 Linear의 대화:** 봇 아래에 자체 채팅이 있습니다. Slack에서는 스레드의 **`Open this thread in Orca`(이 앱에서 스레드 열기)** 링크를 찾습니다. Linear에서는 이슈의 봇 에이전트 세션을 열고 **`Open in Orca`(앱에서 열기)**를 선택합니다.
-   **풀 리퀘스트:** 다른 풀 리퀘스트처럼 검토합니다. 사용자의 체크아웃이 아니라 워커 브랜치에서 생성됩니다.

## [작업에서 시작하기](/orca-docs-ko/docs/bots/#start-from-a-task)`Copy Anchor Link`(앵커 링크 복사)

**`Tasks`(작업)**에서 GitHub 이슈, 풀 리퀘스트 또는 프로젝트 행이나 GitLab, Linear 또는 Jira 작업의 **`Start`(시작)** 옆 메뉴를 열어 **`Send to bot…`(봇에 보내기…)**을 선택합니다. 사용 가능한 봇을 선택하고 수행할 작업을 선택적으로 추가합니다. Orca는 작업 링크와 메모를 포함한 새 봇 채팅을 엽니다. 휴대폰에서도 봇에 작업을 보낼 수 있습니다. 일시 중지된 봇이나 오프라인 호스트의 봇은 작업을 받을 수 없습니다.

봇이 Slack, Telegram, Feishu / Lark 또는 iMessage로 보낸 파일과 이미지는 해당 서비스에서 수락한 후 봇의 Orca 채팅에 표시됩니다.

## [Slack, GitHub 및 Linear에서 접근](/orca-docs-ko/docs/bots/#reach-it-from-slack-github-and-linear)`Copy Anchor Link`(앵커 링크 복사)

봇의 **`Connectors`(커넥터)** 탭에서 커넥터를 추가합니다. 그러면 사용자는 기존 작업 공간에서 봇에 요청합니다.

-   **Slack:** 채널의 `@scout` 또는 직접 메시지를 사용합니다. 각 봇은 독립된 Slack 앱입니다.
-   **GitHub:** 봇의 **`How to ask`(요청 방법)** 줄에 표시된 대로 이슈 또는 풀 리퀘스트에서 멘션합니다.
-   **Linear:** 이슈에서 `@Orca scout`을 사용하거나(Linear 멘션은 Orca 앱을 통해 전달됨) `bot:scout` 레이블을 사용합니다.

봇과의 다이렉트 메시지에서 `!new`를 보내 대화를 새로 시작합니다. `/clear`가 Orca에서 수행하는 것처럼 봇은 지금까지의 대화를 잊고 메모리는 유지합니다. 채팅을 유지하면서 대화가 길어졌을 때 봇에 요약을 요청하려면 `!compact`를 보냅니다. 앱에서 스레드를 지원하는 경우 스레드도 각각 별도의 채팅입니다.

Slack에는 작업 공간마다 일회성 App Configuration Token이 필요합니다. 작업 공간 관리자가 봇 앱을 승인해야 할 수도 있습니다. [커넥터](/orca-docs-ko/docs/bots/connectors/#slack)에서 설정 과정을 안내합니다.

## [요청할 수 있는 사람 결정](/orca-docs-ko/docs/bots/#decide-who-can-ask)`Copy Anchor Link`(앵커 링크 복사)

기본적으로 사용자만 봇에 요청할 수 있습니다. 팀원이 Slack, Linear 또는 GitHub에서 요청하게 하려면 **`Who can ask`(요청할 수 있는 사람)** 아래에 추가합니다. 요청은 사용자의 컴퓨터에서 사용자 액세스 권한으로 실행되므로 키보드를 맡길 만큼 신뢰하는 사람만 추가합니다. 목록에 없는 사람이 요청하면 Orca은 보통 사용자에게 요청하라는 안내를 Slack에서는 비공개로, GitHub와 Linear에서는 공개로 답합니다. 사용자가 Orca에서 결정합니다.

사람을 추가하기 전에 [보안](/orca-docs-ko/docs/bots/security/)을 읽습니다. 에이전트가 지원한다면 봇을 **`Ask for approval`(승인 요청)**로 전환하는 것도 고려합니다. [권한](/orca-docs-ko/docs/bots/security/#permissions)을 참조합니다.

## [요청하지 않아도 실행되는 작업](/orca-docs-ko/docs/bots/#what-runs-without-you-asking)`Copy Anchor Link`(앵커 링크 복사)

사용자의 요청과 자동화 외에도 봇은 자체적으로 두 가지 작은 작업을 수행합니다. 둘 다 사용자 에이전트의 요금제를 사용합니다.

-   **`Look around`(둘러보기):** 하루에 몇 번 Claude Code 또는 Codex의 봇이 Slack, Linear, GitHub, 프로젝트에서 사용자를 기다리는 항목을 읽고 **`Suggestions`(제안)** 아래에 다음 단계를 나열합니다. 읽기 전용이므로 게시하거나 파일을 변경할 수 없습니다. 기본적으로 평일 오전 8시부터 오후 8시까지 4시간마다 예약되며 봇 컴퓨터에서 Orca이 실행되는 동안 작동합니다. 봇 설정의 **`Look around`(둘러보기)**에서 빈도를 바꾸거나 끕니다.
-   **`Memory upkeep`(메모리 관리):** 기본적으로 새 채팅이 있었던 날에는 Claude Code 또는 Codex의 봇이 일시 중지되거나 작업 중이지 않을 때 오전 3시 이후에 메모리를 정리합니다. 컴퓨터가 절전되어 놓친 실행은 깨어난 뒤 따라잡을 수 있습니다. 변경 사항을 검토하고 사용할 수 있을 때 **`Undo`(실행 취소)**로 `MEMORY.md`을 복원할 수 있습니다. 봇 설정의 **`Memory upkeep`(메모리 관리)**에서 주 1회로 바꾸거나 끕니다.

## [기존 봇 가져오기](/orca-docs-ko/docs/bots/#bring-over-a-bot-you-already-have)`Copy Anchor Link`(앵커 링크 복사)

다른 봇 앱에서 봇을 실행 중이라면 **`Bots`(봇)** 섹션에서 **`+`(추가)**를 선택한 다음 **`New bot`(새 봇)** → **`Import from another app…`(다른 앱에서 가져오기…)**를 선택합니다. 새 봇은 이전 봇을 읽고 계획을 보여 준 뒤 자체 설정합니다. 가져오기에서는 키와 로그인 파일을 건너뛰며 각 서비스는 Orca에서 다시 연결합니다. [봇 가져오기](/orca-docs-ko/docs/bots/import/)를 참조합니다.

## [다음 단계](/orca-docs-ko/docs/bots/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [사용 사례](/orca-docs-ko/docs/bots/use-cases/): 봇에게 맡길 수 있는 아홉 가지 작업을 단계별로 안내합니다.
-   [커넥터](/orca-docs-ko/docs/bots/connectors/): Slack, GitHub 및 Linear에서 봇을 이용하고 Google에서 작업하도록 합니다.
-   [봇 가져오기](/orca-docs-ko/docs/bots/import/): 다른 앱의 기존 봇을 가져옵니다.
-   [보안](/orca-docs-ko/docs/bots/security/): 봇의 접근 범위, 요청할 수 있는 사람, 데이터가 저장되는 위치를 설명합니다.
-   [오케스트레이션](/orca-docs-ko/docs/cli/orchestration/): 여러 저장소의 감독되는 워커를 조율합니다.
