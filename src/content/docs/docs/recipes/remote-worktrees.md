---
title: "SSH를 통해 원격 컴퓨터에서 작업"
sourceUrl: https://orca.dev/docs/recipes/remote-worktrees
checkedAt: "2026-12-31T01:04:59.473Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

SSH를 통해 원격 개발 장비, GPU 호스트 또는 클라우드 샌드박스에서 git 워크트리와 AI 코딩 에이전트를 실행하면서 Orca에서는 로컬로 편집하고 검토합니다.

SSH를 통해 원격 개발 머신, GPU 호스트 또는 클라우드 샌드박스에서 코딩 에이전트를 실행하면서 Orca의 편집기, diff 뷰어, 브라우저를 노트북에서 사용합니다. Orca는 원격 Git 저장소(원격 Git 작업 트리 포함)와 일반 원격 폴더(Git 없음)를 모두 지원합니다. 네 가지 컴퓨팅 모드를 비교하려면 [Orca 실행 방법](/orca-docs-ko/docs/ways-to-run/)을 참조합니다.

## [설정](/orca-docs-ko/docs/recipes/remote-worktrees/#setup) `Copy Anchor Link`(앵커 링크 복사)

1.  [`Settings → Remote hosts`(설정 → 원격 호스트)](/orca-docs-ko/docs/settings/#ssh)에서 호스트를 추가합니다(또는 `~/.ssh/config`에서 가져옵니다).
2.  **`Test`(테스트)**를 클릭하여 연결을 확인하고, 에이전트 CLI(Git 저장소를 여는 경우 `git`도 포함)가 원격 호스트에 설치되어 로그인되어 있는지 확인합니다.
3.  **`Add project`(프로젝트 추가)**를 클릭하고 SSH 대상을 호스트로 선택한 다음 원격 Git 저장소 또는 일반 원격 폴더를 선택합니다.

## [실행(Git 저장소)](/orca-docs-ko/docs/recipes/remote-worktrees/#run-git-repositories)`Copy Anchor Link`(앵커 링크 복사)

1.  작업 트리를 만들고 **`Run on`(실행 위치)**에서 SSH 대상을 선택합니다. Orca가 원격 호스트에서 `git worktree add`를 실행합니다.
2.  에이전트를 시작하면 해당 에이전트가 원격 머신에서 실행됩니다.
3.  파일을 인라인으로 편집하면 Orca가 저장 내용을 원격 파일 시스템으로 스트리밍합니다.
4.  평소처럼 노트북에서 diff를 검토하고 커밋하고 푸시합니다.

## [실행(일반 원격 폴더)](/orca-docs-ko/docs/recipes/remote-worktrees/#run-plain-remote-folders)`Copy Anchor Link`(앵커 링크 복사)

1.  설정 단계에서 추가한 원격 폴더 작업 공간을 엽니다(Git 작업 트리는 생성되지 않습니다).
2.  해당 작업 공간에서 에이전트를 시작합니다. 에이전트는 원격 머신에서 원격 폴더를 대상으로 실행됩니다.
3.  원격 파일을 인라인으로 찾아보고 편집합니다. Orca가 저장 내용을 원격 파일 시스템으로 스트리밍합니다. Git diff, 커밋, 푸시 작업은 Git 저장소에만 적용됩니다.

## [연결 끊김](/orca-docs-ko/docs/recipes/remote-worktrees/#disconnects) `Copy Anchor Link`(앵커 링크 복사)

노트북이 절전 모드에 들어가거나 Wi-Fi 연결이 끊겨도 에이전트는 원격 호스트의 관리형 Orca 서버에서 계속 실행됩니다. 다시 연결하면 Orca가 이전 터미널 화면 기록을 유지한 채 터미널을 다시 연결합니다.

## [다음 단계](/orca-docs-ko/docs/recipes/remote-worktrees/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [SSH 작업 트리](/orca-docs-ko/docs/ssh/) — 포트 포워딩, FIDO2/Kerberos 인증, 관리형 서버 업데이트, Windows SSH 호스트를 다룹니다.
-   [원격 Orca 서버](/orca-docs-ko/docs/remote-servers/) — 데스크톱, 모바일, 자동화를 위해 원격 머신 자체에서 전체 Orca 런타임을 실행해야 할 때 사용합니다.
