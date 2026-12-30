---
title: "Antigravity 계정"
sourceUrl: https://orca.dev/docs/agents/antigravity-accounts
checkedAt: "2026-12-30T01:03:35.465Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca에 여러 Antigravity CLI(agy) 계정을 저장하고, `Settings`(설정)에서 이 컴퓨터의 활성 로그인을 전환하며, 계정별 사용량을 추적합니다.

Orca은 둘 이상의 Antigravity CLI(`agy`) 계정을 기억하고 전환할 수 있습니다. [Codex](/orca-docs-ko/docs/agents/codex-hot-swap/)와 달리, 이는 격리된 계정을 나란히 실행하는 것이 아니라 **하나의 공유 로그인을 전환**하는 방식입니다.

## [계정 저장](/orca-docs-ko/docs/agents/antigravity-accounts/#save-accounts) `Copy Anchor Link`(앵커 링크 복사)

1.  에이전트를 실행하는 컴퓨터의 터미널에서 `agy`을 실행하고 브라우저 로그인을 완료합니다.
2.  `Settings → AI Provider Accounts → Antigravity`(설정 → AI 제공자 계정 → 해당 제공자)를 열고 `Save current account`(현재 계정 저장)를 클릭합니다.
3.  다른 계정을 추가하려면 `agy` 안에서 `/logout`을 실행하고 다음 계정으로 로그인한 뒤, `Refresh accounts`(계정 새로 고침)를 클릭하고 `Save current account`(현재 계정 저장)를 다시 클릭합니다.
4.  각 계정에 대해 반복합니다.

## [계정 전환](/orca-docs-ko/docs/agents/antigravity-accounts/#switch-accounts) `Copy Anchor Link`(앵커 링크 복사)

저장된 계정에서 `Select`(선택)를 클릭합니다. Orca은 해당 로그인을 이 컴퓨터에 있는 `agy`의 자체 자격 증명 저장소에 기록하고 `agy`이 새 로그인을 보고하는지 확인합니다. 새 `agy` 세션은 선택한 계정을 사용합니다. 이미 실행 중인 세션은 다시 시작할 때까지 이전 계정을 유지할 수 있습니다.

## [동시 실행 제한](/orca-docs-ko/docs/agents/antigravity-accounts/#concurrency-limits) `Copy Anchor Link`(앵커 링크 복사)

-   `agy`은 컴퓨터별로 하나의 로그인만 유지하므로, 해당 컴퓨터에서 새로 시작하는 모든 Antigravity 터미널은 현재 선택한 계정을 사용합니다. 실행 중인 세션에는 이전 계정이 유지될 수 있지만 새 세션 두 개에 서로 다른 계정을 동시에 고정할 수는 없습니다.
-   여러 계정을 저장해도 서로 격리된 계정을 병렬로 사용할 수는 없으며, Orca는 계정 간 할당량을 합산하지 않습니다.
-   [Antigravity 사용량 표시기](/orca-docs-ko/docs/agents/usage-tracking/)에는 현재 `agy`에 로그인한 계정의 사용량이 표시됩니다. 다른 계정을 선택하고 사용량을 새로 고치면 해당 계정의 할당량을 확인할 수 있습니다.

## [Antigravity 채팅](/orca-docs-ko/docs/agents/antigravity-accounts/#antigravity-chats) `Copy Anchor Link`(앵커 링크 복사)

Google 로그인으로 인증하면 [Antigravity의 채팅 UI](/orca-docs-ko/docs/agents/native-chat/)에서도 CLI와 동일한 `agy` 계정을 사용하므로, 저장된 계정 선택은 새 채팅에도 적용됩니다. Gemini API 키 또는 Google Agent Platform을 사용하도록 설정한 채팅은 해당 인증 방식을 사용합니다.

## [계정이 저장되는 위치](/orca-docs-ko/docs/agents/antigravity-accounts/#where-accounts-live) `Copy Anchor Link`(앵커 링크 복사)

-   계정은 `agy`을 실행하는 컴퓨터에 속합니다. [원격 Orca 서버](/orca-docs-ko/docs/remote-servers/)에서는 해당 서버에서 계정을 저장하고 선택합니다.
-   Windows에서 Orca는 Windows의 `agy` 로그인 또는 계정 위치로 선택된 WSL 배포판 안의 `agy` 로그인을 관리합니다. 각 배포판은 자체 저장 계정을 유지합니다. 계정을 관리하기 전에 배포판을 시작해야 하며, Orca이 대신 시작하지는 않습니다.
-   Linux 데스크톱에서 `agy`은 시스템 키링(Secret Service)에 로그인을 저장합니다. Orca이 계정을 전환하려면 `secret-tool`(`libsecret-tools` 또는 배포판의 동등한 패키지)과 잠금 해제된 키링이 필요합니다. 키링에 접근할 수 없거나 기본 컬렉션이 없는 호스트(예: 헤드리스 서버), 컨테이너, SSH 세션에서는 `agy`과 마찬가지로 `agy`의 자격 증명 파일을 대신 사용합니다. 잠긴 키링에서 `agy`의 시간이 초과된 뒤 한 시간 동안은 자격 증명 파일만 사용하며 Orca도 해당 파일을 읽지만, `agy`이 다시 키링을 사용할 때까지 계정을 전환하지 않습니다. 키링이 계속 잠겨 있는 서버 등에서 둘 다 파일을 사용하게 하려면 Orca과 `agy`을 실행하는 셸에 `AGY_CLI_FORCE_FILE_TOKEN_STORAGE=1`을 설정합니다.
