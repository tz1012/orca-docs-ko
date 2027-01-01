---
title: "Jira 항목 서랍"
sourceUrl: https://orca.dev/docs/review/jira
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Linear 또는 GitHub 항목을 연결하는 것과 같은 방식으로 Jira Cloud 또는 자체 호스팅 Server/Data Center 이슈를 탐색하고 편집하여 작업 트리에 연결합니다.

작업 서랍에서 Jira는 GitHub 및 Linear 옆에 있습니다. Orca를 벗어나지 않고 Jira 이슈를 탐색하고 업데이트하며 어떤 이슈에서든 작업 트리를 만들 수 있습니다.

## [Jira 사이트 연결](/orca-docs-ko/docs/review/jira/#connect-a-jira-site) `Copy Anchor Link`(앵커 링크 복사)

1.  사이드바의 **`Tasks`(작업)**를 열고 소스 선택기에서 **`Jira`(Jira)**를 선택합니다. 자격 증명을 저장하기 전에도 Jira는 기본적으로 GitHub 및 Linear 옆에 표시됩니다.
2.  **`Connect Jira`(Jira 연결)**를 클릭합니다. **`Connect Jira site`(Jira 사이트 연결)** 대화 상자가 나타납니다.
3.  **`Atlassian Cloud`(클라우드)** 또는 **`Self-hosted`(자체 호스팅)**를 선택합니다.

**`Atlassian Cloud`(클라우드)**

-   `Jira Cloud site URL`(Jira Cloud 사이트 URL) — 예: `https://example.atlassian.net`
-   `Atlassian email`(이메일) — Atlassian 계정의 주소입니다. 범위가 지정된 토큰에는 선택 사항이며, Bearer 인증을 사용하려면 비워 둡니다.
-   `Atlassian API token`(API 토큰) — 범위 지정 여부와 관계없이 [`id.atlassian.com → Security → API tokens`(id.atlassian.com → 보안 → API 토큰)](https://id.atlassian.com/manage-profile/security/api-tokens)에서 생성합니다.

범위가 지정된 토큰으로 이슈를 탐색하려면 `read:jira-work`, 이슈와 댓글을 생성하거나 편집하려면 `write:jira-work`, 계정을 확인하고 담당자를 선택하려면 `read:jira-user`이 필요합니다. 보드 열 순서를 사용하려면 `read:board-scope:jira-software`, `read:board-scope.admin:jira-software`, `read:project:jira`도 필요하며, 이러한 범위가 없으면 상태가 알파벳순으로 정렬됩니다.

Orca은 토큰을 보내지 않고 사이트의 Cloud ID를 조회한 다음 범위가 지정된 토큰의 API 요청을 `https://api.atlassian.com/ex/jira/<cloudId>`을 통해 라우팅합니다. 이메일이 있으면 먼저 사이트에 요청하고 401 응답을 받은 뒤에만 게이트웨이에서 다시 시도합니다. 탐색 링크에는 계속 사이트 URL을 사용합니다. 필요한 범위가 없으면 저장된 자격 증명을 제거하지 않고 엔드포인트와 필요한 접근 권한을 보고합니다.

SSH 연결에서는 원격 런타임이 토큰과 API 요청을 관리합니다. 이전 원격 런타임에서는 여전히 이메일과 범위가 지정되지 않은 토큰이 필요합니다. 범위가 지정된 토큰을 사용하려면 원격 런타임을 업데이트합니다.

**자체 호스팅**

-   **`Jira site URL`(Jira 사이트 URL)** — Server/DC 기본 주소(Jira가 `/`에 없는 경우 경로 포함)입니다.
-   인증 방식:
    -   **`Personal access token`(개인 액세스 토큰)** — Bearer PAT(최신 Server/DC에서 권장).
    -   **`Username & password`(사용자 이름 및 비밀번호)** — PAT가 없는 이전 인스턴스용 기본 인증.

HTTPS 사용

가능하면 Cloud와 자체 호스팅 Jira 모두 `https://` URL을 사용합니다. Orca은 `Authorization` 헤더에 자격 증명을 전송하므로 일반 HTTP를 사용하면 네트워크에 노출될 수 있습니다. 서버가 HTTP만 제공한다면 연결하기 전에 신뢰할 수 있는 HTTPS 터널 또는 VPN 뒤에 배치합니다.

4.  **`Connect`(연결)**를 클릭합니다. Orca가 자격 증명을 확인하고 사이트를 불러옵니다.

Atlassian 사이트를 둘 이상 연결할 수 있습니다. 사이트가 연결되면 `Tasks`(작업) 헤더에 사이트 선택기가 표시됩니다. `All sites`(모든 사이트)를 선택하면 여러 사이트의 이슈를 함께 볼 수 있습니다.

Jira를 전혀 사용하지 않는다면 [`Settings → Integrations`(설정 → 통합)](/orca-docs-ko/docs/settings/)에서 소스 선택기에 표시되지 않도록 숨깁니다.

## [Jira 사용](/orca-docs-ko/docs/review/jira/#using-jira) `Copy Anchor Link`(앵커 링크 복사)

-   각 소스를 활성화하면 작업 서랍에 GitHub, Linear 및 Jira 이슈가 통합 목록으로 표시됩니다.
-   검색 상자에는 JQL뿐 아니라 일반 단어도 입력할 수 있습니다. JQL 연산자가 없는 입력은 이슈 텍스트를 검색하며 부분 단어도 일치합니다. `ABC-1`처럼 키 형태인 입력은 먼저 해당 이슈를 정확히 조회한 후 텍스트 검색으로 대체합니다. Jira에서 JQL처럼 보이는 쿼리를 400 오류로 거부하면 Orca는 대신 텍스트 일치 항목을 표시하고 Jira의 거부 사유는 **`Details`(세부 정보)**에 유지합니다.
-   이슈를 열면 전체 설명, 댓글 및 메타데이터가 측면 서랍에 표시됩니다. 사용 가능한 전환을 통해 상태를 바꾸고 우선순위, 담당자 및 사용자 지정 필드를 인라인으로 편집할 수 있습니다.
-   서랍의 댓글 작성기에서 댓글을 추가합니다.
-   **`New Jira issue`(새 Jira 이슈)** 대화 상자를 실수로 닫더라도(`Escape`(Esc 키), `Cancel`(취소), 바깥쪽 클릭 또는 닫기) 제목과 설명을 유지합니다. 같은 앱 세션에서 대화 상자를 다시 열면 텍스트가 복원됩니다. 초안은 이슈 생성에 성공하면 지워지며 앱을 다시 시작한 뒤에는 유지되지 않습니다. 이슈 유형과 다른 선택기는 평소처럼 대화 상자를 열 때의 기본값을 사용합니다.
-   같은 대화 상자에서 담당자를 미리 설정할 수 있습니다. **`Automatic`(자동)**(프로젝트 기본값), **`Assign to me`(나에게 할당)** (`<name>`) 또는 검색으로 찾은 할당 가능한 사용자를 선택합니다. Jira의 생성 화면에서 담당자를 허용할 때만 선택기가 표시되며, 선택한 프로젝트와 사이트의 사용자만 검색합니다.
-   Jira 이슈에서 작업 트리를 만들면 작업 이름이 미리 채워지고 작업 트리가 이슈에 연결되어 리뷰와 이슈가 함께 유지됩니다.
-   **`Create workspace`(작업 공간 생성)** 대화 상자에서 Jira 이슈 URL(`https://…/browse/ABC-123`)을 이름 필드에 붙여 넣거나 필드를 **`Jira`(Jira)** 검색으로 전환해 텍스트로 이슈를 선택할 수도 있습니다. Orca는 작업 공간 이름을 채우고 이슈를 연결하며, 작업 트리 카드에 키와 요약을 **`View on Jira`(Jira에서 보기)**와 함께 표시합니다. 붙여넣기는 여러 사이트를 인식합니다. URL 출처와 일치하는 연결된 사이트가 여러 개이면 Orca가 사용할 사이트를 묻고, 일치하는 사이트가 없으면 해당 사이트가 연결되지 않았다고 알립니다.
-   Orca는 저장소별로 마지막에 사용한 작업 소스를 기억하므로 Jira 중심 저장소는 다음에 열 때 Jira가 기본값으로 선택됩니다.

자격 증명 저장 위치

Atlassian API 토큰 또는 자체 호스팅 자격 증명은 OS 키체인을 통해 암호화되어 로컬에 저장되며, 구성한 Jira 사이트를 호출할 때만 사용됩니다. Orca 사용을 중지하면 Atlassian 계정 설정에서 토큰을 취소합니다.

## [응답 언어](/orca-docs-ko/docs/review/jira/#response-language) `Copy Anchor Link`(앵커 링크 복사)

Jira는 계정에 저장된 언어가 없는 경우 등 이름과 메시지에 요청 언어를 사용할 수 있습니다. Orca의 자체 Node 서버(orcad)가 Jira 요청을 보내면 Orca은 영어를 요청합니다. 다른 언어를 요청하려면 Jira 요청을 보내는 프로세스의 환경에 `ORCA_JIRA_ACCEPT_LANGUAGE`을 설정합니다. 예를 들어 `ORCA_JIRA_ACCEPT_LANGUAGE=de`을 사용합니다. 원격 호스트에서는 해당 호스트의 서버 프로세스 환경(예: orcad)에 변수를 설정합니다. 데스크톱 환경의 변수는 원격 호스트에 전달되지 않습니다. 이 변수는 데스크톱 앱에도 적용됩니다. 변수가 없으면 데스크톱 앱은 운영 체제에서 가져온 Chromium 로캘을 전송합니다. Orca 설정에서 선택한 언어는 이 헤더를 변경하지 않습니다.

## [다음 단계](/orca-docs-ko/docs/review/jira/#next-steps) `Copy Anchor Link`(앵커 링크 복사)

-   [Linear 항목 서랍](/orca-docs-ko/docs/review/linear/) — Linear에 같은 흐름을 사용합니다.
-   [호스팅된 검토, 이슈 및 Actions](/orca-docs-ko/docs/review/github/) — Jira 이슈가 진행 중이 되면 워크트리를 호스팅된 검토로 인계합니다.
-   [Orca에서 커밋 및 푸시](/orca-docs-ko/docs/review/commit-push/) — Orca을 벗어나지 않고 브랜치를 배포합니다.
