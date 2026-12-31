---
title: "환경 변수 및 비밀"
sourceUrl: https://orca.dev/docs/model/secrets-and-environment
checkedAt: "2026-12-31T01:04:59.473Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

평문 .env 파일을 작성하지 않고 OS 키체인, AWS Secrets Manager 또는 1Password에서 프로젝트 환경 변수와 호스트별 비밀을 구성합니다.

**`Project Settings → Secrets & environment`(프로젝트 설정 → 비밀 및 환경)**에서 프로젝트의 비밀이 아닌 환경 변수와 호스트별 비밀을 구성합니다.

Orca은 실행 호스트에서 프로젝트 값을 확인하고 적합한 하위 프로세스의 환경을 통해 값을 제공합니다. Orca은 값을 `.env` 파일에 기록하지 않습니다.

해당 터미널에서 실행한 작업 트리 터미널과 설정 스크립트는 런타임 값을 받습니다. 필수 비밀이 필요한 도구를 실행하기 전에 준비 상태를 확인합니다. 확인되지 않은 값이 누락된 상태에서도 터미널은 시작될 수 있습니다.

로컬 Project Settings에서만 보관 명령을 가져오는 네이티브 로컬 보관 후크는 런타임 값을 받습니다. Orca은 프로젝트 값을 주입할 때 후크 출력을 숨깁니다. 실패하면 종료 코드는 계속 확인할 수 있습니다. 공유 스크립트, 결합 스크립트, WSL 및 원격 보관 후크에는 값을 주입하지 않습니다. 호출되는 스크립트를 포함해 신뢰하는 로컬 명령만 구성합니다.

## [환경 변수](/orca-docs-ko/docs/model/secrets-and-environment/#environment-variables)`Copy Anchor Link`(앵커 링크 복사)

프로젝트 구성에 저장되고 터미널, 에이전트, 후크에 기본값으로 주입되는 비밀이 아닌 평문 `KEY=VALUE` 쌍입니다. 예를 들어 `APP_ENV`, `LOG_LEVEL`, 스테이징 URL을 지정합니다. 명령별 명시적 재정의 값이 우선합니다.

-   **`+ Add variable`(+ 변수 추가)**을 클릭해 쌍을 인라인으로 추가합니다. 키 필드에서 `Enter`을 누르면 값으로 이동하고, `Enter`을 다시 누르면 저장한 뒤 다음 쌍을 시작합니다.
-   값을 클릭하면 그 자리에서 편집합니다.
-   빈 상태나 키 입력란에 `.env` 블록을 직접 붙여 넣거나 **`Import .env`(가져오기)**를 클릭해 파일에서 일괄로 가져옵니다.

## [비밀](/orca-docs-ko/docs/model/secrets-and-environment/#secrets)`Copy Anchor Link`(앵커 링크 복사)

비밀 이름은 **`Project Settings → Secrets & environment`(프로젝트 설정 → 비밀 및 환경)** 또는 `secrets:` 아래의 [`orca.yaml`](/orca-docs-ko/docs/model/orca-yaml/)에서 선언할 수 있습니다. 비밀 값은 **`This device`(이 기기)** 또는 페어링된 원격 호스트처럼 호스트별로 연결되며, 터미널이나 에이전트가 시작될 때 로컬에서 확인됩니다.

### [비밀 소스](/orca-docs-ko/docs/model/secrets-and-environment/#secret-sources)`Copy Anchor Link`(앵커 링크 복사)

| 소스 | 로컬 확인 방식 | 값 저장 위치 |
| --- | --- | --- |
| **`Value (This device)`(값(이 기기))** | 프로세스를 생성하기 직전에 로컬 호스트 보관소에서 메모리로 복호화합니다. | OS 키체인 / Electron `safeStorage`을 통해 사용자 머신에 암호화하여 저장합니다. `orca.yaml`에 기록하거나 다른 호스트와 동기화하지 않습니다. |
| **AWS Secrets Manager** | 로그인된 로컬 `aws` CLI를 사용해 `aws secretsmanager get-secret-value`을 실행합니다. 프로젝트 리전과 선택적 `--profile`을 사용하며, JSON 키를 지정하면 Orca이 비밀 JSON에서 해당 필드를 추출합니다. | AWS Secrets Manager에 저장합니다. 장기 AWS 키는 Orca에 저장하지 않습니다. |
| **1Password** | 로그인된 로컬 1Password CLI(`op`)와 선택적 `--account`을 사용해 `op read --no-newline op://vault/item/field`을 실행합니다. | 1Password에 저장합니다. 정적 토큰이나 비밀 값은 Orca에 저장하지 않습니다. |

### [캐싱, 시간 제한 및 준비 상태 확인](/orca-docs-ko/docs/model/secrets-and-environment/#caching-timeouts-and-readiness-checks)`Copy Anchor Link`(앵커 링크 복사)

-   외부 비밀 조회(AWS Secrets Manager 및 1Password)는 메모리에 잠시 캐시하며, 오프라인이거나 느린 CLI가 터미널 시작을 막지 않도록 프로세스 생성 시간 제한을 3.5초로 설정합니다.
-   **`Secrets`(비밀)** 머리글에서 **`Check`(확인)**를 클릭하면 선택한 호스트에서 새로운 종단 간 확인을 실행합니다. 각 비밀은 **`Ready`(준비됨)** 또는 **`Failed`(실패)** 상태와 정확한 CLI 오류를 행 아래에 표시합니다.
-   프로젝트가 여러 호스트에 구성되어 있다면(예: **`This device`(이 기기)**와 페어링된 원격 호스트) **`Check`(확인)** 옆의 호스트 선택기를 사용해 각 호스트의 값을 별도로 보고 연결합니다.

## [비밀 제공자](/orca-docs-ko/docs/model/secrets-and-environment/#secret-providers)`Copy Anchor Link`(앵커 링크 복사)

프로젝트마다 **`Secret providers`(비밀 제공자)**에서 외부 관리자를 한 번 설정합니다.

-   **AWS Secrets Manager** — 기본 리전과 선택적 로컬 `aws` CLI 프로필을 설정합니다.
-   **1Password** — 선택적 기본 보관소(`op://<vault>/` 참조를 미리 채울 때 사용)와 선택적 로컬 CLI 계정을 설정합니다. 제공자 대화상자에서 **`Verify CLI connection`(CLI 연결 확인)**을 사용하면 로컬 CLI 확인 명령(`aws sts get-caller-identity` 또는 `op whoami`)을 복사합니다.
