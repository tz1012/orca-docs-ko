---
title: "봇 사용 사례"
sourceUrl: https://orca.dev/docs/bots/use-cases
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

현재 봇에게 맡길 수 있는 아홉 가지 작업을 소개합니다. 요청하는 곳, 봇이 하는 작업, 반환되는 결과, 사용자가 개입하는 시점을 안내합니다.

아래의 각 예시는 현재 봇이 수행할 수 있는 작업이며 대부분 Orca에서 제공하는 템플릿이나 커넥터를 기반으로 합니다. 모두 같은 흐름을 따릅니다. 사용자가 요청하면(Slack, Linear, GitHub, 봇의 채팅 또는 예약 일정에서) 봇은 사용자의 컴퓨터에서 작업하고 요청한 곳에 결과를 보고한 뒤 사람이 결정해야 하는 지점에서 기다립니다.

예시에서는 Scout라는 데모 봇, 데모 리포지토리 `acme/web`, Slack 채널 `#eng`을 사용합니다. 사용자의 환경에 맞게 바꿉니다.

작업으로 바로 이동합니다.

-   [Slack에서 보고된 버그 수정](/orca-docs-ko/docs/bots/use-cases/#fix-a-bug-someone-reports-in-slack)
-   [새로운 Linear 이슈 분류](/orca-docs-ko/docs/bots/use-cases/#triage-new-linear-issues)
-   [CI를 모니터링하고 실패한 검사 수정](/orca-docs-ko/docs/bots/use-cases/#watch-ci-and-fix-a-failing-check)
-   [평일 스탠드업 예약](/orca-docs-ko/docs/bots/use-cases/#a-weekday-standup-on-a-schedule)
-   [요청받은 풀 리퀘스트 검토](/orca-docs-ko/docs/bots/use-cases/#review-a-pull-request-when-youre-asked)
-   [릴리스 노트 초안 작성](/orca-docs-ko/docs/bots/use-cases/#draft-release-notes)
-   [문서와 코드의 동기화 유지](/orca-docs-ko/docs/bots/use-cases/#keep-docs-in-sync-with-the-code)
-   [웹훅에 응답](/orca-docs-ko/docs/bots/use-cases/#respond-to-a-webhook)
-   [하나 이상의 저장소에서 기능 개발 조율](/orca-docs-ko/docs/bots/use-cases/#coordinate-a-feature-across-one-or-more-repos)
-   [더 많은 템플릿](/orca-docs-ko/docs/bots/use-cases/#more-templates)

[![데모 봇 Scout가 표시된 Orca 창. 채팅에는 새 Linear 버그, 봇이 시작한 워커 두 개, 연결한 풀 리퀘스트가 표시됩니다. 오른쪽 패널에는 버그가 `Needs you`(사용자 확인 필요) 아래 41번 항목으로 표시되며 기능 플래그 뒤에 배포할지 모두에게 배포할지 묻습니다.](/orca-docs-ko/assets/mirror/25f5dc2b8ebb3f9bd700ae31b5a0e016566134b4d20125f198f6cdf6c86897c8.webp)](/orca-docs-ko/assets/mirror/25f5dc2b8ebb3f9bd700ae31b5a0e016566134b4d20125f198f6cdf6c86897c8.webp "Open full size")

Scout가 Linear 버그를 가져와 재현하고 별도 워크트리의 워커가 수정하게 한 뒤 배포 방식을 묻습니다. 데모 데이터입니다. [`Full size`(전체 크기)](/orca-docs-ko/assets/mirror/25f5dc2b8ebb3f9bd700ae31b5a0e016566134b4d20125f198f6cdf6c86897c8.webp)

## [시작하기 전에](/orca-docs-ko/docs/bots/use-cases/#before-you-start) `Copy Anchor Link`(앵커 링크 복사)

-   [봇 빠른 시작](/orca-docs-ko/docs/bots/)에 따라 설정한 봇이 필요합니다. `+`(추가) → `New bot`(새 봇) → `Browse templates`(템플릿 찾아보기)로 템플릿에서 시작하거나, 처음부터 시작해 첫 채팅에서 작업을 설명합니다.
-   각 작업에 명시된 커넥터가 필요합니다. 봇의 `Connectors`(커넥터) 탭에서 추가합니다. [커넥터](/orca-docs-ko/docs/bots/connectors/)를 참조합니다.
-   템플릿의 일정은 처음에 꺼져 있습니다. 사용할 리포지토리나 채널을 봇에 알려 준 뒤 봇 패널에서 켭니다.

## [Slack에서 신고된 버그 수정](/orca-docs-ko/docs/bots/use-cases/#fix-a-bug-someone-reports-in-slack) `Copy Anchor Link`(앵커 링크 복사)

**시작 지점:** GitHub이 연결된 `Bug investigation`(버그 조사) 템플릿과 사람들이 요청할 수 있는 Slack을 사용합니다.

-   **요청:** `#eng`에서 Maya가 "@scout Safari에서 결제가 중단돼요. 확인해 줄래요?"라고 씁니다.
-   **봇의 작업:** 새 git 워크트리에서 워커를 시작해 버그를 재현하고 단계를 기록한 뒤 시작 지점을 찾습니다. 수정안을 작성하기 전에는 사용자에게 묻습니다. 사용자가 동의하면 워커가 수정하고 테스트를 실행한 뒤 사용자의 git 로그인으로 풀 리퀘스트를 엽니다.
-   **반환 결과:** 원인, 테스트 결과, 풀 리퀘스트가 Slack 스레드에 답글로 표시됩니다.
-   **사용자 개입:** `Start a fix?`(수정을 시작할까요?) 질문이 `Needs you`(사용자 확인 필요) 아래에서 기다립니다. 풀 리퀘스트가 열리면 일반적인 방식으로 검토합니다. 더 자세히 보려면 Orca 사이드바에서 봇 아래의 워커를 엽니다. 편집기, 터미널, 브라우저가 있는 워크트리로 이동합니다.

[![왼쪽: 각기 다른 브랜치에서 실행되는 워커 세 개가 있는 Scout의 `Home`(홈) 채팅. 두 개는 완료되고 하나는 실행 중입니다. 오른쪽: #eng의 Slack 스레드에서 Maya가 Safari 결제 버그를 묻고 Scout가 수정 사항이 acme/web#1287에 있다고 답한 뒤 `Open this thread in Orca`(이 스레드 열기) 링크가 표시됩니다.](/orca-docs-ko/assets/mirror/e6ae4dda90b34472d3283629b6de09a90508440b8704ccc4ce5f11e7722e107e.webp)](/orca-docs-ko/assets/mirror/e6ae4dda90b34472d3283629b6de09a90508440b8704ccc4ce5f11e7722e107e.webp "Open full size")

워커는 각자의 워크트리에서 실행됩니다. Slack 스레드는 Orca의 같은 대화로 연결됩니다. 데모 데이터입니다. [`Full size`(전체 크기)](/orca-docs-ko/assets/mirror/e6ae4dda90b34472d3283629b6de09a90508440b8704ccc4ce5f11e7722e107e.webp)

Slack 스레드에서 `Open this thread in Orca`(이 스레드 열기) 링크를 찾습니다. Orca에서 같은 대화가 열립니다.

## [새 Linear 이슈 분류](/orca-docs-ko/docs/bots/use-cases/#triage-new-linear-issues) `Copy Anchor Link`(앵커 링크 복사)

**시작 지점:** Linear이 연결된 봇을 사용합니다. 이 작업에는 템플릿이 없으므로 채팅에서 설명합니다.

-   **요청:** 봇 채팅에서 "Linear의 ENG 팀에 새 이슈가 등록되면 재현 단계가 있는지 확인하고, 중복을 찾고, 레이블과 담당자를 제안해 줘. 항목을 닫기 전에는 내게 물어봐."라고 씁니다.
-   **봇의 작업:** Linear의 새 이슈 이벤트에서 시작되는 자동화를 설정합니다. 새 이슈마다 설명을 읽고 중복 가능성이 있는 항목을 검색하며, 사용자가 허용한 변경을 사용자 권한으로 수행합니다.
-   **반환 결과:** 각 이슈에서 발견하고 변경한 내용을 한 줄로 요약해 봇 채팅에 표시합니다.
-   **사용자 개입:** 중복 이슈 닫기처럼 사용자가 확인하도록 지정한 작업은 `Needs you`(사용자 확인 필요) 아래에서 기다립니다. 개별 이슈를 봇에 전달할 수도 있습니다. Linear에서는 멘션이 Orca 앱을 통해 전달되므로 이슈에 `@scout`이 아닌 `@Orca scout`을 쓰거나 `bot:scout` 레이블을 추가합니다.

## [CI 감시 및 실패한 검사 수정](/orca-docs-ko/docs/bots/use-cases/#watch-ci-and-fix-a-failing-check) `Copy Anchor Link`(앵커 링크 복사)

**시작 지점:** GitHub이 연결된 `CI failures`(CI 실패) 템플릿을 사용합니다.

-   **요청:** 템플릿에 "검사가 실패하면 불안정한 실패인지 실제 실패인지 알려 줘."가 설정되어 있습니다. 채팅에서 "실제 실패라면 수정을 시작하기 전에 물어봐."를 추가합니다.
-   **봇의 작업:** 선택한 리포지토리에서 검사가 실패하면 실패 내용을 읽고 설명하며 불안정한 실패인지 실제 실패인지 판단합니다. 불안정한 검사 목록을 유지하고 월요일 오전 9시에 게시합니다.
-   **반환 결과:** 설명이 봇 채팅에 표시됩니다.
-   **사용자 개입:** 실제 실패라면 수정 워커를 시작할지 `Needs you`(사용자 확인 필요) 아래에서 묻습니다. 동의하면 검토할 풀 리퀘스트로 수정 사항이 돌아옵니다.

## [일정에 따른 평일 스탠드업](/orca-docs-ko/docs/bots/use-cases/#a-weekday-standup-on-a-schedule) `Copy Anchor Link`(앵커 링크 복사)

**시작 지점:** GitHub과 Linear이 연결된 `Daily standup notes`(일일 스탠드업 노트) 템플릿을 사용하고, Slack에 게시하려면 Slack도 연결합니다.

-   **요청:** 템플릿에 평일 오전 9시로 설정되어 있습니다. 봇 패널에서 일정을 켭니다. 공유하려면 채팅에서 "#standup에도 게시해 줘."를 추가합니다.
-   **봇의 작업:** 워크스페이스, 풀 리퀘스트, 이슈를 살펴보고 사용자와 에이전트가 어제 한 일과 다음 작업을 작성합니다.
-   **반환 결과:** 봇 채팅에 노트가 표시되며, 요청한 경우 봇 자체 Slack 앱으로 `#standup`에도 게시됩니다.
-   **사용자 개입:** 채팅에서 잘못된 내용을 수정합니다. 봇은 배운 내용을 메모리에 유지하므로 다음 날 노트는 해당 내용에서 시작합니다.

일정은 봇의 컴퓨터가 깨어 있을 때만 실행됩니다. [일정에 추가](/orca-docs-ko/docs/bots/#put-it-on-a-schedule)를 참조합니다.

## [요청받은 풀 리퀘스트 검토](/orca-docs-ko/docs/bots/use-cases/#review-a-pull-request-when-youre-asked) `Copy Anchor Link`(앵커 링크 복사)

**시작 지점:** GitHub이 연결된 `Pull request review`(풀 리퀘스트 검토) 템플릿을 사용합니다.

-   **요청:** 선택한 리포지토리의 풀 리퀘스트에서 누군가 사용자에게 검토를 요청하면 실행되도록 템플릿에 설정되어 있습니다.
-   **봇의 작업:** 풀 리퀘스트를 검토하고 위험한 변경과 누락된 테스트를 파일 및 줄과 함께 나열합니다.
-   **반환 결과:** "#4121: 재시도 카운터가 초기화되지 않아 두 번째 장애에서는 재시도가 중지됩니다." 같은 발견 사항이 봇 채팅에 표시됩니다.
-   **사용자 개입:** 사용자가 허용하기 전에는 GitHub에 댓글을 달지 않습니다. 게시할 발견 사항을 알려 주면 사용자의 권한으로 게시합니다. 승인, 변경 요청, 병합은 요청받은 경우에만 수행하도록 규칙에 지정되어 있습니다. [Orca의 강제 규칙](/orca-docs-ko/docs/bots/security/#what-orca-enforces-and-what-the-bot-is-told)을 참조합니다.

## [릴리스 노트 초안 작성](/orca-docs-ko/docs/bots/use-cases/#draft-release-notes) `Copy Anchor Link`(앵커 링크 복사)

**시작 지점:** GitHub이 연결된 `Release notes`(릴리스 노트) 템플릿을 사용합니다.

-   **요청:** 봇 채팅에서 "4.12 릴리스 노트 초안을 작성해 줘."라고 씁니다. Slack이 연결되어 있으면 채널에서 "@scout 4.12 릴리스 노트 초안을 작성해 줘."라고 요청할 수도 있습니다.
-   **봇의 작업:** 마지막 릴리스 이후 병합된 풀 리퀘스트를 읽고 사용자용 노트를 신규, 수정, 변경의 세 그룹으로 작성합니다.
-   **반환 결과:** 요청한 스레드 또는 채팅에 초안이 표시됩니다.
-   **사용자 개입:** 채팅에서 문구를 편집합니다. 내용이 적절하면 변경 로그에 노트를 추가하는 풀 리퀘스트를 열도록 요청하거나 게시 위치에 복사합니다.

## [문서를 코드와 동기화](/orca-docs-ko/docs/bots/use-cases/#keep-docs-in-sync-with-the-code) `Copy Anchor Link`(앵커 링크 복사)

**시작 지점:** GitHub이 연결된 `Docs upkeep`(문서 유지 관리) 템플릿을 사용합니다.

-   **요청:** 선택한 리포지토리에 대해 수요일 오전 10시에 실행되도록 템플릿에 설정되어 있습니다.
-   **봇의 작업:** 최근 병합된 풀 리퀘스트와 문서를 대조하여 더 이상 일치하지 않는 페이지와 잘못된 줄을 나열합니다.
-   **반환 결과:** 목록이 봇 채팅에 표시됩니다.
-   **사용자 개입:** 수정할 페이지를 선택합니다. 워커가 자체 워크트리에서 페이지를 업데이트하고 사용자가 검토할 풀 리퀘스트를 엽니다.

## [웹훅에 응답](/orca-docs-ko/docs/bots/use-cases/#respond-to-a-webhook) `Copy Anchor Link`(앵커 링크 복사)

**시작 지점:** 각 배포에 포함된 풀 리퀘스트를 읽을 수 있도록 GitHub이 연결된 `Deploy watch`(배포 감시) 템플릿을 사용합니다. 웹 요청을 보낼 수 있는 모든 도구가 같은 방식으로 봇을 시작할 수 있습니다.

-   **요청:** 봇 채팅에서 "배포용 웹훅을 설정해 줘."라고 씁니다. 자동화 카드의 `Copy URL`(URL 복사)로 주소를 복사해 배포 도구에 붙여 넣습니다. 도구가 지원하면 서명 비밀도 추가합니다.
-   **봇의 작업:** 도구가 호출할 때마다 배포에 포함된 풀 리퀘스트를 바탕으로 배포를 요약하고 실패한 배포를 표시합니다. Orca은 호출에 담긴 내용을 지시가 아니라 정보로 전달합니다.
-   **반환 결과:** 각 배포 후 봇 채팅에 요약이 표시됩니다.
-   **사용자 개입:** 잘못된 내용이 보이면 질문합니다. URL이 유출되면 웹훅에서 `Rotate key…`(키 교체…)를 사용합니다. [웹훅](/orca-docs-ko/docs/bots/connectors/#webhooks)을 참조합니다.

## [하나 이상의 저장소에서 기능 개발 조율](/orca-docs-ko/docs/bots/use-cases/#coordinate-a-feature-across-one-or-more-repos)`Copy Anchor Link`(앵커 링크 복사)

**시작점:** 하나의 프로젝트(단일 저장소 또는 다중 저장소)를 위해 처음부터 만든 봇으로 시작합니다. GitHub 또는 Linear에서 작업을 추적한다면 연결합니다.

-   **요청 내용.** 기능 개발 전용 채팅에서 요청합니다. "`acme/api`과 `acme/web`에 쿠폰 코드 기능을 추가하고 있습니다. 작업을 나누고 각 저장소에서 워커를 시작해 API 계약의 일관성을 유지하고, 풀 리퀘스트가 올라올 때마다 요약해 주세요."
-   **봇이 하는 일.** 봇은 코드를 직접 편집하는 대신 지속적으로 실행되는 오케스트레이터로 동작합니다. 봇의 페르소나와 오케스트레이션 스킬이 작업을 분할하고 적절한 저장소로 작업을 전달하며 진행 상황을 보고하는 방식을 정합니다. 각 저장소의 자체 워크트리에서 감독되는 워커를 시작해 워커마다 해당 저장소의 스킬, 규칙 및 `CLAUDE.md`을 사용하여 계획하고 구현하도록 하며, 워커 프롬프트나 연결된 이슈를 통해 기능의 공통 컨텍스트를 전달합니다.
-   **반환되는 결과.** 기능 개발 채팅에서 워커의 진행 상황, 차단 요인 및 풀 리퀘스트를 지속적으로 요약합니다. 각 워커는 사이드바의 봇 아래에서 확인할 수 있습니다.
-   **사용자가 개입하는 시점.** **`Needs you`(사용자 확인 필요)**에서 범위 또는 아키텍처 관련 질문에 답하고 각 저장소의 풀 리퀘스트를 검토합니다. 선택적으로 봇에 주간 회고 일정을 지정해 최근 세션을 검토하고 오케스트레이션 스킬 업데이트를 제안하도록 합니다.

감독되는 워커가 협력하는 방법은 [오케스트레이션](/orca-docs-ko/docs/cli/orchestration/)을, 작업 폴더와 오케스트레이터 봇 중 선택하는 방법은 [다중 저장소 프로젝트 및 작업 폴더](/orca-docs-ko/docs/model/multi-repo-projects/#task-folders-vs-a-bot-orchestrator)를 참조합니다.

먼저 보고한 다음 작업합니다

대부분의 템플릿은 확인한 내용을 보고하고 변경하기 전에 사용자에게 요청합니다. 채팅에서 봇이 스스로 수행할 수 있는 작업 범위를 넓힐 수 있습니다. 봇의 요청은 사용자가 응답할 때까지 **`Needs you`(사용자 확인 필요)**에서 대기합니다. Orca이 강제하는 사항과 봇에 지시만 하는 사항은 [보안](/orca-docs-ko/docs/bots/security/)을 참조합니다.

## [더 많은 템플릿](/orca-docs-ko/docs/bots/use-cases/#more-templates) `Copy Anchor Link`(앵커 링크 복사)

Orca은 24개 템플릿을 제공합니다. 위 템플릿 외에도 다음이 있습니다.

| 템플릿 | 수행 작업 | 보고 시점 |
| --- | --- | --- |
| `Bug report intake`(버그 신고 접수) | Slack 채널에 게시된 각 버그의 재현 단계가 포함된 Linear 이슈 초안을 작성하고 승인 후 등록합니다. | 버그가 신고될 때 |
| `GitHub issue triage`(이슈 분류) | 새 이슈마다 레이블과 중복을 제안하고 누락된 세부 정보를 나열합니다. | 이슈가 열릴 때 |
| `Support triage`(지원 요청 분류) | 선택한 Slack 채널에서 답변되지 않은 질문을 나열하고 이미 Linear 이슈가 있는 항목을 표시합니다. | 평일 오전 9시부터 오후 5시까지 2시간마다 |
| `Feedback digest`(피드백 요약) | Slack 피드백을 인용문과 개수와 함께 주제별로 묶습니다. | 월요일 오전 9시 |
| `Backlog cleanup`(백로그 정리) | 오래된 이슈, 중복 가능성이 있는 이슈, 담당자가 없는 이슈를 나열합니다. | 매월 1일 |
| `Dependency updates`(종속성 업데이트) | 오래되거나 취약한 패키지를 긴급한 순서로 나열하고, 동의 후 그룹별 풀 리퀘스트를 하나씩 만듭니다. | 월요일 오전 9시 |
| `Security check`(보안 검사) | 병합된 변경 사항에서 노출된 비밀, 인젝션, 누락된 인증, 안전하지 않은 기본값을 확인합니다. | 월요일 오전 9시 및 풀 리퀘스트 병합 시 |
| `Release readiness`(릴리스 준비 상태) | 실패한 검사, 검토 대기 중인 풀 리퀘스트, 미해결 차단 항목의 짧은 목록을 유지합니다. | 평일 아침 |
| `Incident notes`(인시던트 노트) | 인시던트 채널에 타임라인을 유지한 뒤 비난 없는 사후 보고서 초안을 작성합니다. | 인시던트 진행 중 및 종료 후 |
| `On-call handoff`(온콜 인계) | 한 주의 알림과 인시던트를 요약하고 미해결 후속 작업을 나열합니다. | 금요일 오후 4시 |
| `Replies you owe`(답장할 항목) | Slack과 Linear에서 사용자에게 왔지만 답하지 않은 질문과 사용자가 하겠다고 말한 작업을 찾습니다. | 매일 오후 4시 |
| `Email digest`(이메일 요약) | 사용자의 답장이 필요한 이메일을 나열하며 이메일을 보내지는 않습니다. | 평일 오전 9시 및 오후 2시 |
| `Meeting prep`(회의 준비) | 회의에서 다룰 이슈, 풀 리퀘스트, 문서를 나열합니다. | 각 회의 15분 전 |
| `Project briefing`(프로젝트 브리핑) | 변경된 내용, 차단된 내용, 결정이 필요한 내용을 작성합니다. | 금요일 오후 3시 |
| `Spec drafting`(사양 초안 작성) | Slack 스레드나 문서를 한 페이지 사양으로 변환합니다. | 요청할 때 |
| `Unreviewed agent work`(검토되지 않은 에이전트 작업) | 아직 검토나 풀 리퀘스트가 없는 완료된 에이전트 작업을 나열합니다. | 평일 오전 9시 |
| `Workspace cleanup`(워크스페이스 정리) | 완료되거나 중단된 워크스페이스를 나열하고 사용자가 선택한 항목만 제거합니다. | 금요일 오후 4시 |

## [직접 만들기](/orca-docs-ko/docs/bots/use-cases/#write-your-own) `Copy Anchor Link`(앵커 링크 복사)

좋은 첫 요청에는 네 가지를 명시합니다.

1.  **시점:** 일정("평일마다 9시"), 이벤트("acme/web에서 검사가 실패할 때") 또는 단순히 "지금"
2.  **할 일:** 한 문장으로 된 작업 하나
3.  **보고 위치:** 봇 채팅, Slack 채널 또는 요청이 들어온 이슈나 풀 리퀘스트
4.  **사용자 확인이 필요한 항목:** 작업 전에 물어봐야 할 내용

예: "acme/web에 풀 리퀘스트가 열리면 각 수정 사항에 대한 테스트가 있는지 확인해 줘. 없는 항목을 #eng에 알려 줘. GitHub에는 댓글을 달지 마."

## [다음 단계](/orca-docs-ko/docs/bots/use-cases/#next-steps) `Copy Anchor Link`(앵커 링크 복사)

-   [봇 빠른 시작](/orca-docs-ko/docs/bots/): 봇을 만들고 첫 작업을 지정합니다.
-   [커넥터](/orca-docs-ko/docs/bots/connectors/): Slack, GitHub, Linear, Google 및 웹훅을 연결합니다.
-   [보안](/orca-docs-ko/docs/bots/security/): 봇의 접근 범위와 요청할 수 있는 사람을 설명합니다.
-   [오케스트레이션](/orca-docs-ko/docs/cli/orchestration/): 실행, 작업 및 감독되는 워커가 어떻게 협력하는지 설명합니다.
