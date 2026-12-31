---
title: "세션 복원"
sourceUrl: https://orca.dev/docs/model/session-restore
checkedAt: "2026-12-31T01:04:59.473Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca을 종료했다가 다시 열고 중단한 부분(작업 트리, 분할, 스크롤백, 포커스 탭)을 정확히 선택하세요.

Orca을 닫으면 다음 실행 시 열려 있는 모든 작업 트리, 모든 터미널 분할, 각 창의 스크롤백, 초점을 맞춘 탭 등 전체 작업 공간이 다시 수화됩니다. 어떤 지점에서 어떤 에이전트를 실행했는지 기억할 필요가 없습니다. 이것이 Orca의 작업입니다.

![Orca을 재시작해도 터미널, 분할 창, 스크롤백, 포커스된 탭을 포함한 세션이 그대로 복원됩니다.](/orca-docs-ko/assets/mirror/62d9ae8d02a8d5a60c6cb1cfddc5b9d701f83e3288542d3fb3d6c76eebf33c76.jpg)

Orca을 재시작해도 터미널, 분할 창, 스크롤백, 포커스된 탭을 포함한 세션이 그대로 복원됩니다.

## [복원되는 항목](/orca-docs-ko/docs/model/session-restore/#what-gets-restored) `Copy Anchor Link`(앵커 링크 복사)

-   **열려 있던 워크트리** — 사이드바에 열어 둔 모든 워크트리입니다.
-   **탭과 분할 창** — 중첩된 분할 창과 포커스된 탭을 포함한 워크트리별 창 레이아웃입니다.
-   **실행 중인 에이전트 프로세스** — 실행 중이던 에이전트는 Orca을 종료해도 계속 실행됩니다. 백그라운드 데몬이 PTY를 소유하므로 앱 창을 닫아도 작업 중인 Claude Code, Codex 또는 다른 에이전트 CLI가 종료되지 않습니다. 다음 실행 시 Orca은 같은 프로세스에 웜 재연결합니다. 대신 프로세스를 종료하려면 `Quit Completely...`(완전히 종료)를 사용합니다([복원이 실행되는 시점](/orca-docs-ko/docs/model/session-restore/#when-restore-runs) 참조).
-   **터미널 스크롤백** — Orca이 닫혀 있는 동안 생성된 출력을 포함한 각 터미널의 버퍼입니다.
-   **포커스된 워크트리와 탭** — Orca은 종료할 때 보던 화면으로 열립니다.

macOS와 Linux에서는 터미널 셸이 중지된 경우 Orca이 저장된 출력을 복원하고 그 아래에 새 프롬프트를 표시할 수 있습니다. 폴더 워크스페이스를 포함해 각 창은 재시작 전 마지막으로 이동한 디렉터리도 기억합니다.

## [복원되지 않는 항목](/orca-docs-ko/docs/model/session-restore/#what-doesnt-get-restored) `Copy Anchor Link`(앵커 링크 복사)

호스트가 작동하면 데몬이 죽기 때문에 재부팅, OS 업데이트, 커널 패닉, 하드 전원 끄기 등 전체 시스템을 중단시키는 모든 작업은 실행 중인 모든 에이전트를 종료합니다. 다음 실행 시 작업 트리, 탭, 분할 및 마지막으로 알려진 스크롤백이 다시 표시되지만 에이전트 프로세스 자체는 사라집니다. 계속 진행하려면 아무 탭에서나 에이전트를 다시 실행하세요.

Orca이 닫혀 있는 동안 데몬이 충돌하면 보유하고 있던 모든 세션에 동일한 효과가 있지만 다음 실행 시 레이아웃과 스크롤백이 계속 복원됩니다.

## [복원이 실행되는 시점](/orca-docs-ko/docs/model/session-restore/#when-restore-runs) `Copy Anchor Link`(앵커 링크 복사)

세션 복원은 실행할 때마다 작동합니다. 무엇이 복원되는지는 Orca을 종료할 때와 앱이 닫혀 있는 동안 **데몬**과 세션에 어떤 일이 발생했는지에 따라 달라집니다.

`Daemon survives → agents keep running:`(데몬이 살아남음 → 에이전트가 계속 실행됨:)

- `Cmd-Q`(앱 종료) — 일반적인 종료 방법입니다. 에이전트는 백그라운드에서 계속 작업합니다.
- `Auto-updater relaunch`(자동 업데이트 프로그램 다시 시작) — 업데이트를 설치하기 위해 Orca이 다시 시작됩니다. 에이전트는 영향을 받지 않습니다.
- `App crash`(앱 충돌) — Orca 자체가 충돌하는 경우 데몬은 다음 실행 시 웜 재연결을 위해 세션을 활성 상태로 유지합니다.

`Daemon dies → agents are gone, layout still restores:`(데몬이 죽고 에이전트가 사라지고 레이아웃이 계속 복원됩니다.)

- `Host reboot`(호스트 재부팅) — 노트북 다시 시작, OS 업데이트, 커널 패닉, 하드 전원 끄기. 작업 트리, 탭, 분할 및 마지막으로 지속되는 스크롤백은 다음 실행 시 계속해서 다시 나타납니다.

**종료 전에 세션을 중지한 경우 → 에이전트와 터미널 탭이 사라집니다.**

-   `Quit Completely...`(완전히 종료) — 확인하면 [`Settings → Terminal → Manage sessions → Kill all sessions`(설정 → 터미널 → 세션 관리 → 모든 세션 종료)]와 마찬가지로 Orca이 모든 터미널 탭을 닫고 해당 세션을 중지한 다음 종료됩니다. 프로젝트와 워크트리는 사이드바에 남지만 닫힌 터미널 탭은 다음 실행 시 복원되지 않습니다.

이 항목은 macOS의 Orca 메뉴에 있으며, Windows와 Linux에서는 애플리케이션 메뉴의 `File`(파일), 즉 제목 표시줄의 `···`(더 보기) 버튼 아래에 있습니다. macOS에서는 메뉴 막대 아이콘 메뉴, Windows에서는 트레이 아이콘 메뉴에서도 찾을 수 있습니다. 원격 호스트의 터미널 세션은 그곳에서 계속 실행될 수 있으며, 페어링된 Orca 서버가 닫기 요청을 받지 않았다면 해당 서버의 탭이 다시 나타날 수 있습니다. 이 컴퓨터의 세션을 중지할 수 없으면 Orca이 오류를 표시하고 열린 상태를 유지합니다.

새롭게 시작하다

깨끗한 상태를 원한다면 종료하기 전에 명시적으로 작업 트리를 닫으십시오. "새 세션에서 열기" 모드는 없습니다. Orca은 항상 복원됩니다. 닫힌 작업 트리는 닫힌 상태로 유지됩니다.

## [다음 단계](/orca-docs-ko/docs/model/session-restore/#next-steps) `Copy Anchor Link`(앵커 링크 복사)

-   [에이전트와 세션](/orca-docs-ko/docs/model/agents-sessions/) — 상태 점과 에이전트 세션의 수명 주기를 설명합니다.
-   [탭, 창 및 분할 레이아웃](/orca-docs-ko/docs/model/tabs-panes-splits/) — 복원할 레이아웃이 처음에 어떻게 구성되는지 설명합니다.
