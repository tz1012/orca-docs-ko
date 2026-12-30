---
title: "Orca이란 무엇입니까?"
sourceUrl: https://orca.dev/docs
checkedAt: "2026-12-30T01:03:35.465Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca은 격리된 git 워크트리에서 Claude Code, Codex, Gemini CLI 및 기타 코딩 에이전트를 나란히 실행하는 오픈 소스 데스크톱 IDE입니다.

Orca는 여러 AI 코딩 에이전트를 나란히 실행할 수 있는 오픈 소스 데스크톱 IDE입니다. 각 작업에는 전용 git 작업 트리, 전용 에이전트 세션(터미널 또는 지원 에이전트의 [Chat UI](/orca-docs-ko/docs/agents/native-chat/)), 선택적인 작업 트리별 브라우저 탭이 제공됩니다. 따라서 변경 사항을 스태시에 저장하거나 브랜치를 번갈아 전환하거나 문맥을 잃을 필요 없이 Claude Code, Codex, Cursor CLI, Antigravity 및 기타 지원 에이전트에 작업을 분산할 수 있습니다.

![Orca 메인 창: 워크트리 사이드바, 에이전트 터미널과 diff 보기가 있는 분할 창](/orca-docs-ko/assets/mirror/f0e43a8034b02e4c8c4637ae3f03f878c75fdb1c00a9d356fffdb544ac0868dd.jpg)

Orca 메인 창: 워크트리 사이드바, 에이전트 터미널과 diff 보기가 있는 분할 창

## [Orca로 할 수 있는 일](/orca-docs-ko/docs/#what-you-can-do-with-orca)`Copy Anchor Link`(앵커 링크 복사)

-   **격리된 브랜치에서 에이전트 병렬 실행** — 서로 다른 작업 트리의 에이전트 두세 개에 동일한 작업을 보내고 diff를 비교하여 가장 좋은 솔루션을 반영합니다.
-   **줄 단위 피드백으로 AI diff 검토** — 기준 참조와 비교하여 변경 사항을 확인하고 변경 구간에 인라인 주석을 추가한 뒤 하나의 수정 프롬프트로 모아 에이전트에 보냅니다.
-   **기존 구독 사용** — Claude Code, Codex, Cursor CLI, Gemini CLI 및 수십 가지 기타 CLI를 연결하여 한 번의 클릭으로 실행하고, 지원 제공업체의 사용량 추적 및 계정 전환 기능도 사용합니다.
-   **컴퓨팅 자원이 있는 곳에서 에이전트 실행** — 로컬 데스크톱, [SSH](/orca-docs-ko/docs/ssh/), [Remote Orca Server](/orca-docs-ko/docs/remote-servers/) 또는 일회용 [클라우드 VM](/orca-docs-ko/docs/ways-to-run/#4-cloud-vms-per-workspace-environments)에서 작업합니다.
-   **반복 작업을 봇에 위임** — 전용 메모리와 일정, Slack, GitHub 또는 Linear 커넥터를 갖춘 AI 팀원을 설정합니다. [봇 빠른 시작](/orca-docs-ko/docs/bots/)을 참조합니다.

## [Orca이 아닌 것](/orca-docs-ko/docs/#what-orca-is-not) `Copy Anchor Link`(앵커 링크 복사)

-   **모델 제공업체를 대체하지 않습니다.** Orca는 사용자가 이미 사용하는 에이전트 CLI를 기존 구독이나 API 키로 실행합니다.
-   **git을 대체하지 않습니다.** 각 작업 트리는 표준 git 작업 트리입니다. 언제든지 `cd` 명령으로 이동하여 일반 `git` 명령을 실행할 수 있습니다.
-   **호스팅 VPS가 아닙니다.** Orca는 기본적으로 사용자의 데스크톱에서 실행됩니다. 원격 컴퓨팅은 항상 사용자가 제어하는 머신과 클라우드 계정에서 실행됩니다.

## [다음 단계](/orca-docs-ko/docs/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   **[Orca 설치](/orca-docs-ko/docs/install/)** — macOS, Windows 또는 Linux용 Orca를 다운로드하고 업데이트를 구성합니다.
-   **[첫 3개 에이전트 세션](/orca-docs-ko/docs/first-session/)** — 빈 창에서 시작하여 세 에이전트를 병렬로 실행하고 diff를 검토한 뒤 풀 리퀘스트를 생성합니다.
-   **[Orca 실행 방법](/orca-docs-ko/docs/ways-to-run/)** — 로컬 데스크톱, SSH 대상, Remote Orca Server 및 클라우드 VM 중에서 선택합니다.
-   **[봇 빠른 시작](/orca-docs-ko/docs/bots/)** — 봇을 만들고 첫 작업을 할당한 다음 Slack, GitHub 또는 Linear에 연결합니다.
