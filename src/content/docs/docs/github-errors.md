---
title: "GitHub 오류 문제 해결"
sourceUrl: https://orca.dev/docs/github-errors
checkedAt: "2026-12-30T01:03:35.465Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca의 PR 검사, `Tasks`(작업), `Source Control`(소스 제어)에서 발생하는 GitHub CLI 속도 제한, 인증 실패, 누락된 범위, API 오류를 진단합니다.

Orca은 사용자의 시스템 또는 원격 Orca 호스트에 설치된 **GitHub CLI(`gh`)**를 통해 GitHub과 통신합니다. PR 상태, 검사, 이슈 또는 Tasks가 갱신되지 않는 원인은 대부분 GitHub 인증, 권한 또는 API 속도 제한이며, PR 패널 자체의 문제인 경우는 드뭅니다.

이 페이지에서는 자주 발생하는 오류와 해결 방법을 설명합니다.

## [빠른 분류](/orca-docs-ko/docs/github-errors/#quick-triage) `Copy Anchor Link`(앵커 링크 복사)

| 표시되는 내용 | 가능한 원인 | 먼저 시도할 작업 |
| --- | --- | --- |
| “GitHub is rate-limiting requests” / “rate limit exceeded (core)” 또는 “(graphql)” | 사용자의 GitHub REST(core) 또는 GraphQL 할당량이 소진됨 | 재설정을 기다리고, 추가 `gh`/에이전트/Orca 사용을 중지하고, [`Settings → Git & review → GitHub API budget`(설정 → Git 및 검토 → GitHub API 예산)](/orca-docs-ko/docs/settings/)을 확인합니다. |
| “GitHub authentication is unavailable” / `gh auth` 프롬프트 | `gh`에 로그인하지 않았거나 토큰이 만료되었거나 `GITHUB_TOKEN`이 잘못됨 | `gh auth status`, 그다음 `gh auth login`을 실행합니다. |
| “GitHub did not allow access” / HTTP 403(속도 제한 아님) | 필요한 범위가 없거나 리포지토리 접근 권한이 없음 | `repo` 범위와 필요한 조직 SSO로 다시 인증하고, 브라우저에서 PR을 열 수 있는지 확인합니다. |
| “repository is unavailable” / HTTP 404 | 원격이 잘못되었거나 비공개 리포지토리 접근 권한이 없거나 리포지토리 이름이 변경됨 | `git remote -v`과 브라우저 접근을 확인합니다. |
| “GitHub is unreachable” / 시간 초과 | 네트워크, 프록시, VPN 또는 GitHub 장애 | [githubstatus.com](https://www.githubstatus.com/)을 확인하고 VPN을 끈 상태에서 다시 시도합니다. |
| “GitHub CLI is unavailable” | `gh`이 PATH에 없음(Orca에서 사용) | `gh`을 설치하고 Orca을 다시 시작합니다. |

## [속도 제한(가장 흔함)](/orca-docs-ko/docs/github-errors/#rate-limits-most-common) `Copy Anchor Link`(앵커 링크 복사)

GitHub은 **인증된 사용자**마다 공유 시간당 할당량을 제공합니다. 해당 계정을 사용하는 **모든 도구가 같은 할당량을 공유합니다**. Orca, 터미널의 `gh`, `gh`를 호출하는 Claude/Codex/Grok 에이전트, CI 스크립트, 브라우저 확장 프로그램 및 기타 앱이 모두 포함됩니다.

### [Orca이 사용하는 버킷](/orca-docs-ko/docs/github-errors/#buckets-orca-cares-about) `Copy Anchor Link`(앵커 링크 복사)

| 버킷 | 적용 범위 | 일반적인 제한(인증됨) |
| --- | --- | --- |
| **REST (core)** | `gh api` REST 엔드포인트: 브랜치의 PR 조회, 검사 실행, PR 파일, 이슈 댓글, 레이블 | 시간당 5,000회 |
| **GraphQL** | `gh pr view`/`list`/`checks`/`merge`/`edit`, `gh issue view`/`close`/`reopen`/`edit`, Project/Tasks 쿼리 | 시간당 5,000포인트 |
| **Search** | 검색 기반 목록 | 분당 30회 |

기본 버킷이 소진되면 REST 호출은 HTTP **403** 및 `API rate limit exceeded` 오류로 실패하고 GraphQL 호출은 `API rate limit already exceeded` 오류로 실패합니다. Orca은 둘 다 속도 제한으로 분류하고 가능한 경우 마지막으로 알려진 PR 상태를 유지하며, 제한 하나가 연쇄 실패로 번지지 않도록 짧은 시간 동안 **추가 `gh` 호출 생성을 중지합니다.**

### [`Settings`(설정)는 정상으로 보여도 PR 패널이 차단될 수 있는 이유](/orca-docs-ko/docs/github-errors/#why-settings-can-look-ok-while-the-pr-panel-is-blocked) `Copy Anchor Link`(앵커 링크 복사)

**`Settings → Git & review → GitHub API budget`(설정 → Git 및 검토 → GitHub API 예산)**은 GitHub의 특수 `rate_limit` 엔드포인트를 읽습니다. 이 확인 요청은 속도 제한 집계에서 **제외**되므로, 같은 사용자의 실제 REST 호출이 이미 `remaining: 0`을 반환하는 상황에서도 남은 할당량이 있다고 표시될 수 있습니다.

두 결과가 다르면 다음 순서로 신뢰합니다.

1. **PR 또는 `Checks`(검사) 패널에 표시된 오류**(실시간 요청 실패)
2. 아래의 실제 CLI 확인
3. 설정의 예산 수치(유용하지만 확인 전용 요청의 결과)

**`GitHub API budget`(GitHub API 예산)**을 `Accounts`(계정) 아래의 **Claude, Codex 및 Grok 사용량**과 혼동하지 마세요. 계정 아래의 사용량은 AI 공급자 제한이며 GitHub REST 할당량이 아닙니다.

### [터미널에서 속도 제한 확인](/orca-docs-ko/docs/github-errors/#confirm-a-rate-limit-from-a-terminal) `Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
# Probe (does not consume quota; can look healthier than reality)
gh api rate_limit --jq '.resources | {core, graphql, search}'

# Real REST call — PR refresh, check runs, PR files, and comments depend on this
gh api user -i 2>&1 | head -40

# Real GraphQL call — PR details, PR lists, merges, and issue close/reopen depend on this
gh api graphql -f query='{ viewer { login } }'
```

`gh api user`이 `API rate limit exceeded` 및 `X-Ratelimit-Remaining: 0`과 함께 **403**을 반환하면 `X-Ratelimit-Reset`(Unix epoch 초)까지 해당 계정의 REST가 차단됩니다. GraphQL 호출이 `API rate limit already exceeded` 오류로 실패하면 GraphQL 버킷이 소진된 것입니다.

### [일반적으로 할당량을 소모하는 작업](/orca-docs-ko/docs/github-errors/#what-usually-burns-the-quota) `Copy Anchor Link`(앵커 링크 복사)

- 여러 Orca 창이나 electron-dev 빌드를 동시에 열어 둡니다. 각 인스턴스가 PR 또는 Tasks를 갱신할 수 있습니다.
- 에이전트가 `gh`를 자동화해 PRs/issues 할당, 검사 폴링 또는 대량 GraphQL 작업을 수행합니다.
- PR 패널을 갱신하면서 Tasks 또는 여러 저장소에 대량으로 작업을 분산합니다.
- 다른 앱이 같은 GitHub 사용자 토큰을 사용합니다.

### [대처 방법](/orca-docs-ko/docs/github-errors/#what-to-do) `Copy Anchor Link`(앵커 링크 복사)

1. 오류 또는 `X-Ratelimit-Reset`에 표시된 시간당 재설정 시각까지 **기다립니다**.
2. **동시에 실행되는 GitHub 클라이언트를 줄입니다.** 추가 Orca 인스턴스를 종료하고 대량 `gh` 자동화를 일시 중지합니다.
3. 제한된 동안 PR 패널에서 갱신을 반복하지 않습니다. Orca은 이미 호출 빈도를 낮추고 있습니다.
4. 스크립트에서는 GraphQL 요청을 일괄 처리합니다. 개인 계정으로 대규모 집합의 PR을 하나씩 순회하며 REST를 호출하지 않습니다.
5. 재설정 후에도 PR 갱신이 실패하면 다음 섹션에 따라 인증을 다시 확인합니다.

## [인증 문제](/orca-docs-ko/docs/github-errors/#authentication-problems) `Copy Anchor Link`(앵커 링크 복사)

Orca은 해당 호스트에서 `gh`가 사용하는 인증 정보를 그대로 사용합니다.

### [상태 확인](/orca-docs-ko/docs/github-errors/#check-status) `Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
gh auth status -h github.com
gh api user --jq '{login, id}'
```

정상적인 출력은 로그인 상태이고 토큰이 유효하며 `gh api user`가 사용자의 로그인 이름을 반환합니다.

### [흔히 발생하는 실수](/orca-docs-ko/docs/github-errors/#common-footguns) `Copy Anchor Link`(앵커 링크 복사)

**셸 프로필의 `GITHUB_TOKEN` 또는 `GH_TOKEN`**  
`~/.bash_profile` 또는 `~/.zshrc`에서 `export GITHUB_TOKEN=$(gh auth token)` 같은 값을 내보내면 `gh`는 키링보다 해당 값을 우선합니다. 오래됐거나 잘못된 환경 변수 토큰은 이해하기 어려운 인증 또는 속도 제한 동작을 유발합니다. 환경 변수를 해제하고 다시 로그인합니다.

`Copy Text`(텍스트 복사)

```
unset GITHUB_TOKEN GH_TOKEN
gh auth logout -h github.com
gh auth login -h github.com
```

**만료되거나 취소된 토큰**  
`gh auth status`에 토큰이 유효하지 않다고 표시될 수 있습니다. `gh auth login` 또는 `gh auth refresh`을 실행하고 새 자격 증명을 사용하도록 Orca을 다시 시작합니다.

**조직 SAML SSO**  
비공개 조직 저장소는 토큰에 대한 SSO 승인이 필요할 수 있습니다. GitHub 토큰 설정에서 조직의 SSO 승인 링크를 연 다음 다시 시도합니다.

**원격 또는 SSH 작업 트리**  
GitHub 인증은 **호스트별**입니다. 노트북에서 로그인해도 원격 시스템의 `gh`에 로그인되지 않습니다. 호스트에 SSH로 접속해 그곳에서 `gh auth login`을 실행하거나, 해당 환경에 대한 Orca의 원격 서버 GitHub 예산 보기를 사용합니다.

## [권한 및 리포지토리 오류](/orca-docs-ko/docs/github-errors/#permission-and-repository-errors) `Copy Anchor Link`(앵커 링크 복사)

| 증상 | 의미 |
| --- | --- |
| ‘rate limit’ 메시지가 없는 HTTP 403 | 토큰에 필요한 범위가 없거나 리소스를 볼 권한이 없습니다. |
| HTTP 404 / ‘could not resolve to a Repository’ | 저장소가 없거나 이름이 바뀌었거나 이 토큰에서 보이지 않습니다. |
| ‘resource not accessible by integration’ | App/token 유형으로 해당 작업을 수행할 수 없습니다. |

해결 방법:

- `gh api user`과 같은 사용자로 로그인한 브라우저에서 PR/repo을 열 수 있는지 확인합니다.
- `repo`를 포함하는 클래식 범위로 다시 인증합니다. 해당 기능을 사용한다면 `read:org` 및 `project`도 포함합니다.
- GitHub Enterprise에서는 `gh`가 해당 호스트 이름에 인증되어 있는지 확인합니다(`gh auth login --hostname …`).

## [네트워크 및 GitHub 장애](/orca-docs-ko/docs/github-errors/#network-and-github-outages) `Copy Anchor Link`(앵커 링크 복사)

시간 초과, ‘could not resolve host’ 또는 ‘GitHub is unreachable’ 메시지는 연결 문제를 의미합니다.

- [GitHub 상태](https://www.githubstatus.com/)를 확인합니다.
- VPN 또는 회사 프록시를 끄고 시도합니다.
- 원격 호스트에서는 `api.github.com`로 나가는 HTTPS 연결이 작동하는지 확인합니다.

## [GitHub CLI 누락](/orca-docs-ko/docs/github-errors/#github-cli-missing) `Copy Anchor Link`(앵커 링크 복사)

Orca에서 GitHub CLI를 사용할 수 없다고 표시하는 경우:

1. [`gh`](https://cli.github.com/)를 설치합니다.
2. 일반 터미널에서 `which gh`가 작동하는지 확인합니다.
3. Orca을 완전히 종료한 뒤 다시 열어 PATH를 일치시킵니다.
4. Windows에서는 Orca이 실행되는 환경과 같은 환경에 설치합니다(WSL 또는 네이티브).

## [GitHub 실패 시 Orca의 동작](/orca-docs-ko/docs/github-errors/#how-orca-behaves-when-github-fails) `Copy Anchor Link`(앵커 링크 복사)

- **속도 제한 또는 장애:** PR 및 `Checks`(검사) 패널은 UI를 비우는 대신 **마지막으로 확인된 상태**와 짧은 배너를 표시합니다.
- **심각한 인증 또는 권한 실패:** 로그인 또는 접근 권한을 수정하라는 명확한 빈 상태 또는 배너 문구를 표시합니다.
- **회로 차단기:** 주요 속도 제한 403이 발생하면 Orca은 앱의 반응성을 유지하고 상황을 악화시키지 않도록 해당 버킷(`core`, `search` 또는 `graphql`)에 대한 새 `gh` 프로세스 생성을 잠시 거부합니다.

## [GitHub API 예산 확인(Orca)](/orca-docs-ko/docs/github-errors/#check-github-api-budget-in-orca) `Copy Anchor Link`(앵커 링크 복사)

[`Settings → Git & review`(설정 → Git 및 검토)](/orca-docs-ko/docs/settings/)을 열고 `GitHub API budget`(API 예산)을 찾습니다.

- GitHub의 확인 요청에서 반환한 **REST, Search 및 GraphQL** 남은 횟수
- 제한 재설정을 기다린 뒤 새로 고침
- 원격 Orca 서버에서는 **서버 소유** `gh` ID에 대한 원격 고급 예산 보기를 사용합니다. 로컬 설정에는 데스크톱 클라이언트만 표시됩니다.

## [계속 해결되지 않는 경우](/orca-docs-ko/docs/github-errors/#still-stuck) `Copy Anchor Link`(앵커 링크 복사)

1.  Orca이 사용하는 것과 같은 machine/user에서 `gh pr view` 또는 `gh api user`으로 터미널에서 한 번 재현합니다.
2.  Orca의 분류된 오류 텍스트와 민감 정보를 제거한 `gh auth status` 출력을 복사하고 [Orca 로그](/orca-docs-ko/docs/troubleshooting/#logs)를 수집합니다.
3.  이 정보를 포함해 이슈를 등록하고 터미널의 `gh`도 같은 방식으로 실패하는지 설명합니다.

- [GitHub 이슈](https://github.com/stablyai/orca/issues)
- [Discord](https://discord.gg/fzjDKHxv8Q)

## [관련 문서](/orca-docs-ko/docs/github-errors/#related) `Copy Anchor Link`(앵커 링크 복사)

-   [호스팅된 검토, 이슈 및 Actions](/orca-docs-ko/docs/review/github/) — GitHub에 의존하는 PR 및 `Checks`(검사) 기능
-   [설정 참조](/orca-docs-ko/docs/settings/) — `Integrations`(통합) 및 `Git` 창
-   [사용량 및 속도 제한 추적](/orca-docs-ko/docs/agents/usage-tracking/) — GitHub API가 아닌 AI 제공자 제한(Claude/Codex)
-   [문제 해결 및 FAQ](/orca-docs-ko/docs/troubleshooting/) — 일반적인 Orca 문제
