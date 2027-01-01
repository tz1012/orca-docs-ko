---
title: "봇 커넥터"
sourceUrl: https://orca.dev/docs/bots/connectors
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Telegram, Slack, Discord, GitHub, Linear에서 봇을 호출하고 자동화를 시작하며, Google 계정에서 봇이 작업하도록 할 수 있습니다.

커넥터는 세 가지 역할을 합니다. Telegram, Feishu/Lark, iMessage, Slack, Discord, GitHub 및 Linear에서 사람들이 봇에게 요청할 수 있게 하고, 해당 서비스에서 이벤트가 발생하거나 웹훅이 호출될 때 자동화를 시작하며, Google 같은 다른 앱에서 봇이 작업할 수 있게 합니다.

커넥터를 추가하려면 봇의 **`Connectors`(커넥터)** 탭을 열고 **`Add a connector`(커넥터 추가)**를 선택합니다. 이미 커넥터가 있으면 **`Add`(추가)**를 선택한 뒤 서비스를 고릅니다. Slack, Discord, GitHub, Linear 카드에는 해당 봇을 호출하는 정확한 방법을 보여 주는 **`How to ask`(요청 방법)** 줄이 있습니다.

봇에게 커넥터 연결을 요청할 수도 있습니다. 그러면 채팅에 **`Connect`(연결)** 카드가 표시되며, 사용자가 절차를 끝내기 전에는 아무 것도 연결되지 않습니다.

## [한눈에](/orca-docs-ko/docs/bots/connectors/#at-a-glance)`Copy Anchor Link`(앵커 링크 복사)

| 커넥터 | 사람들이 봇에게 요청하는 방법 | 봇이 사용하는 신원 | 경유 위치 |
| --- | --- | --- | --- |
| Telegram | 봇에게 직접 메시지를 보내거나 그룹에서 멘션합니다 | 자체 Telegram 봇 신원을 사용합니다 | 사용자의 컴퓨터 또는 페어링된 호스트 |
| Feishu/Lark | 직접 메시지를 보내거나 그룹에서 봇을 멘션합니다 | Feishu 또는 Lark 앱을 통해 봇 신원을 사용합니다 | 사용자의 컴퓨터 또는 페어링된 호스트 |
| iMessage | Mac의 Messages를 통해 봇에게 메시지를 보냅니다 | 사용자의 Messages 주소 또는 별도의 봇 주소 | 봇을 실행하는 Mac |
| Slack | 채널에서 `@bot-name`을 멘션하거나 직접 메시지를 보냅니다 | 자체 Slack 앱(`@bot-name`)의 봇 신원을 사용합니다 | Orca Cloud |
| Discord | 채널에서 `@Orca` 또는 `@Orca <handle>`을 멘션하거나 직접 메시지를 보냅니다 | Orca 앱을 통해 자체 이름과 사진으로 답합니다 | Orca Cloud |
| GitHub | **`How to ask`(요청 방법)** 행에 표시된 대로 이슈나 풀 리퀘스트에서 봇을 멘션합니다 | 요청받은 곳의 답변에는 Orca 앱 신원을 사용하고, 그 밖의 GitHub 작업에는 사용자 신원을 사용하며 사용자의 Git 로그인으로 푸시합니다 | Orca Cloud |
| Linear | 이슈에서 `@Orca <handle>`을 멘션하거나 `bot:<handle>` 레이블을 추가합니다 | 요청받은 곳의 답변에는 Orca 앱 신원을 사용하고, 그 밖의 Linear 작업에는 사용자 신원을 사용합니다 | Orca Cloud |
| Google | 요청을 받는 장소는 아니며, 새 메일이나 예정된 일정으로 자동화를 시작할 수 있습니다 | Gmail, Calendar, Drive, Docs 및 Sheets에서 사용자 신원을 사용합니다 | 사용자의 컴퓨터에서 Google로 직접 연결 |
| Webhooks | 도구나 스크립트에서 봇 URL을 호출합니다 | 자동화를 시작하며 자체 신원은 없습니다 | Orca Cloud |

`<handle>`는 봇의 짧은 이름이며 **`How to ask`(요청 방법)** 줄에 표시됩니다.

먼저 Orca에 로그인하세요.

Slack, Discord, GitHub, Linear 및 웹훅은 Orca Cloud를 통해 연결되므로 추가하기 전에 `Sign in to Orca`(해당 항목에 로그인)가 필요합니다. 로그아웃하면 봇은 채팅과 일정을 유지하며 다시 로그인할 때까지 이벤트가 일시 중지됩니다. Google는 Orca Cloud를 통하지 않고 컴퓨터에서 Google에 직접 연결됩니다. [Google](/orca-docs-ko/docs/bots/connectors/#google)를 참조하세요.

## [봇이 사용하는 ID](/orca-docs-ko/docs/bots/connectors/#who-the-bot-acts-as)`Copy Anchor Link`(앵커 링크 복사)

봇은 항상 자신의 컴퓨터에서 그곳의 사용자 파일, 명령, 계정을 사용해 작업합니다. 여기에 더해 커넥터별로 다음 ID를 사용합니다.

-   **Slack:** 봇은 자체 Slack 앱을 통해 자신의 이름으로 게시하고 반응합니다.
-   **Discord:** 봇은 Orca 앱을 통해 자신의 이름과 사진으로 답합니다.
-   **GitHub 및 Linear:** 요청받은 이슈, 풀 리퀘스트, 스레드에 남기는 봇의 답변과 리뷰는 Orca 앱 명의로 게시됩니다. 다른 곳에 댓글을 달거나 이슈에 레이블을 지정·할당·검토·이동하는 등의 작업은 사용자 계정을 사용합니다.
-   **Google:** 봇은 Gmail, Calendar, Drive, Docs, Sheets에서 사용자 본인으로 작업합니다.

Orca가 사용자가 아닌 다른 사람이 작업을 요청했음을 확인할 수 있으면, 봇이 Orca를 통해 작성하는 새 Linear 댓글, Gmail 초안, 설명이 있는 새 Calendar 일정, Docs 댓글에 “asked by Maya via Scout” 같은 문구를 추가합니다. 누군가 먼저 편집하지 않으면 이 문구는 초안을 보낼 때도 유지됩니다. Orca는 봇이 만든 Drive 파일·폴더·Docs의 설명과 Drive 공유 메일에도 요청자를 기록합니다. Orca가 요청자를 확인할 수 없으면 아무 문구도 추가하지 않습니다. Orca는 이슈 변경 같은 편집 작업에는 이 문구를 추가하지 않습니다. 봇이 접근할 수 있는 범위를 확인하거나 변경하려면 [보안](/orca-docs-ko/docs/bots/security/)을 참조하세요.

## [요청이 컴퓨터에 도달하는 방법](/orca-docs-ko/docs/bots/connectors/#how-a-request-reaches-your-computer)`Copy Anchor Link`(앵커 링크 복사)

클라우드 커넥터의 경우 컴퓨터가 Orca Cloud에 외부 연결해 새 요청을 가져오므로 외부에서 들어오는 연결은 필요하지 않습니다. 컴퓨터가 절전 상태이거나 오프라인인 경우 사용자가 보낸 GitHub 또는 Linear 요청은 최대 하루, Slack 또는 Discord 요청은 짧은 시간 동안 대기합니다. 봇은 요청을 받은 스레드, 풀 리퀘스트 또는 이슈에 답변합니다.

## [Telegram](/orca-docs-ko/docs/bots/connectors/#telegram)`Copy Anchor Link`(앵커 링크 복사)

`Connectors → Add → Telegram`(커넥터 → 추가 → Telegram)을 엽니다. QR 코드를 스캔하거나 `Open in Telegram`(Telegram에서 열기)을 선택한 다음 Telegram에서 봇을 생성합니다. 기존 봇을 연결하려면 `Use a BotFather token instead`(대신 BotFather 토큰 사용)를 선택할 수도 있습니다. 기존 봇이 이미 웹후크를 사용 중이면 Orca가 연결을 해제하기 전에 확인합니다. Telegram은 사용자의 컴퓨터 또는 페어링된 호스트에서 연결되며, Orca에서 로그아웃한 상태에서도 토큰을 사용할 수 있습니다.

봇에 직접 메시지를 보내거나 그룹에 추가하고 멘션합니다. 그룹에서는 같은 메시지 스레드의 답글로 대화가 이어집니다. 포럼의 토픽에서는 봇을 멘션해 해당 토픽에서 대화를 시작합니다. 기본적으로 봇의 Telegram 소유자만 질문하거나 작업을 승인할 수 있습니다. 커넥터의 **`Who can ask`(질문할 수 있는 사람)**에서 봇에 메시지를 보낸 사용자를 추가합니다. 추가한 사용자도 프롬프트에 응답하고 작업을 승인하며 턴을 중지할 수 있습니다.

그룹에서 봇은 멘션을 받지 않으면 응답하지 않습니다. 다른 메시지에도 반응하게 하려면 "Support Desk에 누군가 게시하면 버그인지 확인해 줘"와 같은 자동화를 요청합니다. 사용자와 봇이 함께 참여하는 그룹의 새 메시지로 자동화가 시작되며 해당 메시지에 답장합니다. 규칙에 특정 사람을 지정하지 않으면 그룹의 누구나 자동화를 시작할 수 있습니다. 토픽이 있는 그룹에서는 General 토픽 또는 사용자가 별도로 지정한 토픽 하나의 메시지를 수신합니다. 조건에 맞는 메시지마다 에이전트 플랜에서 실행이 한 번 발생하므로 그룹 이름을 지정하고 메시지가 많은 그룹에서는 수신할 단어나 사람도 지정합니다. 컴퓨터가 켜져 있어야 하며, 꺼져 있었다면 최근 30분의 메시지만 집계합니다.

새로 연결하는 Telegram에서 비공개 채팅의 토픽을 활성화해 대화를 분리할 수 있습니다. Orca v1.4.313 이전에 봇을 연결했다면 봇 소유자가 토픽을 켠 경우를 제외하고 메시지는 하나의 채팅에 유지됩니다. 동일한 Telegram 봇을 다시 연결해도 먼저 Orca에서 제거하지 않는 한 이 설정은 그대로 유지됩니다. 토픽을 켜거나 끄는 방법은 [Telegram 가이드](https://github.com/stablyai/orca/blob/main/docs/connectors/telegram.md#using-your-bot-in-telegram)를 참조합니다. 봇은 Telegram, Feishu/Lark 및 iMessage로 답변할 때 워크스페이스의 이미지와 파일을 첨부할 수 있으며, 각 서비스의 크기 제한과 권한이 적용됩니다.

그룹 개인정보 보호가 아직 켜져 있으면 `@BotFather`에서 `/setprivacy`를 사용해 끄거나 봇을 그룹 관리자로 지정합니다. 개인정보 보호를 끄기 전에 봇이 참여했던 그룹에서는 봇을 제거했다가 다시 추가한 뒤 커넥터 카드에서 **`Check`(확인)**를 선택합니다. 다른 앱이 같은 봇을 폴링하고 있다면 해당 앱을 중지하고 **`Retry`(재시도)**를 선택합니다.

## [Feishu 및 Lark](/orca-docs-ko/docs/bots/connectors/#feishu-and-lark)`Copy Anchor Link`(앵커 링크 복사)

**`Connectors → Add → Feishu / Lark`(커넥터 → 추가 → Feishu / Lark)**를 열고 서비스를 선택한 뒤 설정 절차를 따릅니다. 제공되는 경우 QR 코드를 스캔하거나 앱을 수동으로 설정할 수 있습니다. 조직에서 관리자가 앱을 활성화해야 할 수도 있습니다.

봇에 다이렉트 메시지를 보내거나 그룹에서 멘션합니다. 커넥터의 **`Who can ask`(요청할 수 있는 사람)**에서 개인이나 그룹에 액세스를 허용합니다. 그룹에서 어시스턴트는 답변하는 메시지를 인용하며, 답변을 인용해 대화를 계속합니다. 작업이 20초 이상 걸리면 **`Stop`(중지)**이 있는 카드가 나타납니다. 그전에는 질문을 인용하고 `stop`(중지)이라고 답장합니다. 스레드 또는 주제 그룹에서는 해당 스레드에 답변합니다. 허용된 그룹에서는 봇을 멘션해 요청합니다. 조직의 승인에 따라 후속 요청마다 다시 멘션해야 할 수 있습니다. 다이렉트 메시지에서는 각 주제가 별도의 대화이며 해당 주제에서 답변합니다.

그룹에서 봇은 멘션을 받지 않으면 응답하지 않습니다. 다른 메시지에도 반응하게 하려면 "Support Desk에 누군가 게시하면 버그인지 확인해 줘"와 같은 자동화를 요청합니다. 사용자와 봇이 함께 참여하는 그룹에서 사람들이 새 메시지를 보내면 시작되고 해당 메시지의 스레드에서 답변합니다. 조건에 맞는 메시지마다 에이전트 플랜에서 실행이 한 번 발생하므로 그룹 이름을 지정하고 메시지가 많은 그룹에서는 수신할 단어나 사람도 지정합니다. `im:message.group_msg` 권한이 필요하며 컴퓨터가 켜져 있어야 합니다.

## [iMessage](/orca-docs-ko/docs/bots/connectors/#imessage)`Copy Anchor Link`(앵커 링크 복사)

Mac에서 **`Connectors → Add → iMessage`(커넥터 → 추가 → iMessage)**를 열고 Messages 접근을 허용하는 절차를 따릅니다. 자신에게 메시지를 보내거나 다른 Mac 또는 Mac 사용자의 별도 봇 주소를 사용할 수 있습니다. 별도 주소를 사용하려면 설정 대화상자의 페어링 안내를 따릅니다.

## [Slack](/orca-docs-ko/docs/bots/connectors/#slack)`Copy Anchor Link`(앵커 링크 복사)

각 봇에는 자체 Slack 앱이 있으므로 사용자는 봇을 `@bot-name`로 보고 채널에서 멘션하거나 DM을 보낼 수 있습니다. 요청을 받으면 봇이 자신의 컴퓨터에서 작업을 시작합니다.

Slack 작업공간에 봇을 처음 추가하면 Orca가 Slack **`App Configuration Token`(앱 구성 토큰)**을 요청합니다. 이 토큰은 도구가 사용자를 대신해 앱을 만들 수 있도록 Slack이 발급합니다. Orca는 이 토큰을 사용해 봇마다 고유한 이름과 사진을 가진 Slack 앱을 하나씩 만듭니다.

1.  Orca에서 **`Get config token`(구성 토큰 받기)**을 선택합니다. Slack 앱 설정에서 **`Your App Configuration Tokens`(앱 구성 토큰)**을 찾아 **`Generate Token`(토큰 생성)**을 선택합니다.
2.  봇의 워크스페이스를 선택합니다.
3.  **`Refresh Token`(갱신 토큰)**을 복사하고(`xoxe-`로 시작) Orca에 붙여 넣습니다.

Orca Cloud는 Orca 계정과 해당 작업공간에 대해 토큰을 암호화해 보관하므로 그곳에서 다음 봇을 만들 때 토큰을 다시 붙여넣지 않아도 됩니다. 그런 다음 Slack에서 자신의 권한으로 봇 앱을 승인합니다. Slack에서 먼저 관리자에게 봇 승인을 요청할 수 있습니다. 관리자가 승인하면 Orca의 해당 Slack 설정으로 돌아가 Slack에서 다시 승인합니다.

연결된 Slack 스레드에서 턴이 실패하면 스레드에 **`Resume`(재개)**이 표시되어 실패한 턴을 다시 시도하고 대기 중인 작업을 계속할 수 있습니다. 페어링된 서버의 봇에서는 **`Open this thread in Orca`(해당 앱에서 이 스레드 열기)**도 사용할 수 있습니다.

언제든 작업공간의 토큰을 삭제할 수 있습니다. 이미 Slack에 추가된 봇은 그대로 유지되지만 새 봇을 추가하려면 새 토큰이 필요합니다. Slack 커넥터를 제거하면 Slack에서 새 작업을 받지 않지만 Slack의 앱 자체는 삭제되지 않습니다.

## [Discord](/orca-docs-ko/docs/bots/connectors/#discord)`Copy Anchor Link`(앵커 링크 복사)

각 봇은 Orca 앱을 통해 Discord 채널, 스레드, DM에서 자신의 이름과 사진으로 답합니다. 채널에서 `@Orca`를 멘션하거나 특정 봇을 직접 선택하려고 `@Orca <handle>`를 멘션하면, 봇이 자신의 컴퓨터에서 작업을 시작하고 스레드에 답합니다. 스레드 안의 후속 메시지는 같은 대화를 이어 갑니다. DM에서는 해당 DM 대화에 답합니다.

Discord를 설정하려면 Orca에 로그인하고 봇의 **`Connectors`(커넥터)** 탭을 연 뒤 **`Discord`(Discord)**를 선택합니다.

1.  **`Link Discord`(Discord 연결)**를 선택하고 브라우저에서 Discord에 로그인해 Orca가 봇 소유자의 Discord 계정을 확인하도록 합니다. 이 연결은 개인용이며 공유할 수 없습니다.
2.  **`Add to Discord`(Discord에 추가)**를 선택해 Orca 앱을 서버에 설치하거나, 일회용 초대 링크를 복사해 서버 관리자에게 보냅니다. 이 링크는 앱만 설치하며 누구의 계정도 연결하지 않습니다. 자신이 참여한 서버에 Orca가 이미 설치되어 있으면 해당 서버를 바로 선택합니다.

기본적으로 본인만 봇에 질문할 수 있습니다. 커넥터 카드의 **`Who can ask`(질문할 수 있는 사람)**에서 언제든 개인이나 Discord 역할을 추가합니다. 직접 또는 역할을 통해 추가된 모든 사용자도 프롬프트에 응답하고 작업을 승인하며 턴을 중지할 수 있습니다. 계정의 **`Discord`(디스코드)** 섹션에 있는 **`Settings → Bots`(설정 → 봇)**에서 서버별 및 직접 메시지용 개인 기본 봇을 선택할 수 있습니다.

Orca는 전체 및 Orca 계정별로 연결할 수 있는 Discord 서버 수를 제한하며, Orca의 일회용 초대 링크를 거치지 않고 추가된 서버에서는 자동으로 나갑니다. 지금 Orca를 더 많은 서버에 추가할 수 없다면 나중에 다시 시도하세요. 계정의 서버 한도에 도달했다면 새 서버를 추가하기 전에 Orca에서 기존 서버를 제거합니다.

Discord 커넥터를 제거하면 해당 서버의 새 작업이 중지되고 Discord 사용자와 역할이 지워집니다. 귀하의 계정에 있는 다른 봇이 해당 서버를 사용하지 않는 경우 Orca는 해당 서버의 연결을 끊습니다(다른 Orca 계정이 계속 사용하는 경우 Discord에 유지됩니다).

## [GitHub](/orca-docs-ko/docs/bots/connectors/#github)`Copy Anchor Link`(앵커 링크 복사)

1.  Orca에 로그인합니다. 그런 다음 봇의 **`Connectors`(커넥터)**에서 GitHub를 선택하고 **`Connect GitHub`(연결)**을 선택합니다. 브라우저에서 GitHub에 로그인합니다.
2.  **`Install app`(앱 설치)**을 선택하고 봇이 작업할 수 있는 저장소에 앱을 설치합니다. 조직에서는 소유자의 승인이 필요할 수 있습니다.
3.  봇의 **`Turn on`(켜기)**을 선택합니다.

다른 GitHub 계정을 연결하려면 커넥터 행 메뉴에서 `Add another GitHub account`(다른 해당 항목 계정 추가)를 선택합니다. **`Settings → Bots`(설정 → 봇)**의 계정 **`GitHub`** 섹션에서 각 연결된 계정을 관리하세요.

나중에 **`Add repositories or organizations`(저장소 또는 조직 추가)**를 사용해 봇이 작업할 수 있는 범위를 넓힐 수 있습니다. 그러면 사용자는 **`How to ask`(요청 방법)** 줄에 표시된 방식으로 이슈나 풀 리퀘스트에서 봇을 멘션합니다.

봇은 요청받은 위치에서 Orca 앱을 통해 답합니다. 그 밖의 GitHub 작업에는 봇 컴퓨터의 사용자 `gh` 로그인을 사용합니다. 봇은 사용자가 요청한 경우에만 승인, 변경 요청, 병합을 수행하도록 지시받지만 Orca가 이를 강제하지는 않습니다. [보안](/orca-docs-ko/docs/bots/security/#what-orca-enforces-and-what-the-bot-is-told)을 참조하세요.

GitHub 이벤트는 자동화를 시작할 수 있습니다.

-   새 이슈와 풀 리퀘스트, 푸시, 댓글과 리뷰, 리뷰 요청, 레이블
-   CI 실패 또는 성공, 병합 충돌, 병합, 배포, 보안 경고, 완료된 워크플로 실행

댓글, 리뷰, 푸시처럼 사용자가 GitHub에서 직접 수행한 작업은 봇이 그곳에서 사용자로 동작하므로 봇을 시작하지 않습니다. 다만 “내 새 PR을 검토해 줘”처럼 사용자가 연 풀 리퀘스트를 대상으로 하는 규칙은 예외입니다. CI 결과, 병합 충돌, 병합, 닫힌 풀 리퀘스트, 배포, 보안 경고, 완료된 워크플로 실행처럼 GitHub가 보고하는 변경은 사용자가 직접 유발했더라도 활성화된 일치 규칙을 시작합니다.

### [GitHub IP 허용 목록](/orca-docs-ko/docs/bots/connectors/#github-ip-allow-list)`Copy Anchor Link`(앵커 링크 복사)

GitHub 조직에서 IP 허용 목록을 사용하는 경우 Orca가 GitHub에 연결할 수 있도록 다음 두 주소를 추가하세요.

-   IP 주소: `35.255.205.119`
-   IP 주소: `136.115.103.177`

## [Linear](/orca-docs-ko/docs/bots/connectors/#linear)`Copy Anchor Link`(앵커 링크 복사)

1.  Orca에 로그인합니다. 그런 다음 봇의 **`Connectors`(커넥터)**에서 Linear를 선택하고 **`Connect Linear`(해당 서비스 연결)**을 선택합니다. 브라우저에서 Linear에 로그인하고 작업공간을 고릅니다.
2.  해당 작업공간에 Orca가 아직 설치되지 않았다면 Linear 관리자가 모든 사용자를 위해 한 번 설치합니다.
3.  봇에서 **`Turn on`(켜기)**을 선택합니다.

사용자가 이슈에서 `@Orca <handle>`를 멘션하거나 `bot:<handle>` 레이블을 추가하면 봇이 작업을 시작합니다. Linear 이벤트 중 이슈 할당, 멘션, 새 이슈, 이슈 이동은 자동화를 시작할 수 있습니다. 봇에게 규칙을 Linear 프로젝트로 제한하거나 Linear, Slack, GitHub 이벤트 트리거에서 특정 사용자를 제외하도록 요청할 수 있습니다.

## [Google](/orca-docs-ko/docs/bots/connectors/#google)`Copy Anchor Link`(앵커 링크 복사)

Google를 사용하면 봇이 사용자의 Gmail, Calendar, Drive, Docs, Sheets에서 작업하고 새 메일 또는 곧 시작할 일정에 따라 자동화를 시작할 수 있습니다. 각 봇에서는 해당 봇의 **`Connectors`(커넥터)**에서 직접 켜기 전까지 비활성화되어 있습니다.

Google를 설정하려면 사용자가 직접 Google Cloud 앱을 만들며, 봇이 채팅에서 과정을 안내합니다. 봇이 Orca의 브라우저에서 대신 클릭하거나 해당 브라우저로 안내할 수도 있고, 사용자의 브라우저에서 진행하도록 안내할 수도 있습니다. Google의 약관 확인란은 사용자가 직접 선택해야 합니다. 앱이 사용자 소유이므로 Google 로그인은 사용자 컴퓨터에 남고 봇은 그곳에서 Google를 직접 호출합니다. 봇이 읽은 내용은 에이전트의 모델 공급자와 Slack, GitHub, Linear에 게시하는 답변으로 전달될 수 있습니다. 새 메일 및 Calendar 규칙은 사용자 컴퓨터에서 약 1분마다 확인됩니다.

사용자가 보내도록 요청하지 않는 한 봇은 메일을 보내는 대신 메일 초안을 작성하라는 지시를 받습니다. Orca는 이를 시행하지 않습니다. 언제든지 봇에 대해 Google를 끌 수 있습니다. Google는 다른 봇을 위해 컴퓨터에 연결된 상태를 유지합니다.

## [웹훅](/orca-docs-ko/docs/bots/connectors/#webhooks)`Copy Anchor Link`(앵커 링크 복사)

웹후크를 사용하면 어떤 도구나 스크립트든 웹 요청으로 봇을 시작할 수 있습니다. 채팅에서 봇에게 웹후크를 설정해 달라고 요청한 뒤 Orca의 자동화 카드에서 **`Copy URL`(URL 복사)**을 사용해 URL을 복사합니다. 호출은 Orca Cloud로 전달된 다음 사용자 컴퓨터로 전달됩니다. Orca는 호출에 포함된 내용을 지시가 아니라 정보로 봇에 제공합니다.

웹후크 URL은 비밀번호처럼 취급하세요. URL을 아는 사람은 누구나 자동화를 시작할 수 있습니다. URL 외의 인증도 요구하려면 서명 비밀을 추가합니다. URL이 유출되면 웹후크에서 **`Rotate key…`(키 교체…)** 또는 **`Delete hook…`(후크 삭제…)**을 사용하세요.

## [기타 앱 및 도구](/orca-docs-ko/docs/bots/connectors/#other-apps-and-tools)`Copy Anchor Link`(앵커 링크 복사)

-   **Composio:** Orca가 직접 연결하지 않는 Outlook, Notion, HubSpot 같은 앱에는 사용자의 Composio 키를 추가합니다. 앱 로그인 정보는 Composio가 보관하고 Orca가 키를 보관하므로 봇은 키를 볼 수 없습니다.
-   **MCP 서버:** 봇에게 해당 봇만 사용할 MCP 서버를 추가해 달라고 요청합니다. 웹으로 연결하는 서버에서는 Orca가 키와 로그인 정보를 암호화해 보관하고 호출할 때마다 추가하므로 봇이 직접 보유하지 않습니다. 명령으로 실행되는 서버는 암호화되지 않은 저장 설정에서 키를 가져옵니다. [보안](/orca-docs-ko/docs/bots/security/#secrets)을 참조하세요.

## [다음 단계](/orca-docs-ko/docs/bots/connectors/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [사용 사례](/orca-docs-ko/docs/bots/use-cases/): 커넥터를 활용하는 작업을 단계별로 안내합니다.
-   [보안](/orca-docs-ko/docs/bots/security/): 커넥터별로 봇이 접근할 수 있는 범위와 접근 권한을 회수하는 방법을 설명합니다.
-   [봇 빠른 시작](/orca-docs-ko/docs/bots/): 봇을 만들고 첫 작업을 맡깁니다.
