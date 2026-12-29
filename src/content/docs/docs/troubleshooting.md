---
title: "문제 해결 및 FAQ"
sourceUrl: https://orca.dev/docs/troubleshooting
checkedAt: "2026-12-29T01:04:14.988Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

에이전트 시작, Codex 소켓 경로, 프로필 복구, SSH 및 WSL 터미널, GitHub CLI 오류, Windows RAM 누수, 로그 등 일반적인 Orca 문제를 해결합니다.

## [에이전트가 시작되지 않음](/orca-docs-ko/docs/troubleshooting/#agent-wont-start) `Copy Anchor Link`(앵커 링크 복사)

-   Orca 밖의 일반 터미널에서 에이전트 CLI를 실행합니다. 그곳에서도 실패하면 CLI 설치와 로그인을 확인합니다. Orca에서만 실패하면 아래 안내를 확인합니다.
-   CLI가 Orca이 인식하는 `PATH`에 있는지 확인합니다([`Settings → Agents`(설정 → 에이전트)](/orca-docs-ko/docs/settings/) 참조).
-   탭의 `Restart`(재시작) 칩을 사용해 봅니다.

## [Codex이 `path must be shorter than SUN_LEN`을 보고함](/orca-docs-ko/docs/troubleshooting/#codex-reports-path-must-be-shorter-than-sun_len) `Copy Anchor Link`(앵커 링크 복사)

Orca을 v1.4.212 이상으로 업데이트합니다. Codex 0.157 이상에서는 Orca이 관리하는 계정 홈의 백그라운드 데몬 소켓 경로가 너무 길 때 이 오류가 발생할 수 있습니다. 이제 Orca이 영향을 받는 홈을 자동으로 조정하므로 계정을 이동하거나 시스템의 `~/.codex/config.toml`을 편집할 필요가 없습니다. [Orca의 Codex](/orca-docs-ko/docs/agents/codex/)을 참조합니다.

## [Orca이 사용할 프로필 복사본을 물음](/orca-docs-ko/docs/troubleshooting/#orca-asks-which-profile-copy-to-use) `Copy Anchor Link`(앵커 링크 복사)

프로필의 JSON 및 SQLite 사본을 모두 읽을 수 있지만 내용이 다르면 Orca가 각 사본의 마지막 저장 시각을 표시합니다. 유지할 사본에 따라 **`Use SQLite (Recommended)`(SQLite 사용(권장))** 또는 **`Use JSON`(JSON 사용)**을 선택합니다. Orca가 선택 사항을 적용하고 재시작합니다. 먼저 사본을 확인해야 하면 **`Quit`(종료)**를 선택합니다. 다른 프로필 복구 오류에는 별도의 명령 지침이 계속 표시될 수 있습니다.

## [Diff 보기가 잘못 표시되거나 멈춤](/orca-docs-ko/docs/troubleshooting/#diff-view-looks-wrong--stuck) `Copy Anchor Link`(앵커 링크 복사)

- diff 도구 모음에서 새로 고침 아이콘을 클릭합니다. Orca은 작업 트리를 다시 읽습니다.
- 외부 `git` 작업(리베이스, 재설정)은 새로 고침 사이에 시작될 수 있습니다.

## [워크트리 생성 실패](/orca-docs-ko/docs/troubleshooting/#worktree-creation-fails) `Copy Anchor Link`(앵커 링크 복사)

- 시작 참조를 가져오지 못할 수 있습니다. 저장소에서 터미널을 열고 `git fetch origin`을 실행하세요.
- 대상 디렉터리에 이미 해당 분기에 대한 작업 트리가 있을 수 있습니다. 이를 삭제하거나 새 분기 이름을 선택하세요.

## [Orca CLI에 "command not found" 표시](/orca-docs-ko/docs/troubleshooting/#orca-cli-says-command-not-found) `Copy Anchor Link`(앵커 링크 복사)

[`Settings → General → Command line`(설정 → 일반 → 명령줄)](/orca-docs-ko/docs/settings/)에서 CLI를 등록합니다. macOS에서는 `orca`를 `/usr/local/bin`에 설치하며 `~/.local/bin`로 대체하는 경우는 `/usr/local/bin`가 존재하지 않을 때입니다. 해당 디렉터리가 셸의 `PATH`에 있는지 확인합니다. Windows에서 `orca`은 설치 프로그램이 `PATH`에 추가하는 네이티브 프로그램입니다.

## [SSH는 연결되지만 원격 터미널이 실패함](/orca-docs-ko/docs/troubleshooting/#ssh-connects-but-remote-terminals-fail) `Copy Anchor Link`(앵커 링크 복사)

-   SSH 호스트나 WSL 배포판에 처음 연결할 때 Orca은 관리 서버와 필요한 Node.js 버전을 설치합니다. 먼저 이 컴퓨터에서 다운로드하고 실패하면 호스트에서 다운로드합니다. 네트워크가 nodejs.org를 차단하면 오류의 `Use a Node.js mirror…`(Node.js 미러 사용…)를 사용하거나, `Settings → Advanced → Network → Node.js Download Mirror`(설정 → 고급 → 네트워크 → Node.js 다운로드 미러)를 `nodejs.org/dist`의 복사본으로 설정합니다. 또는 다른 컴퓨터에서 오류에 표시된 파일을 다운로드해 이 컴퓨터에서 오류가 알려 준 경로로 복사한 뒤 다시 연결합니다.
-   `Settings → SSH Hosts`(설정 → SSH 호스트)는 호스트가 실행하는 서버를 보여 주며, `Settings → Orca on your SSH hosts`(설정 → SSH 호스트의 Orca)에서는 서버를 업데이트·롤백·복구할 수 있습니다. [SSH 워크트리 → 관리형 Orca 서버](/orca-docs-ko/docs/ssh/#managed-orca-server)를 참조합니다.
-   관리 서버를 실행할 수 없는 호스트는 더 이상 이전 SSH 런타임으로 대체되지 않습니다. `Settings → SSH Hosts`(설정 → SSH 호스트)에 이유가 표시되고 해당 이유와 함께 연결이 실패합니다. 계속 연결하려면 이전 Orca 버전을 사용합니다.
-   v1.4.224에서 이어진 터미널은 계속 입력과 출력을 처리하지만 `orca` CLI는 없습니다. `orca` 명령을 사용하려면 같은 호스트에서 새 터미널을 엽니다.
-   일치하는 사전 빌드 `node-pty` 바이너리가 없는 Linux 호스트에서는 C/C++ 도구 체인(`make`, `g++`/`clang++`, `python3`)을 설치하고 다시 연결하여 Orca이 네이티브 모듈을 빌드하게 합니다([SSH 워크트리](/orca-docs-ko/docs/ssh/) 참조).

## [SSH 파일 작업은 되지만 `Download Folder`(폴더 다운로드)는 실패함](/orca-docs-ko/docs/troubleshooting/#ssh-works-for-files-but-not-download-folder) `Copy Anchor Link`(앵커 링크 복사)

폴더 다운로드에는 재귀 SFTP 전송이 필요합니다. 시스템 SSH 전용 연결에서는 파일 다운로드만 작동할 수도 있습니다. 대안으로 터미널에서 `tar`/`scp`를 사용합니다.

## [`Open in VS Code, Cursor, or Zed`(VS Code, Cursor 또는 Zed에서 열기)가 비활성화되거나 `Local only`(로컬 전용)로 표시됨](/orca-docs-ko/docs/troubleshooting/#open-in-vs-code-cursor-or-zed-is-disabled-or-local-only) `Copy Anchor Link`(앵커 링크 복사)

-   원격 Orca 서버의 활성 런타임이 아니라 SSH 워크트리를 사용합니다.
-   `Open in`(다음에서 열기) 명령을 여러 인자의 셸 명령이 아닌 VS Code/Insiders, Cursor 또는 Zed로 설정합니다.
-   호스트가 제거되었다면 SSH 대상을 새로 고칩니다.

## [Kerberos 로그인 실패](/orca-docs-ko/docs/troubleshooting/#kerberos-login-fails) `Copy Anchor Link`(앵커 링크 복사)

-   `klist`에 호스트 영역의 유효한 티켓이 표시되는지 확인합니다.
-   OpenSSH 구성에서 해당 호스트의 `GSSAPIAuthentication yes`를 확인한 다음 `Settings → Remote hosts`(설정 → 원격 호스트)에서 대상을 다시 가져오거나 다시 테스트합니다.

## [브라우저에 `browser_no_tab` 표시](/orca-docs-ko/docs/troubleshooting/#browser-says-browser_no_tab) `Copy Anchor Link`(앵커 링크 복사)

현재 작업 트리에 열린 탭이 없습니다. `orca browser tab create --url ...`로 탭을 열거나 브라우저 창을 직접 열어 원하는 페이지로 이동합니다.

## [성능 및 메모리](/orca-docs-ko/docs/troubleshooting/#performance--memory) `Copy Anchor Link`(앵커 링크 복사)

- 적극적으로 사용하지 않는 작업 트리를 닫습니다. 각 작업 트리는 파일 감시자를 활성 상태로 유지합니다.
- 많은 브라우저 탭이 있는 분할 레이아웃은 RAM을 가장 많이 사용하므로 필요하지 않은 브라우저를 닫습니다.

## [Windows: 어떤 앱도 사용하지 않는데 RAM이 사라짐](/orca-docs-ko/docs/troubleshooting/#windows-ram-disappears-but-no-app-is-using-it) `Copy Anchor Link`(앵커 링크 복사)

Orca 작업은 훅, `git status` 폴링, 에이전트 CLI처럼 수명이 짧은 프로세스를 많이 시작합니다. 결함이 있는 커널 드라이버가 종료되는 모든 프로세스의 참조를 유지하면 종료된 프로세스가 해제되지 않습니다. RAM은 Task Manager가 어떤 앱에도 귀속할 수 없는 커널 메모리로 빠져나가고 새 프로세스 시작이 느려지므로 Orca이 원인으로 지목되기 쉽습니다.

-   **빠른 확인:** `Task Manager → Details → PID`(작업 관리자 → 세부 정보 → PID) 열을 확인합니다. Windows는 해제된 프로세스의 PID를 재사용하므로 일반적으로 수만 단위에 머뭅니다. 프로세스 수는 정상인데 PID가 수십만 이상이면 종료된 프로세스가 쌓이는 상태일 수 있습니다. [RAMMap](https://learn.microsoft.com/en-us/sysinternals/downloads/rammap)의 `Page Table`(페이지 테이블)이 매우 큰 경우(일반적으로 수백 MB)도 징후입니다.
-   **알려진 원인 한 가지:** AMD 통합 GPU 드라이버 `amdkmdag.sys`(`31.0.24002.92`, Adrenalin 24.1.1에서 누수)입니다. OEM 패키지는 날짜상 더 최신이어도 누수가 있을 수 있으므로 실제 `amdkmdag.sys` 버전을 확인합니다. 테스트된 버전, 확인 스크립트, 우회 방법은 [#28293](https://github.com/stablyai/orca/issues/28293)을 참조합니다.
-   **해결:** AMD 자체 드라이버를 설치합니다(`32.0.21045.5002`에서 정상 동작 확인). MUX 스위치가 있는 노트북에서는 `Discrete GPU`(외장 GPU) 모드도 누수를 중지하지만 전력 사용량이 늘고 배터리 시간이 짧아집니다. 이 모드에서는 AMD `Auto-Detect`(자동 감지)가 iGPU를 찾지 못하므로 AMD 드라이버를 설치하기 전에 `Hybrid`(하이브리드)로 전환하고 재시작합니다.
-   **메모리 회수:** `Shut down`(종료)이 아니라 `Restart`(다시 시작)를 사용합니다. `Fast Startup`(빠른 시작)을 켜면 `Shut down`(종료)이 커널 상태를 보존하므로 누수된 메모리가 남습니다.

## [GitHub PR 패널/검사/`Tasks`(작업) 오류](/orca-docs-ko/docs/troubleshooting/#github-pr-panel--checks--tasks-errors) `Copy Anchor Link`(앵커 링크 복사)

속도 제한, 잘못된 `gh` 인증, 누락된 범위, 리포지토리 접근 문제는 모두 `Source Control`(소스 제어)과 PR `Checks`(검사) 패널에 표시됩니다. 전체 경우의 수는 **[GitHub 오류 문제 해결](/orca-docs-ko/docs/github-errors/)**을 참조합니다. 여기에는 `Settings`(설정)의 `GitHub API budget`(API 예산)이 정상으로 보여도 REST가 계속 차단될 수 있는 이유가 포함됩니다.

Orca가 GitHub CLI가 설치되지 않았다고 표시하지만 터미널에서 `gh` 명령이 작동한다면, `gh` 실행기가 `PATH`에서 멈췄을 가능성이 큽니다. Orca는 CLI가 없다고 보고하는 대신 멈춘 실행기를 지나 계속 검색하여 버전 검사를 통과한 사본을 사용합니다.

빠른 확인:

`Copy Text`(텍스트 복사)

```
gh auth status -h github.com
gh api user
gh api rate_limit --jq '.resources.core'
```

## [로그](/orca-docs-ko/docs/troubleshooting/#logs) `Copy Anchor Link`(앵커 링크 복사)

Orca은 사용자 데이터 폴더 안의 `logs` 폴더에 로그를 기록합니다. 버그를 신고할 때 이 로그를 첨부합니다.

-   macOS 로그: `~/Library/Application Support/Orca/logs`
-   Windows 로그: `%APPDATA%\Orca\logs`
-   Linux 로그: `~/.config/Orca/logs`

## [문제 신고](/orca-docs-ko/docs/troubleshooting/#reporting-issues) `Copy Anchor Link`(앵커 링크 복사)

-   `Send Feedback`(피드백 보내기)는 데스크톱 메뉴 막대가 아니라 워크스페이스 사이드바 아래쪽의 앱 내 `Help`(도움말), 즉 `?`(물음표) 메뉴에 있습니다. 실험적 App rail을 켠 경우 rail 아래쪽의 `Account`(계정) 또는 `Settings`(설정) 버튼으로 여는 메뉴에 있습니다. 제출 전에 스크린샷을 붙여 넣거나 끌어 놓거나 선택할 수 있습니다. 버그를 재현하기 어렵다면 [로그](/orca-docs-ko/docs/troubleshooting/#logs)를 첨부합니다.
-   `Report Crash...`(충돌 신고...)는 `Help`(도움말) 메뉴에 있습니다. macOS에서는 메뉴 막대에 있고, Windows와 Linux에서는 제목 표시줄의 Orca 로고 옆 `···`(더 보기) 버튼으로 여는 애플리케이션 메뉴에 있습니다.
-   [GitHub Issues](https://github.com/stablyai/orca/issues) — 버그 및 기능 요청
-   [Discord](https://discord.gg/fzjDKHxv8Q) — 실시간 도움
