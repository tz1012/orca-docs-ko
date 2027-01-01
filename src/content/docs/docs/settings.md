---
title: "설정 참고"
sourceUrl: https://orca.dev/docs/settings
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

업데이트, 모양, 채팅, 터미널, 에이전트, MCP 서버, 브라우저, 음성, SSH, 플러그인, 단축키를 포함한 모든 Orca Settings 패널의 전체 참조입니다.

Settings는 패널별로 구성됩니다. `Cmd-,`를 누른 뒤 키워드를 입력하면 여기의 모든 설정을 검색할 수 있습니다. 이 문서의 기능별 페이지는 관련 패널로 직접 연결됩니다.

## [설정 파일](/orca-docs-ko/docs/settings/#settings-file)`Copy Anchor Link`(앵커 링크 복사)

Orca는 `~/.orca/settings.json`에 이식 가능한 환경설정을 보관합니다. 테마, 언어, 글꼴, 터미널, 편집기, diff, 탭, 확인 및 채팅 옵션이 포함됩니다. 모든 컴퓨터에서 같은 환경설정을 사용하려면 이 파일을 dotfiles에 넣거나 동기화합니다.

이 기능은 단계적으로 배포 중입니다. **`Settings`(설정) → `General`(일반)** 하단에 `settings.json`이 표시되지 않는다면 현재 사용 중인 Orca 버전에는 아직 이 파일이 적용되지 않습니다.

`Copy Text`(텍스트 복사)

```
{
  // Comments and trailing commas are fine.
  "appearance.theme": "dark",
  "terminal.fontSize": 14,
  "diff.defaultView": "side-by-side",
  "confirm.deleteWorkspace": false
}
```

-   **변경 사항은 양방향으로 반영됩니다.** 설정에서 환경설정을 변경하면 해당 줄이 업데이트되며 주석과 순서를 유지합니다. 파일을 편집하면 Orca가 실행 중일 때 변경 사항이 적용됩니다.
-   **줄이 없으면 Orca의 기본값이 적용됩니다.** Orca는 환경설정이 처음으로 기본값과 달라질 때 파일을 생성합니다.
-   **기존 환경설정은 자동으로 이전됩니다.** 파일이 이미 있는 경우 해당 파일의 값이 우선되며 Orca가 파일에 없는 환경설정을 추가합니다.
-   **심볼릭 링크가 작동합니다.** Orca는 링크를 유지한 채 이를 통해 저장합니다.
-   **문제가 발생해도 설정은 손실되지 않습니다.** 파일이 비어 있거나 오류가 있거나 읽기 전용이면 Orca는 이 컴퓨터의 마지막 환경설정을 유지하고, 가능해지는 즉시 새 변경 사항을 파일에 저장합니다. **`Settings`(설정) → `General`(일반)** 하단의 `settings.json` 상태 표시줄에 문제가 표시됩니다.
-   **일부 설정은 이 컴퓨터에 유지됩니다.** 계정, 비밀 정보, 폴더, 명령어, 환경 변수, 권한 및 실험적 기능입니다. Orca는 파일에서 이러한 설정을 무시합니다.

[모든 이름과 값](/orca-docs-ko/docs/settings/#settingsjson-names)을 참조합니다. 키보드 단축키는 같은 폴더의 `~/.orca/keybindings.json`에 저장됩니다.

설정 파일을 지원하지 않는 Orca 버전으로 되돌아가면 최신 환경설정을 사용해 시작하지만 파일은 업데이트하지 않습니다. 다시 업그레이드하면 파일의 값이 우선합니다.

## [일반](/orca-docs-ko/docs/settings/#general)`Copy Anchor Link`(앵커 링크 복사)

-   **`Command line`(명령줄)** — 셸 및 에이전트에서 사용할 수 있도록 번들 명령줄 도구를 등록합니다.
-   **`Update behavior`(업데이트 동작)** — **`General → Updates`(일반 → 업데이트)**에서 **`Off`(끄기)**, **`Check`(확인)** 또는 **`Install`(설치)**을 선택합니다. 저장된 환경설정이 없으면 Install이 기본값이며 기존 설정은 유지됩니다. Install은 지원되는 업데이트를 백그라운드에서 내려받고 macOS 및 AppImage에서는 종료 시 설치할 수 있습니다. Windows에서는 **`Restart to Update`(재시작하여 업데이트)**를 사용합니다. Off는 백그라운드 확인을 중지하지만 팀 정책에 따라 수동 확인은 계속 허용됩니다. [설치 → 업데이트](/orca-docs-ko/docs/install/#updates)를 참조합니다.
-   **`Updates`(업데이트)** — 업데이트를 확인하고 설치합니다. **`Update delay`(업데이트 지연)**는 릴리스 게시 후 제공까지 **`No delay`(지연 없음)**(기본값), 1일, 3일, 7일, 14일 또는 30일을 기다립니다. 보류된 업데이트는 사용할 수 있게 되는 시점이 표시됩니다. 기다리지 않고 확인하려면 **`Skip delay`(지연 건너뛰기)**를 선택합니다. 14일 또는 30일 지연을 설정하면 릴리스가 대상이 되기 전에 피드에서 사라질 수 있습니다. **`Check for Updates`(업데이트 확인)**를 보조 키와 함께 클릭합니다.

| 보조 키 | 효과 |
| --- | --- |
| **Shift+클릭** | 최신 **RC** 시험판을 포함합니다. |
| **Cmd+클릭**(macOS) / **Ctrl+클릭**(Windows/Linux) | 최신 **perf**\-tagged 시험판을 포함합니다. |
| **Option+클릭**(macOS만 해당) | 호환성 검사를 통과한 **검증된 로컬 macOS 빌드**를 선택합니다. 실패하면 `Could Not Use Local Build`(로컬 빌드를 사용할 수 없음)와 **`Choose Another Build`(다른 빌드 선택)**가 표시됩니다. |

-   **`Open in apps`(다음에서 열 앱)** — 작업 트리의 **`Open in`(다음에서 열기)** 메뉴에 표시할 앱을 선택합니다. VS Code/Insiders, Cursor, Zed에서는 SSH 작업 트리를 **`Remote SSH`(원격 SSH)**로 열 수 있으며 다른 편집기는 로컬 경로만 지원합니다.
-   **`UI zoom`(UI 확대/축소)** — 설치별 UI 배율입니다.
-   **`Default host for new worktrees`(새 작업 트리의 기본 호스트)** — **`Automatic`(자동)** 또는 저장된 로컬, SSH, WSL, Remote Orca Server 호스트를 선택합니다. 해당 호스트에 프로젝트가 설정되어 있으면 Orca가 **`Run on`(실행 위치)**에서 미리 선택합니다. 작업공간마다 호스트를 선택하려면 `Automatic`(자동)을 사용합니다.
-   **`Format on save`(저장 시 서식 지정)** — 기본적으로 꺼져 있습니다. 프로젝트별로 포매터와 포함 패턴을 구성한 뒤 켭니다. [Monaco 편집기 → 저장 시 서식 지정](/orca-docs-ko/docs/editing/monaco/#format-on-save)을 참조합니다.
-   **`Default Markdown view`(기본 Markdown 보기)** — Markdown 파일을 여는 방식을 선택합니다. [리치 Markdown 편집기](/orca-docs-ko/docs/editing/markdown/)를 참조합니다.
-   **`Editor font family`(편집기 글꼴 모음)** — 선택 사항입니다. 비워 두면 터미널 글꼴을 따르며 글꼴을 지정하면 파일 편집기와 diff에만 적용됩니다.
-   **`Wrap lines in the editor`(편집기 자동 줄 바꿈)** — 파일 편집기의 기본 줄 바꿈이며 기본적으로 켜져 있습니다. 파일 탭의 **`⋯`(더 보기)** 메뉴 또는 `Alt+Z`로 전환할 수 있습니다. **`Wrap lines in diffs`(diff 자동 줄 바꿈)**과는 별개입니다.
-   **`Minimap`(미니맵)** — 편집기 미니맵을 켜거나 끕니다.
-   **`Insert final newline`(마지막 줄 바꿈 삽입)** — 비어 있지 않은 파일에 마지막 줄 바꿈이 없으면 코드 편집기에서 저장할 때 추가합니다. 기본적으로 꺼져 있습니다.
-   **`Line endings`(줄 끝 문자)** — 새 파일과 아직 줄 바꿈이 없는 파일의 줄 끝을 `Auto`(자동), `LF`, `CRLF` 중에서 선택합니다. `Auto`(자동)는 파일 작업공간을 실행하는 시스템을 따르며 Linux, macOS, WSL에서는 LF, Windows에서는 CRLF를 사용합니다. 이미 줄 바꿈이 있는 파일은 기존 형식을 유지합니다.
-   **`Preview tabs`(미리 보기 탭)** — 기본적으로 켜져 있습니다. 끄면 한 번 클릭한 파일이 현재 미리 보기 탭을 대체하지 않고 각각 새 탭에서 열립니다.
-   **`Collapse unchanged lines`(변경되지 않은 줄 접기)** — 단일 파일 diff에서 긴 미변경 구간을 접고 주변 문맥 일부만 표시합니다. 전체 파일이 필요하면 구간을 펼칩니다. **`View all`(모든 변경 보기)**는 자체 접기 레이아웃을 유지합니다.

## [모양](/orca-docs-ko/docs/settings/#appearance)`Copy Anchor Link`(앵커 링크 복사)

-   **`Sidebar sections`(사이드바 섹션)** — `Projects`(프로젝트), `Bots`(봇), 통합 사이드바가 꺼져 있을 때는 실험적 `Threads`(스레드) 섹션을 표시하거나 숨깁니다. 최소 한 개의 섹션은 표시되어야 합니다. Threads 섹션이나 긴 Bots 목록을 드래그해 더 넓은 공간을 확보합니다.
-   테마, 강조 색상, 밀도를 설정합니다. 테마 선택기에서 이름으로 검색할 수 있습니다. 설치된 플러그인은 앱 및 터미널 테마를 선택기에 추가할 수 있으며, 앱 테마가 터미널 색상도 제공할 수 있습니다.
-   **`Interface font`(인터페이스 글꼴)** — UI의 글꼴 모음을 설정합니다.
-   **`Minimize to tray on close`(닫을 때 트레이로 최소화)** — Windows와 Linux에서 창을 닫아도 Orca를 시스템 트레이에서 계속 실행합니다. Linux에서 Orca가 트레이 호스트를 확인하지 못하면 창을 최소화합니다.
-   **`Resource manager`(리소스 관리자)**를 포함한 상태 표시줄 항목을 설정합니다. CPU/memory/sessions, 데몬 제어, 작업공간 디스크 검사를 표시하며, 페어링된 서버가 있으면 리소스 보기가 각 머신의 CPU와 메모리를 표시한 상태로 열립니다. 머신을 선택하면 워크스페이스와 프로세스를 확인할 수 있습니다.
-   **`Usage percentages`(사용량 백분율)** — 상태 표시줄 명단에 공급자 한도를 **`Used`(사용한 비율)** 또는 **`Remaining`(남은 비율)**으로 표시합니다. 기존 선택이 없으면 명단은 더 짧은 **`Compact`(간결하게)** 보기를 기본으로 사용하며 같은 선택기에서 **`Detailed`(자세히)**도 사용할 수 있습니다.
-   **`App Icon`(앱 아이콘)** — Dock과 창 전환기에 표시할 아이콘을 `Classic`(클래식), `Watercolor`(수채화), `Blue`(파란색) 중에서 순환 선택합니다.
-   **`Language`(언어)** — 기본 인터페이스 설정입니다. `System`(OS 설정 따름), English, 中文（简体）, 繁體中文（台灣）, 한국어, 日本語, Español, Français, Português (Brasil), Русский, Türkçe, Deutsch 중에서 선택합니다. UI가 영어인 상태에서도 Language를 찾을 수 있도록 Settings 검색은 “language”의 각 언어 표현(语言 / 語言 / 언어 / 言語 / Idioma / Langue / Язык / Dil / Sprache)도 일치시킵니다.

## [채팅](/orca-docs-ko/docs/settings/#chat)`Copy Anchor Link`(앵커 링크 복사)

이 컴퓨터에서 에이전트를 채팅으로 열지 **`Settings → Chat & voice`(설정 → 채팅 및 음성)** 또는 **`Settings → Agents`(설정 → 에이전트)**에서 선택합니다. [Remote Orca Server](/orca-docs-ko/docs/remote-servers/)의 Settings 페이지에는 이 설정이 없습니다. **`Open agents as`(에이전트 열기 방식)**에서 기본값을 **`Chat`(채팅)** 또는 **`Terminal`(터미널)**로 정하고, **`Installed`(설치됨)** 목록의 지원 에이전트 행마다 **`Chat | CLI`(채팅 | CLI)**를 개별 지정할 수 있습니다. 기존 사용자의 실행 선택과 기존 대화 형식은 유지됩니다. [Chat UI](/orca-docs-ko/docs/agents/native-chat/)를 참조하세요.

-   **`Behavior`(동작)** — 후속 메시지를 대기열에 넣을지, 보낼 때 스크롤 위치를 이동할지, 유휴 채팅 에이전트를 언제 중지할지, 재시작 후 작업 중이던 채팅을 재개할지, 사용량 제한에 걸린 채팅이 한도 재설정 후 자동으로 계속할지를 선택합니다. 새 세션의 권한 기본값은 **`Agents`(에이전트)**에서 설정합니다. 기존 채팅은 자체 모드를 유지합니다.
-   **`Background compaction`(백그라운드 압축)** — Codex, Claude, Pi 및 OpenCode 2.3.1 이상이 작업하는 동안 컨텍스트 요약을 미리 준비합니다. 채팅이 압축 전에 끝나더라도 준비된 요약은 사용량에 포함됩니다.
-   **`Claude Artifacts`(아티팩트)** — 기본적으로 꺼져 있습니다. 이 기능을 켜면 Claude이 claude.ai에 게시할 수 있으며 모든 Claude 요청에 컨텍스트와 사용량을 추가합니다. 설정은 에이전트를 실행하는 호스트에 속하며 다음에 Claude 에이전트를 시작할 때 적용됩니다. `CLAUDE_CODE_ARTIFACT` 값을 Claude에 대해 **`Settings → Agents`(설정 → 에이전트)**에서 설정하면 이 스위치를 재정의합니다. 셸에서 상속된 값은 스위치를 재정의하지 않습니다.
-   **`Agents`(에이전트)** — 지원되는 각 에이전트에서 `Chat`(채팅) 또는 `CLI`를 선택합니다. 선택 사항은 CLI, 오케스트레이션 및 전달된 휴대전화 실행을 포함해 이 데스크톱에서 시작하는 작업에 적용됩니다. Antigravity의 채팅 런타임이 설치되어 있지 않으면 해당 행에 **`Install`(설치)**이 표시됩니다. **`Remove`(제거)**는 실행 중인 채팅을 중지하고 런타임을 제거하지만 채팅 기록은 유지합니다.
-   **`Appearance`(모양)** — 미리보기와 설치된 글꼴 제안이 있는 채팅 **`Font family`(글꼴 모음)**, 픽셀 단위의 **`Text size`(텍스트 크기)**와 **`Code text size`(코드 텍스트 크기)**, **`Line height`(줄 높이)**, **`Width`(너비)** 및 **`Contrast`(대비)**를 선택합니다. **`Match terminal interface`(터미널 인터페이스와 일치)**를 켜면 전체 채팅에 터미널 글꼴과 색상을 사용하고 이후 터미널 테마 변경과도 동기화합니다. 이 옵션을 켜면 글꼴과 크기 컨트롤이 비활성화됩니다. **`Reset chat appearance`(채팅 모양 초기화)**는 기본값을 복원합니다.
-   **`Inline visuals`(인라인 시각 자료)** — 에이전트가 답변 안에 차트, 다이어그램 및 목업을 표시할 수 있게 합니다. 새로 시작한 채팅에 적용됩니다.
-   **`Chat names`(채팅 이름 지정)** — 기본적으로 새 채팅은 자체 에이전트와 계정을 사용해 이름을 생성합니다. **`Advanced`(고급)**에서 다른 이름 지정 에이전트를 선택할 수 있으며, 이전에 저장한 이름 지정 명령과 인수도 계속 작동합니다.

## [Git](/orca-docs-ko/docs/settings/#git)`Copy Anchor Link`(앵커 링크 복사)

-   기본 기준 참조 확인 방식을 설정합니다.
-   커밋 서명 옵션을 설정합니다.
-   외부 Git 도구에서 사용할 편집기를 설정합니다.
-   **`Automatically rename branches and worktrees`(브랜치 및 작업 트리 자동 이름 변경)** — 에이전트가 작업을 시작하면 Orca가 생성한 생물 이름 브랜치의 이름을 변경합니다.
-   **`GitHub API budget`(해당 API 예산)** — 로컬 `gh` CLI의 남은 REST(core), Search, GraphQL 할당량을 표시합니다. PR 검사나 Tasks 갱신이 멈췄을 때 유용합니다. [GitHub 오류 문제 해결](/orca-docs-ko/docs/github-errors/)을 참조하세요. 수치가 정상인데도 GitHub가 실시간 호출을 제한하는 경우에 대한 설명이 포함됩니다.

## [터미널](/orca-docs-ko/docs/settings/#terminal)`Copy Anchor Link`(앵커 링크 복사)

-   글꼴, 테마, 커서 모양, 안쪽 여백을 설정합니다.
-   **`Bold text in bright colors`(굵은 텍스트를 밝은 색으로 표시)** — **`Rendering`(렌더링)**에서 끄면 굵은 텍스트를 일반 ANSI 색상으로 그립니다. 기본적으로 켜져 있습니다.
-   Ghostty 설정을 가져옵니다.
-   Warp 테마 가져오기 — **`Import from Warp`(Warp에서 테마 가져오기)**로 OS별 Warp 테마 폴더를 자동으로 찾아 YAML 테마를 가져오거나, **`Import from YAML`(YAML에서 가져오기)**로 Warp 형식 테마 파일이 있는 임의 폴더에서 가져옵니다.
-   macOS 일본어 키보드에서 JIS Yen(¥)을 Backslash(\\)로 바꿉니다.
-   **`Terminal shell / Default shell`(터미널 셸 / 기본 셸)** — 새 로컬 터미널 탭의 기본 셸을 선택합니다. 비워 두면 시스템 기본값을 사용합니다. Windows에서는 사용할 수 있는 경우 PowerShell, Command Prompt, WSL도 제공됩니다. 사용자 지정 Unix 셸은 **`Advanced → Shell arguments / Custom args`(고급 → 셸 인수 / 사용자 지정 인수)**에서 **`\-l (default)`(기본 인수)**를 유지하거나 대체 인수를 한 줄에 하나씩 입력합니다. 비어 있으면 인수를 전달하지 않습니다. [시작 파일 및 인수 제한](/orca-docs-ko/docs/terminal/#macos-and-linux-shell)을 참조하세요.
-   **`Predict typing in remote terminals`(원격 터미널에서 입력 예측)** — 호스트가 에코하기 전에 원격 터미널의 예측 입력을 표시하도록 선택합니다. `Auto`(자동) 또는 `Always`(항상)를 선택하고 필요하면 호스트별로 재정의하며 예측 텍스트 스타일을 지정합니다. [예측 입력](/orca-docs-ko/docs/terminal/#predictive-typing-on-remote-terminals)을 참조하세요.
-   **`Maximum running terminals`(최대 실행 터미널 수)** — **`Advanced`(고급)**에서 컴퓨터별 한도를 설정합니다. 기본값은 시스템 터미널 한도의 절반이며 최대 4096입니다. Orca가 시스템 한도를 읽지 못하면 256입니다. 변경해도 실행 중인 터미널은 닫히지 않습니다. 갱신 후 새 터미널을 열어 새 터미널 호스트를 사용합니다. 오래된 원격 서버는 한도를 바꾸기 전에 업데이트해야 합니다.
-   **`Allow clipboard writes (OSC 52)`(클립보드 쓰기 허용(OSC 52))** — **기본적으로 켜져 있습니다.** Zellij, tmux, Neovim, fzf, Grok 등이 SSH를 포함한 PTY를 통해 시스템 클립보드에 쓰도록 허용합니다. 이전의 제한 동작을 원하면 끕니다.

## [`Quick Commands`(빠른 명령)](/orca-docs-ko/docs/settings/#quick-commands)`Copy Anchor Link`(앵커 링크 복사)

-   저장된 터미널 명령과 에이전트 프롬프트 사전 설정을 전역 또는 프로젝트 범위로 관리합니다. 각 행에는 명령 본문 복사 컨트롤이 있습니다.
-   범위 필터로 명령 목록을 검토하고 편집합니다. 같은 목록이 [모바일 컴패니언](/orca-docs-ko/docs/mobile/)과 동기화됩니다.
-   원격 또는 다중 호스트 구성에서는 명령을 소유한 Orca 호스트별로 묶고 **`Saved on`(저장 위치)**을 표시합니다. 호스트 소유권은 Global/Project 범위 및 명령 실행 위치와 별개입니다. [터미널 → Quick Commands](/orca-docs-ko/docs/terminal/#quick-commands)를 참조하세요.

## [에이전트](/orca-docs-ko/docs/settings/#agents)`Copy Anchor Link`(앵커 링크 복사)

-   `Installed agents`(설치된 에이전트) — 검색된 CLI를 활성화하거나 비활성화해 실행 메뉴에 사용할 에이전트만 표시합니다.
-   **`Default agent`(기본 에이전트)** — **`New agents`(새 에이전트)**에서 선택한 호스트의 새 세션에 사용할 `Auto`(자동), `Blank Terminal`(빈 터미널) 또는 설치된 에이전트를 선택합니다.
-   **`Agent CLI updates`(에이전트 CLI 업데이트)** — 에이전트 CLI의 정기 업데이트 확인을 Orca 업데이트와 별도로 제어합니다. 기본적으로 켜져 있습니다.
-   **`Auto-update`(자동 업데이트)** — 기본적으로 Orca는 macOS와 Linux의 네이티브 Claude Code 설치 업데이트를 Claude가 유휴 상태일 때 설치하고, 다른 에이전트와 설치에는 알림을 제공합니다. 저장한 선택과 팀 정책이 우선하며 `Settings`(설정)에서 알림 방식으로 전환할 수 있습니다.
-   **`Per-agent launch defaults`(에이전트별 실행 기본값)** — 에이전트 바이너리 경로나 이름을 재정의하고 기본 **`Command`(명령)**, **`Arguments`(인수)** 및 환경을 편집합니다. 구조화된 네이티브 채팅도 저장된 명령과 인수를 사용합니다. 이 실행 설정은 작업공간 자체 호스트에서 편집하므로 원격 또는 SSH 작업공간은 이를 실행하는 컴퓨터의 설정을 사용합니다.
-   **`Permissions`(권한)** — 새 터미널 및 구조화 채팅 세션에 **`Ask for approval`(승인 요청)**, **`Approve for me`(대신 승인)** 또는 **`Full access`(전체 액세스)**를 선택합니다. Approve for me는 지원되는 에이전트(Claude, Claude Agent Teams 및 Codex)가 일상적인 작업을 자체적으로 승인하도록 허용합니다. 이 설정을 선택하면 **`Agents without Approve for me`(대신 승인 미지원 에이전트)**에서 이를 지원하지 않는 에이전트에 대해 **`Full access`(전체 액세스)** 또는 **`Each agent's own settings`(각 에이전트 자체 설정)**를 선택합니다. 기존 채팅은 현재 모드를 유지하고 사용자 지정 실행 인수가 있는 에이전트는 인수를 사전 설정으로 대체할 때까지 해당 설정을 유지합니다.
-   **`Automatically trust folders for agents`(에이전트용 폴더 자동 신뢰)** — 기본적으로 켜져 있어 코딩 에이전트가 에이전트별 폴더 신뢰 프롬프트에서 멈추지 않고 추가한 저장소에서 시작합니다. 여기에서 전역으로 끄거나 신뢰하지 않는 저장소에서 에이전트를 시작하기 전에 해당 저장소 설정의 **`Let agents ask`(에이전트가 묻도록 허용)**을 선택합니다. [Codex의 Orca](/orca-docs-ko/docs/agents/codex/) 및 [지원되는 에이전트](/orca-docs-ko/docs/agents/supported/)를 참조합니다.
-   **`Share Codex history across accounts`(계정 간 해당 항목 기록 공유)** — 기본적으로 켜져 있습니다. Orca에서 관리하는 계정의 기록도 `~/.codex`에 표시됩니다. Codex CLI 로그인으로 돌아갈 때 해당 기록을 확인할 수 있습니다. 계정은 다음 실행 전에 공유 대화 저장소로 마이그레이션되므로 첫 실행이 지연될 수 있으며 사용 중인 계정은 나중에 마이그레이션됩니다. 공유를 꺼도 이미 공유된 기록은 그대로 남고, 공유가 켜져 있을 때 시작한 긴 대화를 재개하려면 공유를 활성화해야 합니다. 오래된 SSH 또는 WSL 호스트는 이 설정을 사용하기 전에 업데이트해야 합니다.
-   **`Separate server per Codex terminal`(터미널별 별도 서버)** — **기본적으로 켜져 있습니다**. Orca의 상태와 탭 닫기 동작을 Codex 탭에서 정확하게 유지합니다. 끄면 Codex의 공유 서버와 에이전트 개요를 사용합니다. 새 터미널에 적용됩니다. 함께 제공되는 **`Warn about shared Codex servers`(공유 서버 경고)** 알림은 직접 시작한 Codex이 서버를 공유할 때 나타납니다. [Codex의 Orca](/orca-docs-ko/docs/agents/codex/)를 참조합니다.
-   에이전트별 시작 훅입니다.
-   **`Agent status hooks`(에이전트 상태 훅)** — Orca에 작업 중, 대기 중, 완료 상태를 표시합니다. 전환은 Windows WSL 훅 릴레이를 포함해 앱을 다시 시작하지 않아도 적용됩니다. CLI: `orca agent hooks on|off|status`.
-   **`Keep computer awake`(컴퓨터 깨우기 유지)** — **`On`(켜기)**은 계속 깨어 있게 하고, **`Agent`(에이전트)**는 에이전트가 작업 중일 때 깨어 있게 하며, **`Off`(끄기)**는 비활성화합니다. 같은 컨트롤은 데스크톱 상태 표시줄의 **`Keep computer awake`(컴퓨터 절전 방지)**(커피 아이콘)에도 있습니다. 페어링된 웹 클라이언트에서는 숨겨집니다.
-   **`Keep the screen on`(화면 켜기 유지)** — 기본적으로 꺼져 있어 컴퓨터가 깨어 있는 동안에도 화면이 꺼지고 잠길 수 있습니다. 잠긴 화면이 SSH 에이전트를 잠그는 비밀번호 관리자처럼 에이전트 작업을 방해하거나, 배터리로 작동하며 덮개를 닫은 MacBook이 외부 디스플레이와 함께 절전 모드로 들어가는 경우 켭니다. Modern Standby를 사용하는 Windows PC와 systemd 257 미만의 Linux 시스템은 화면이 꺼지면 절전 모드로 들어갈 수 있으므로 Orca은 컴퓨터를 깨워 두는 동안 항상 화면도 켜 둡니다. 커피 메뉴에서도 설정할 수 있습니다.
-   **`Skill freshness`(스킬 최신 상태)** — `Agents`(에이전트) 패널과 스킬 카드에는 계속 전체 상태가 표시됩니다. 사이드바 탐색에는 조치가 필요한 스킬만 배지로 표시됩니다(**`Update available`(업데이트 있음)**, **`Needs attention`(확인 필요)** / 검토). 정상, 로딩 중 및 선택적 미설치 행은 조용히 유지됩니다. 대화상자에서 **`Update`(업데이트)**를 사용하면 터미널 없이 전역 스킬을 백그라운드에서 새로 고칩니다. 진행 상황은 상태 표시줄에 나타나며 대화상자를 닫아도 실행이 취소되지 않습니다. [Orca 스킬](/orca-docs-ko/docs/cli/skills/#keep-skills-up-to-date)을 참조합니다.

## [MCP 서버](/orca-docs-ko/docs/settings/#mcp-servers)`Copy Anchor Link`(앵커 링크 복사)

-   호스트마다 MCP 서버 목록 하나를 사용합니다. 서버를 한 번 추가하고 한 번 로그인한 뒤 사용할 에이전트와 작업공간을 선택합니다. 변경 사항은 새 세션에 적용됩니다. [MCP 서버](/orca-docs-ko/docs/agents/mcp-servers/)를 참조하세요.

## [AI 공급자 계정](/orca-docs-ko/docs/settings/#ai-provider-accounts)`Copy Anchor Link`(앵커 링크 복사)

-   공급자별로 저장 계정을 선택적으로 사용합니다(Claude, Codex, OpenCode, Devin, Antigravity 및 GLM Coding Plan). 저장된 계정이 없으면 Orca는 기존 로그인 정보를 사용합니다. 공급자별 계정 목록을 검색하고 활성 배지를 확인해 현재 계정을 찾습니다. Linux에서 저장된 자격 증명을 암호화할 수 없는 경우 여기에 경고를 표시합니다.
-   **Claude** 및 **Codex** — **`Add Claude account`(계정 추가)** 또는 **`Add Codex account`(계정 추가)**로 별도의 격리된 계정에 로그인합니다. 계정 전환은 새 세션에 적용됩니다. 각 Claude 계정은 자체 구성 폴더를 유지하며, 기본 브라우저에서 이미 다른 Claude 이메일로 로그인한 경우 계정을 추가할 때 **`Copy sign-in link instead`(대신 로그인 링크 복사)** 옵션을 제공합니다. [Codex 계정 실시간 전환](/orca-docs-ko/docs/agents/codex-hot-swap/)을 참조합니다.
-   **Antigravity** — **`Save`(저장)**는 현재 `agy` 로그인을 기억하며 **`Switch`(전환)**는 컴퓨터의 공유 `agy` 로그인을 해당 계정으로 다시 전환합니다. 한 번에 하나의 계정을 사용하며 계정 사이를 전환합니다. Google 로그인으로 Antigravity 채팅은 같은 `agy` 계정을 사용합니다. Antigravity 행에는 채팅 런타임 설치 상태도 표시되며 해당 호스트에 런타임을 설치하거나 제거할 수 있습니다. [Antigravity 계정](/orca-docs-ko/docs/agents/antigravity-accounts/)을 참조합니다.
-   **자동 계정 전환** — **`Accounts`(계정)**에서 **`Switch accounts automatically`(자동으로 계정 전환)**를 켜고 확인 절차에 동의합니다. 에이전트가 확인된 사용량 한도에 도달하면 Orca가 해당 호스트의 다음 사용 가능한 저장 계정을 선택하고 지원되는 Codex 터미널과 워커를 해당 계정으로 다시 시작할 수 있습니다. [사용량 추적](/orca-docs-ko/docs/agents/usage-tracking/)을 참조합니다.
-   **`OpenCode Go session cookie`(Go 세션 쿠키)** — Go 요청 한도를 표시하려면 `opencode.ai`의 전체 Cookie 헤더(`__Host-console_session` 포함)를 붙여 넣습니다. `auth` 쿠키만으로는 충분하지 않습니다.

## [브라우저](/orca-docs-ko/docs/settings/#browser)`Copy Anchor Link`(앵커 링크 복사)

-   프로필을 관리합니다([브라우저 사용 프로필](/orca-docs-ko/docs/browser/profiles/) 참조).
-   **`Passwords`(비밀번호)** — 저장 로그인을 켜고 관리하거나 가져옵니다. [비밀번호 관리자](/orca-docs-ko/docs/browser/overview/#password-manager)를 참조합니다.
-   **`Extensions`(확장 프로그램)** — 로컬 브라우저 프로필에서 Chrome Web Store 확장 프로그램을 활성화합니다. [작업 트리별 브라우저 → Chrome 확장 프로그램](/orca-docs-ko/docs/browser/overview/#chrome-extensions)을 참조합니다.
-   **`Default zoom`(기본 확대/축소)** — 새 브라우저 탭에 적용할 확대 수준입니다. Cmd-휠로 조정한 탭별 값은 별도로 기억합니다.
-   Design Mode 기본값을 설정합니다.
-   Devtools 사용을 선택합니다.
-   **`Remote server workspaces`(원격 서버 작업공간)** — 새 페어링 런타임 브라우저 페이지를 이 데스크톱에서 렌더링하려면 **`This device`(이 장치)**를, 서버에서 렌더링하려면 **`Server (streamed)`(서버에서 스트리밍)**을 선택합니다. 트래픽은 항상 원격 서버를 통하며 새 페이지에만 적용됩니다. [작업 트리별 브라우저 → 원격 작업공간](/orca-docs-ko/docs/browser/overview/#remote-workspaces)을 참조합니다.
-   **`SSH workspaces`(SSH 작업공간)** — 브라우저 트래픽과 DNS를 각 작업공간의 SSH 호스트를 통해 보냅니다. 이 장치에서 탐색하려면 끕니다.
-   **`Link routing`(링크 라우팅)** — 터미널, Markdown, 편집기의 http(s) 링크를 Orca 브라우저 또는 시스템 브라우저에서 엽니다. 하위 **`Hold Shift to open in your web browser`(Shift를 누른 채 웹 브라우저에서 열기)** 스위치(링크가 시스템 브라우저에서 열리면 **`Hold Shift to open in Orca`(Shift를 누른 채 열기)**)를 사용하면 한 번의 클릭에 한해 기본값을 반대로 적용합니다(`⇧⌘-click` / `Shift+Ctrl+click`). [작업 트리별 브라우저](/orca-docs-ko/docs/browser/overview/#link-routing)를 참조합니다.
-   **`File and URL link clicks`(파일 및 URL 링크 클릭)** — 일반 URL 클릭 시 작업 메뉴를 열지, 바로 열지, 보조 키를 요구할지 선택합니다. 가운데 클릭의 URL 동작은 별도로 설정합니다.
-   **`Default search engine`(기본 검색 엔진)** — 브라우저 주소 표시줄 또는 [새 탭 검색창](/orca-docs-ko/docs/model/quick-open/#new-tab-omnibox)에 URL이 아닌 텍스트를 입력할 때 사용합니다.

## [아티팩트](/orca-docs-ko/docs/settings/#artifacts)`Copy Anchor Link`(앵커 링크 복사)

-   **Orca 계정** — 공유 파일을 게시하고 관리하려면 로그인합니다. Orca Relay와 같은 계정 계열을 사용합니다.
-   **`Allow publishing public artifact links`(공개 아티팩트 링크 게시 허용)** — **새 프로필에서는 기본적으로 켜져 있습니다.** 이 기본값 이전에 만든 프로필은 기존 설정을 유지합니다. 장치 전체에 적용되는 설정이며, 켜면 사용자, 에이전트, 이 컴퓨터의 `orca` CLI가 최대 **10 MiB**의 HTML/Markdown를 업로드하고 공개 보기 링크를 만들 수 있습니다. 꺼도 기존 링크는 삭제되지 않습니다.
-   **`Show artifacts button`(아티팩트 버튼 표시)**/사이드바 바로 가기 — Artifacts 목록을 열어 계정 소유 링크를 검색, 미리 보기, 복사, 삭제합니다. 필터와 정렬 가능한 열을 사용하거나 여러 항목을 선택해 한꺼번에 삭제합니다.
-   **`Deleting an artifact`(아티팩트 삭제)** — **`General → Confirmations`(일반 → 확인)**에서 공개 링크를 끊기 전에 확인을 요청할지 설정합니다.
-   열린 로컬 HTML 페이지나 Markdown 편집기에서 **`Share as artifact`(아티팩트로 공유)**를 사용하거나 `orca artifacts …`를 사용합니다. [CLI 참조 → 아티팩트](/orca-docs-ko/docs/cli/reference/#artifacts)를 확인하세요.

## [통합](/orca-docs-ko/docs/settings/#integrations)`Copy Anchor Link`(앵커 링크 복사)

-   GitHub — Orca를 실행하는 컴퓨터의 `gh` CLI 로그인을 사용합니다. [Remote Orca Server](/orca-docs-ko/docs/remote-servers/)에서는 서버에서 `gh auth login`를 실행합니다. 승인하거나 취소할 Orca OAuth 앱은 없습니다. `repo`, `read:org`, `project` 범위가 필요합니다. [GitHub 오류 문제 해결](/orca-docs-ko/docs/github-errors/)을 참조하세요.
-   Linear API 토큰을 설정합니다.
-   Jira — Cloud는 이메일과 API 토큰을, 자체 호스팅 Server/Data Center는 PAT 또는 username/password를 사용합니다. [Jira 항목 서랍](/orca-docs-ko/docs/review/jira/)을 참조하세요.
-   Bitbucket Cloud — **`Connect`(연결)**에서 기본 **`Email & API token`(이메일 및 API 토큰)** 또는 **`Access token`(액세스 토큰)**을 사용합니다. Orca는 저장 전에 자격 증명을 확인합니다. `ORCA_BITBUCKET_*` 환경 변수가 우선하며 Connect/Disconnect를 숨깁니다. 저장된 자격 증명은 이 컴퓨터에 남습니다. [Remote Orca Server](/orca-docs-ko/docs/remote-servers/)에서는 서버에 환경 변수를 설정합니다. [호스팅된 리뷰](/orca-docs-ko/docs/review/github/)를 참조하세요.
-   MiniMax — MiniMax CLI의 로컬 사용량과 한도 추적을 켜려면 `platform.minimax.io/console/usage`에서 가져온 MiniMax 세션 쿠키를 붙여 넣습니다. 선택적 그룹 ID 및 사용량 모델 필드는 쿠키에서 선택한 기본값을 재정의합니다.

## [알림](/orca-docs-ko/docs/settings/#notifications)`Copy Anchor Link`(앵커 링크 복사)

-   Settings 호스트 선택기에서 페어링된 서버를 선택해 휴대전화 푸시를 포함하여 해당 서버가 에이전트와 터미널에 보내는 알림을 확인하고 변경합니다. 오래된 서버는 이 설정을 편집하기 전에 업데이트해야 합니다. 로컬 소리와 컴퓨터별 컨트롤은 이 컴퓨터에 적용됩니다. [알림 및 받은 편지함](/orca-docs-ko/docs/notifications/#per-machine)을 참조하세요.
-   **`Agent task complete`(에이전트 작업 완료)** — 시스템 알림, 소리 또는 칩을 선택합니다.
-   범주별 사용자 지정 데스크톱 알림 소리를 설정합니다.
-   **`Machines`(컴퓨터)** — 이 컴퓨터에서 알림을 표시할 수 있는 컴퓨터(이 컴퓨터, SSH 대상, 페어링된 Orca Server)를 선택합니다. 페어링된 서버의 전환은 서버를 통해 접근하는 작업에도 적용됩니다. 새로 추가한 컴퓨터는 계속 알림을 보냅니다. [알림 및 받은 편지함](/orca-docs-ko/docs/notifications/#per-machine)을 참조하세요.
-   PR 검사 실패 알림을 설정합니다.
-   업데이트 가능 알림을 설정합니다.

## [음성](/orca-docs-ko/docs/settings/#voice)`Copy Anchor Link`(앵커 링크 복사)

-   **`Dictation`(받아쓰기)** — 마이크 권한이 필요하며 macOS에서는 Privacy & Security가 열릴 수 있습니다. 사용 가능한 모델이 선택되지 않았으면 Voice가 해당 언어의 온디바이스 모델을 제안합니다. **`Set up`(설정)**은 모델을 선택해 다운로드하고 마이크 권한을 요청한 뒤 받아쓰기를 켭니다. 기존 로컬 모델 다운로드는 업데이트가 필요할 수 있습니다. 오프라인 받아쓰기를 사용하기 전에 Voice 설정이나 받아쓰기 칩에서 업데이트를 시작하세요.
-   **`Microphone`(마이크)** — 받아쓰기에 사용할 입력 장치를 선택합니다. 기본값은 시스템 마이크입니다. OS 기본 장치를 사용하지 않으려면 헤드셋 같은 특정 장치를 선택합니다. 선택한 마이크가 분리되거나 없으면 Orca가 시스템 기본값으로 대체하고 작업을 막지 않는 알림을 표시합니다.
-   **`Test`(테스트)** — 마이크 샘플을 녹음하고 재생합니다. 음성 모델이 준비되면 Orca가 전사문도 표시합니다.
-   **`Stop after silence`(무음 후 중지)** — **`Voice → Input`(음성 → 입력)**에서 30초, 1분, 2분, `Off`(끔) 중 하나를 선택합니다. 받아쓰기가 중지되어도 Orca가 캡처한 텍스트를 유지합니다.
-   **`Mode`(모드)** — **`Toggle`(전환)**은 단축키를 눌러 start/stop 동작을 수행하고, **`Hold`(누르고 있기)**은 말하는 동안 단축키를 누르며, **`Auto`(자동)**는 누르고 말하거나 짧게 눌러 전환합니다.
-   **`Language`(언어)** — Whisper, SenseVoice, OpenAI 받아쓰기 모델에 사용할 언어를 선택합니다.
-   **`Speech model`(음성 모델)** — download/select 온디바이스 모델을 사용하거나 API 키를 붙여 넣은 뒤 클라우드 OpenAI 모델을 사용합니다.
    -   **Parakeet TDT v3**(권장) — 유럽의 여러 언어를 지원하며 오프라인으로 작동합니다.
    -   **Parakeet TDT v2** — 영어 전용이며 더 빠릅니다.
    -   **Parakeet Unified EN** — 영어 전용 스트리밍 모델입니다. Voice 설정에서 다운로드합니다.
    -   **Nemotron 3.5** — 실시간 텍스트를 제공하는 스트리밍 전사 모델입니다.
    -   **Zipformer** 제품군 — ZH+EN 이중 언어 스트리밍, ZH 스트리밍, 한국어용 **Zipformer Streaming KO**를 제공합니다. **Zipformer Streaming EN**은 더 이상 제공되지 않으며 기존 선택은 Parakeet v2로 이동합니다. 모델을 다운로드해야 할 수 있습니다.
    -   **Paraformer Bilingual** — 중국어 방언과 영어를 지원합니다.
    -   **Parakeet TDT-CTC JA** — 일본어를 지원합니다.
    -   **SenseVoice** — ZH/EN/JA/KO/Cantonese를 자동 언어 감지와 함께 지원합니다.
    -   **Whisper Tiny** — 90개 이상의 언어를 지원하지만 정확도는 낮습니다.
    -   **GPT Transcribe** — 클라우드 모델이며 같은 패널에 OpenAI 키가 필요합니다. OpenAI가 2027-02-26에 GPT-4o mini와 GPT-4o Transcribe를 종료하므로 저장된 선택은 이 모델로 이동합니다.
-   OpenAI 호환 전사 서비스를 구성하고, 온디바이스 모델의 GPU 사용 여부를 선택하며, 개인 또는 저장소 어휘를 추가하고, 군더더기 말을 제거할 수도 있습니다.
-   음성을 활성화하면 Orca가 첫 받아쓰기 전에 온디바이스 음성 모델을 미리 불러옵니다. 메모리를 해제할 시점을 직접 정하려면 **`Keep model loaded`(모델 로드 유지)**을 사용합니다.
-   **`AI cleanup`(AI 정리)**은 선택 사항이며 기본적으로 꺼져 있습니다. 삽입 전에 구두점과 말로 한 수정을 바로잡을 수 있으며, 선택한 에이전트에 받아쓰기 텍스트, 어휘, 지침을 보내기 전에 확인합니다. 정리에 실패하거나 시간이 초과되면 Orca가 원문을 삽입합니다.
-   듣는 동안 받아쓰기 칩에 확정된 단어와 대기 중인 단어가 표시되며 완료하거나 취소할 수 있습니다. `Toggle`(전환) 모드에서는 도구 설명에 받아쓰기 단축키도 표시됩니다. 온디바이스 받아쓰기는 사용자가 잠시 멈출 때마다 구문을 삽입합니다. 전사에 실패하면 녹음을 다시 시도할 수 있습니다. 받아쓰기 중 `Enter` 또는 `Send`(보내기)를 누르면 단어가 준비될 때까지 기다린 뒤 전송합니다. [브라우저](/orca-docs-ko/docs/browser/overview/)의 포커스된 필드에도 `Toggle`(전환) 또는 `Auto`(자동) 모드로 받아쓸 수 있지만 `Hold`(누르고 있기) 모드는 페이지 안에서 키를 놓는 동작을 감지할 수 없습니다.

## [SSH](/orca-docs-ko/docs/settings/#ssh)`Copy Anchor Link`(앵커 링크 복사)

-   SSH 작업 트리, 대상, 암호, 기본 ID 파일, 호스트 일괄 관리를 설정합니다. 여러 호스트를 선택해 **`Test`(테스트)** 또는 **`Remove`(제거)**를 함께 실행할 수 있습니다. OpenSSH 구성 목록에서 제거한 호스트는 **`Restore removed hosts…`(제거한 호스트 복원…)**를 선택하기 전까지 다시 추가되지 않습니다.
-   고급: 프록시/점프 호스트, **`Reuse SSH connection for faster setup`(빠른 설정을 위해 SSH 연결 재사용)**(시스템 OpenSSH 다중화, 기본적으로 켜짐), **`Reconnect on launch`(실행 시 다시 연결)**, 호스트별 **`Browser tab control`(브라우저 탭 제어)**.
-   **`Orca on your SSH hosts`(SSH 호스트의 해당 서버)** — Orca가 각 SSH 호스트에 자체 관리형 서버를 설치·실행하고 최신 상태로 유지합니다. 버전과 터미널을 확인하고 각 서버를 **`Update`(업데이트)**, **`Roll back`(롤백)**, **`Recover`(복구)**, **`Stop…`(중지…)** 또는 **`Forget…`(등록 해제…)**할 수 있습니다. 모든 SSH 호스트는 이 관리형 서버에서 실행됩니다. 이전 Runtime 선택기는 제거됐으며 실행할 수 없는 호스트에는 이유가 표시되고 연결되지 않습니다. [SSH 작업 트리 → 관리형 Orca 서버](/orca-docs-ko/docs/ssh/#managed-orca-server)를 참조하세요.
-   Kerberos 호스트: OpenSSH 구성의 `GSSAPIAuthentication`가 시스템 OpenSSH 인증을 제어합니다([SSH 작업 트리](/orca-docs-ko/docs/ssh/) 참조).

## [`Remote Orca Servers`(원격 서버)](/orca-docs-ko/docs/settings/#remote-orca-servers)`Copy Anchor Link`(앵커 링크 복사)

-   하나의 서버 목록에서 원격 Orca 런타임을 페어링하고 연결합니다. **`Add server`(서버 추가)**에서 액세스 링크를 붙여 넣거나 SSH 호스트에 설치하거나 Cloud VM을 설정합니다. 각 행에는 상태가 표시되고 자주 쓰지 않는 작업은 **`⋯`(더 보기)** 메뉴에 있습니다.
-   **`Share this computer`(이 컴퓨터 공유)**에서 이 데스크톱 앱을 서버로 알리고 취소 가능한 액세스 링크를 만듭니다.
-   페어링된 모바일 호스트에 표시할 데스크톱의 **`Machine name`(컴퓨터 이름)**을 설정합니다. 비워 두면 감지된 컴퓨터 이름을 사용합니다. [모바일 컴패니언](/orca-docs-ko/docs/mobile/#pairing)을 참조하세요.
-   Settings 호스트 선택기에서 페어링된 서버를 선택한 뒤 **`Mobile`(모바일)**을 열어 해당 서버의 휴대전화 페어링 QR 코드를 생성하고 페어링된 휴대전화를 해제합니다. Relay 페어링에는 서버가 Orca에 로그인되어 있어야 합니다. 로컬 전용 페어링은 서버 네트워크 또는 Tailscale 경로를 사용합니다.
-   서버를 통해 라우팅되는 프로젝트, 터미널, 공급자 검사의 고급 기본 런타임 **`New projects open on`(새 프로젝트를 여는 위치)**을 선택합니다.

## [단축키](/orca-docs-ko/docs/settings/#shortcuts)`Copy Anchor Link`(앵커 링크 복사)

-   `Full keymap`(전체 키맵) — 모든 바인딩을 다시 지정할 수 있습니다.
-   **`Terminal shortcuts`(터미널 단축키)** — 기본값인 **`Orca first`(Orca 우선)**를 선택하면 `Toggle Sidebar`(사이드바 표시 전환) 같은 Orca 앱 단축키가 터미널 안에서도 계속 작동합니다. 사이드바 표시 전환 단축키는 macOS에서 `Cmd+B`, Windows/Linux에서 `Ctrl+B`입니다. 셸과 TUI의 키 조합(예: tmux의 `Ctrl+B` 접두 키)을 우선하려면 **`Terminal first`(터미널 우선)**를 선택합니다. 복사와 창 탐색 같은 일부 단축키는 어느 정책에서도 계속 작동하므로 TUI에 필요한 단축키는 다시 지정합니다.
-   `Toggle sleeping workspaces`(절전 작업공간 표시 전환)는 기본 단축키가 없습니다. 사이드바의 절전 작업 트리 필터를 바로 전환하려면 여기서 지정합니다.
-   **`Toggle child workspaces`(하위 작업공간 표시 전환)**는 기본 단축키가 없습니다. 상위 작업 트리의 **`N children`(하위 항목 N개)** 칩을 클릭할 때처럼 중첩 하위 항목을 표시하거나 숨기려면 지정합니다. 포인터 아래의 작업 트리를 대상으로 하며 가리키는 항목이 없으면 활성 작업 트리를 대상으로 합니다.
-   **`Toggle workspace board`(작업공간 보드 표시 전환)**는 기본 단축키가 없습니다. 한 단축키로 Workspace Board를 열거나 닫도록 지정합니다. 기존 `workspace.openBoard` 바인딩은 계속 작동합니다.
-   모든 편집기 탭 닫기의 기본값은 macOS에서 `Cmd+Option+W`, Windows/Linux에서 `Ctrl+Alt+W`입니다.
-   **새 설치의 탭 탐색 기본값:** 모든 유형을 가로지르는 next/previous 탭은 `Cmd+Shift+]` / `Cmd+Shift+[`이며 Linux/Windows에서는 Ctrl을 사용합니다. 같은 유형의 next/previous은 `Cmd+Option+]` / `Cmd+Option+[`입니다. 이전 최근 탭은 `Ctrl+Tab`입니다. 기존 설치는 `~/.orca/keybindings.json`의 사용자 지정 재정의를 유지합니다.
-   **`Switch between Chat UI and terminal`(Chat UI와 터미널 간 전환)**은 지원되는 에이전트 탭에서 macOS의 기본값이 `Cmd+Shift+J`, Windows/Linux는 `Ctrl+Shift+F11`입니다. 여기서 다시 지정하거나 바인딩을 제거할 수 있습니다. 기존 사용자 지정 단축키는 유지됩니다. Windows/Linux에서는 **`Search everything`(전체 검색)**이 사용하지 않거나 터미널 우선 정책에 따라 터미널 입력 중일 때 `Ctrl+Shift+J`으로도 전환됩니다.
-   **`Add review note`(리뷰 메모 추가)**의 기본값은 `Cmd+Shift+A`(macOS) / `Ctrl+Shift+A`(Windows/Linux)이며 다시 지정할 수 있습니다.
-   **`Send review notes to agent`(에이전트에 리뷰 메모 보내기)**는 기본 단축키가 없습니다. 마우스 없이 활성 작업 트리의 diff 메모 전송 메뉴를 열도록 지정합니다.
-   **`Delete workspace`(작업공간 삭제)**의 기본값은 macOS에서 `Cmd+Shift+Backspace`, Windows/Linux에서 `Ctrl+Shift+Backspace`입니다. 삭제할 사이드바 작업공간 위에 마우스를 올립니다. Orca는 계속 확인을 요청합니다.

## [저장소](/orca-docs-ko/docs/settings/#repository)`Copy Anchor Link`(앵커 링크 복사)

-   저장소별 기준 참조와 후크를 설정합니다.
-   작업 트리 생성 시 명령을 자동 실행합니다.
-   사이드바의 저장소 아이콘을 설정합니다. 아이콘, 검색 가능한 전체 이모지 선택기, 업로드 이미지, 웹사이트 favicon, GitHub 아바타 중에서 선택한 뒤 사전 설정 또는 사용자 지정 16진수 배지 색상을 고릅니다.
-   커밋 메시지, 풀 리퀘스트 세부 정보, 브랜치 이름의 Source Control AI 재정의를 설정합니다. [AI 작업 레시피](/orca-docs-ko/docs/review/commit-push/#per-repo-ai-action-recipes)를 참조하세요.
-   **`MCP servers`(MCP 서버)** — 호스트의 각 서버를 이 저장소에서 켜거나 끄고 저장소 자체 `.mcp.json`가 정의한 서버를 확인합니다. [MCP 서버](/orca-docs-ko/docs/agents/mcp-servers/#in-a-repository-and-for-bots)를 참조하세요.
-   **`Worktree shared paths`(작업 트리 공유 경로)** — 기본 체크아웃의 Git 무시 경로를 새 작업 트리마다 생성합니다. 가능하면 macOS에서 APFS 클론 복사를 사용하고 그렇지 않으면 심볼릭 링크를 사용합니다. 저장소에 커밋된 `worktree.sharedDirectories`(`orca.yaml` 내부) 및 `.worktreeinclude`과 함께 사용할 수 있습니다([작업 트리](/orca-docs-ko/docs/model/worktrees/) 참조).

## [플로팅 작업공간](/orca-docs-ko/docs/settings/#floating-workspace)`Copy Anchor Link`(앵커 링크 복사)

-   **`Enable floating workspace`(플로팅 작업공간 활성화)** — 저장소 작업 트리에 **연결되지 않은** 터미널, 브라우저, Markdown 탭을 위한 전역 화면입니다. 일반 작업공간처럼 탭 행과 분할 패널을 사용합니다.
-   **`Terminal directory`(터미널 디렉터리)** — 새 플로팅 터미널 탭의 시작 디렉터리입니다(`~` = 홈).
-   **`Toggle button location`(전환 버튼 위치)** — 플로팅 작업공간 전환 버튼이 표시될 위치입니다. 버튼 위치와 관계없이 키보드 단축키는 작동합니다.

## [플러그인](/orca-docs-ko/docs/settings/#plugins)`Copy Anchor Link`(앵커 링크 복사)

-   **`Settings → Plugins`(설정 → 플러그인)**을 열거나 상태 표시줄의 오른쪽 클릭 메뉴를 사용하거나 텍스트 필드 밖에서 `Cmd-Option-X`(macOS) / `Ctrl-Shift-Y`(Windows/Linux)를 누릅니다. 카탈로그를 탐색하고 범주나 설치 상태로 필터링하며 설치된 플러그인을 켜거나 끕니다.
-   브라우저, Git URL, 폴더에서 [플러그인 설치 및 관리](/orca-docs-ko/docs/plugins/overview/)를 수행합니다. **`⋯ → Catalog sources…`(더 보기 → 카탈로그 원본…)**에서 [사용자 지정 카탈로그를 추가](/orca-docs-ko/docs/plugins/catalogs/)할 수 있습니다. 같은 메뉴의 **`Update plugins automatically`(플러그인 자동 업데이트)**로 카탈로그 업데이트를 제어합니다.
-   플러그인 시스템은 기본적으로 켜져 있습니다. 설치 링크는 검토할 플러그인을 엽니다. 설치 전에 게시자와 [요청한 액세스](/orca-docs-ko/docs/plugins/overview/#review-plugin-access)를 확인하세요. 플러그인 워커는 이 컴퓨터에 대한 전체 액세스 권한을 가집니다. SSH 작업공간 작업은 계속 Orca를 통해 라우팅됩니다.

## [실험적 기능](/orca-docs-ko/docs/settings/#experimental)`Copy Anchor Link`(앵커 링크 복사)

-   **`Unified sidebar`(통합 사이드바)** — 스레드와 작업공간을 하나의 목록으로 표시하며 `Threads`(스레드) 또는 `Workspaces`(작업공간) 보기를 선택할 수 있습니다. **`New`(새로 만들기)**를 누르면 프로젝트를 먼저 선택하지 않고 채팅을 시작할 수 있는 시작 페이지가 열립니다. 별도의 Threads 섹션을 대체하며 신규 사용자에게 기본적으로 켜져 있습니다. [스레드 보기](/orca-docs-ko/docs/agents/session-history/#threads-view)를 참조합니다.
-   **`New agent loader`(새 에이전트 로딩 표시)** — 에이전트가 작업하는 동안 움직이는 점을 표시합니다. 회전하는 링을 사용하려면 끕니다.
-   [Activity Center(활동 센터)](/orca-docs-ko/docs/activity/) — 에이전트 이벤트용 Slack 형식 작업 트리 피드입니다.
-   간결한 작업 트리 카드 — 실험적 레이아웃에서 사이드바의 중복된 두 번째 줄을 숨깁니다.
-   [`Put idle agents to sleep`(유휴 에이전트를 절전 상태로 전환)](/orca-docs-ko/docs/agents/hibernation/) — 유휴 백그라운드 에이전트를 일시 중지하며 다시 열면 자동으로 재개합니다.
-   **`Agent Dashboard`(에이전트 대시보드)** — 신규 사용자에게는 더 이상 제공되지 않으며 이전에 켠 사용자에게만 스위치가 나타납니다. 검색 및 project/workspace/PR 필터가 있는 `Needs You`(사용자 확인 필요), `Working`(작업 중), `Done`(완료) 에이전트 칸반이며 `Idle`(유휴)은 선택 사항입니다. 창 내부 또는 별도 창에서 열 수 있습니다. **`Show idle agents`(유휴 에이전트 표시)**는 대시보드 보드의 설정 컨트롤에서 찾을 수 있습니다. [에이전트 및 세션](/orca-docs-ko/docs/model/agents-sessions/#agent-dashboard)을 참조합니다.
-   **`Cloud VM`(클라우드 VM)** — 저장소 소유의 주문형 환경(클라우드 샌드박스, VM 또는 로컬 Docker) 설정 컨트롤과 작업공간 **`Run on`(실행 위치)** 대상을 표시합니다. 설정 가이드와 레시피 설치는 이 실험적 토글 아래에 있습니다. [Orca 실행 방법](/orca-docs-ko/docs/ways-to-run/#4-cloud-vms-per-workspace-environments)을 참조합니다.
-   아직 안정화되지 않은 기능이므로 동작이 바뀔 수 있습니다.

## [settings.json의 설정 이름](/orca-docs-ko/docs/settings/#settingsjson-names)`Copy Anchor Link`(앵커 링크 복사)

해당 줄이 없으면 기본값을 사용합니다.

### [모양 및 사이드바](/orca-docs-ko/docs/settings/#appearance-and-sidebar)`Copy Anchor Link`(앵커 링크 복사)

| 이름 | 값 | 기본값 |
| --- | --- | --- |
| `appearance.theme` | `"system"`, `"light"`, `"dark"` | `"system"` |
| `appearance.language` | `"system"` 또는 `"en"`, `"ja"`와 같은 언어 코드 | `"system"` |
| `appearance.fontFamily` | Orca 인터페이스의 글꼴 | `"Geist"` |
| `appearance.codeFontSmoothing` | `"grayscale"`, `"native"` (macOS) | `"grayscale"` |
| `appearance.reduceVisualEffects` | `true`, `false` | `false` |
| `appearance.showAppNameInTitleBar` | `true`, `false` | `true` |
| `sidebar.showTasks` | `true`, `false` | `true` |
| `sidebar.showAutomations` | `true`, `false` | `true` |
| `sidebar.showArtifacts` | `true`, `false` | `false` |
| `sidebar.showSkills` | `true`, `false` | `false` |
| `sidebar.keepPinnedInLists` | `true`, `false` | `false` |
| `sidebar.compactCards` | `true`, `false` | `false` |

### [터미널](/orca-docs-ko/docs/settings/#terminal-1)`Copy Anchor Link`(앵커 링크 복사)

| 이름 | 값 | 기본값 |
| --- | --- | --- |
| `terminal.fontFamily` | 글꼴 이름 | 시스템에 따라 다름 |
| `terminal.fontSize` | 픽셀 | `14` |
| `terminal.fontWeight` | 100–900 | 시스템에 따라 다름 |
| `terminal.boldFontWeight` | 100–900 | `700` |
| `terminal.lineHeight` | 글꼴 크기의 1–3배 | `1` |
| `terminal.ligatures` | `"auto"`, `"on"`, `"off"` | `"auto"` |
| `terminal.darkTheme` | 테마 이름 | `"Ghostty Default Style Dark"` |
| `terminal.lightTheme` | 테마 이름 | `"Builtin Tango Light"` |
| `terminal.separateLightTheme` | `false`는 라이트 모드에서도 다크 테마 사용 | `true` |
| `terminal.backgroundOpacity` | 0–1 | 테마에 따름 |
| `terminal.minimumContrastRatio` | 1–21(1은 앱의 자체 색상 유지) | 자동 |
| `terminal.cursorStyle` | `"block"`, `"bar"`, `"underline"` | `"block"` |
| `terminal.cursorBlink` | `true`, `false` | `true` |
| `terminal.cursorOpacity` | 0–1 | 테마에 따름 |
| `terminal.paddingX` | 양옆 여백(픽셀) | `4` |
| `terminal.paddingY` | 위아래 여백(픽셀) | `4` |
| `terminal.darkDividerColor` | 색상 | `"#3f3f46"` |
| `terminal.lightDividerColor` | 색상 | `"#d4d4d8"` |
| `terminal.animateSplits` | `true`, `false` | `false` |
| `terminal.equalizeSplits` | `true`, `false` | `true` |
| `terminal.dividerThickness` | 1–32픽셀 | `3` |
| `terminal.activePaneOpacity` | 0–1 | `1` |
| `terminal.inactivePaneOpacity` | 0–1 | `0.9` |
| `terminal.paneFadeMs` | 0–5000밀리초 | `140` |
| `terminal.scrollSpeed` | 0.1–10 | `1.15` |
| `terminal.fastScrollSpeed` | 1–20 | `5` |
| `terminal.tuiScrollSpeed` | 1 이상의 정수(전체 화면 터미널 앱용) | `1` |
| `terminal.scrollbackRows` | 1000–50000줄 | `5000` |
| `terminal.scrollToBottomOnInput` | `true`, `false` | `true` |
| `terminal.copyOnSelect` | `true`, `false`, 채팅에도 적용 | `false` |
| `terminal.trimIndentationOnCopy` | `true`, `false` | `true` |
| `terminal.wordSeparators` | 더블 클릭 선택을 끝내는 문자 | 자동 |
| `terminal.linkMiddleClickAction` | `"open"`, `"menu"`, `"none"` | `"open"` |
| `terminal.hideMouseWhileTyping` | `true`, `false` | `false` |
| `terminal.focusFollowsMouse` | `true`, `false` | `false` |
| `terminal.inlineImages` | `true`, `false` | `true` |
| `terminal.headerImagePreviews` | `true`, `false` | `true` |
| `terminal.shortcutPriority` | `"orca"`, `"terminal"` | `"orca"` |
| `terminal.shellHistoryPerWorkspace` | `true`, `false` | `true` |

### [편집기, Markdown 및 diff](/orca-docs-ko/docs/settings/#editor-markdown-and-diffs)`Copy Anchor Link`(앵커 링크 복사)

| 이름 | 값 | 기본값 |
| --- | --- | --- |
| `editor.fontFamily` | 글꼴 이름(`""`는 터미널 글꼴 사용) | `""` |
| `editor.fontSize` | 10–24픽셀 | 터미널과 동일 |
| `editor.fontWeight` | 100–900 | 보통 |
| `editor.lineHeight` | 글꼴 크기의 1–3배 또는 픽셀 값 | 자동 |
| `editor.ligatures` | `"auto"`, `"on"`, `"off"` | `"off"` |
| `editor.wordWrap` | `true`, `false` | `true` |
| `editor.minimap` | `true`, `false` | `false` |
| `editor.inlineBlame` | `true`, `false` | `false` |
| `editor.highlightAmbiguousCharacters` | `true`, `false` | `true` |
| `editor.previewTabs` | `true`, `false` | `true` |
| `editor.autoSave` | `true`, `false` | `false` |
| `editor.autoSaveDelayMs` | 250–10000밀리초 | `1000` |
| `editor.formatOnSave` | `true`, `false` | `false` |
| `editor.insertFinalNewline` | `true`, `false` | `false` |
| `editor.endOfLine` | `"auto"`, `"lf"`, `"crlf"` | `"auto"` |
| `markdown.defaultView` | `"rich"`, `"source"` | `"rich"` |
| `markdown.spellcheck` | `true`, `false` | `true` |
| `markdown.reviewNotes` | `true`, `false` | `true` |
| `diff.defaultView` | `"inline"`, `"side-by-side"` | `"inline"` |
| `diff.wordWrap` | `true`, `false` | `false` |
| `diff.showWhitespace` | `true`, `false` | `false` |
| `diff.collapseUnchangedLines` | `true`, `false` | `false` |
| `diff.showFileTree` | `true`, `false` | `false` |

### [파일 및 Git](/orca-docs-ko/docs/settings/#files-and-git)`Copy Anchor Link`(앵커 링크 복사)

| 이름 | 값 | 기본값 |
| --- | --- | --- |
| `files.showGitIgnored` | `true`, `false` | `true` |
| `files.followSymlinks` | `true`, `false` | `false` |
| `git.branchPrefix` | `"git-username"`, `"custom"`, `"none"` | `"git-username"` |
| `git.customBranchPrefix` | `git.branchPrefix`가 `"custom"`일 때 사용 | `""` |
| `git.autoRenameBranches` | `true`, `false`, 작업 공간의 이름도 변경 | `true` |
| `git.jiraKeyCase` | `"lowercase"`, `"preserve"` | `"lowercase"` |
| `git.updateLocalBaseBranch` | `true`은 작업 공간을 만들 때 이 값을 업데이트 | `false` |
| `git.compareWithUpstream` | `true`, `false` | `false` |
| `git.changesView` | `"list"`, `"tree"` | `"list"` |
| `git.changesGroupOrder` | `"changes-first"`, `"staged-first"`, `"untracked-first"` | `"changes-first"` |
| `git.prUpdates` | `"automatic"`, `"less-often"`, `"rarely"`, `"manual"` | `"automatic"` |

### [탭, 링크 및 확인](/orca-docs-ko/docs/settings/#tabs-links-and-confirmations)`Copy Anchor Link`(앵커 링크 복사)

| 이름 | 값 | 기본값 |
| --- | --- | --- |
| `tab.switchOrder` | `"recent"`, `"position"` | `"recent"` |
| `tab.autoName` | `true`, `false` | `false` |
| `links.openInOrca` | `true`, `false` | `false` |
| `links.openInBackground` | `true`, `false` | `false` |
| `links.invertWithShift` | Shift 키를 누르면 반대 방식으로 링크 열기 | `false` |
| `links.clickAction` | `"menu"`, `"open"` 또는 `"none"`를 지정하면 Cmd/Ctrl이 필요합니다. 채팅의 웹 링크는 항상 열립니다. | `"menu"` |
| `links.previews` | `true`, `false` | `true` |
| `confirm.closePinnedTab` | `true`, `false` | `true` |
| `confirm.closeRunningWork` | `true`, `false` | `true` |
| `confirm.deleteWorkspace` | `true`, `false` | `true` |
| `confirm.deleteThread` | `true`, `false` | `true` |
| `confirm.deleteChat` | `true`, `false` | `true` |
| `confirm.deleteAutomation` | `true`, `false` | `true` |
| `confirm.deleteArtifact` | `true`, `false` | `true` |

### [에이전트 및 채팅](/orca-docs-ko/docs/settings/#agents-and-chat)`Copy Anchor Link`(앵커 링크 복사)

| 이름 | 값 | 기본값 |
| --- | --- | --- |
| `agents.defaultAgent` | `"auto"`, `"none"` 또는 `"claude"`, `"codex"`와 같은 에이전트 | `"auto"` |
| `agents.openAs` | `"terminal"`, `"chat"` | `"terminal"` |
| `chat.autoName` | `true`, `false` | `true` |
| `chat.inlineVisuals` | `true`, `false` | `true` |
| `chat.linkIssueNumbers` | `true`, `false` | `true` |
| `chat.promptSuggestions` | `true`, `false` | `true` |
| `chat.promptSuggestionsForOtherAgents` | `true`, `false` | `false` |
| `chat.scrollToLatestOnSend` | `true`, `false` | `true` |
| `chat.showChangedFiles` | `true`, `false` | `true` |
| `chat.showCiResults` | `true`, `false` | `true` |
| `chat.showOpenedPullRequests` | `true`, `false` | `true` |
| `chat.showToolApps` | `true`, `false` | `true` |
| `chat.spellcheck` | `true`, `false` | `true` |
