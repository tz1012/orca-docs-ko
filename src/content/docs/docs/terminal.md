---
title: "터미널"
sourceUrl: https://orca.dev/docs/terminal
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca의 xterm.js 터미널에서 분할 패널, Ghostty 및 Warp 테마 가져오기, 인라인 이미지, OSC 52, kitty 키보드 프로토콜, `Quick Commands`(빠른 명령), 셸을 구성합니다.

Orca의 터미널은 VS Code와 같은 xterm.js 기반 터미널에 AI 에이전트 작업 흐름을 위한 기능을 추가한 것입니다.

![Ghostty 스타일 터미널 — 처음 실행할 때 Ghostty 테마, 글꼴, 커서를 가져옵니다](/orca-docs-ko/assets/mirror/a3b5e5bc636de5700f4cafc11d528df0e094d34a4e5c3ad3b1ab503bc0633a27.jpg)

Ghostty 스타일 터미널 — 처음 실행할 때 Ghostty 테마, 글꼴, 커서를 가져옵니다.

## [패널과 탭](/orca-docs-ko/docs/terminal/#panes--tabs)`Copy Anchor Link`(앵커 링크 복사)

터미널은 일반 탭과 같습니다. [탭, 패널, 분할 레이아웃](/orca-docs-ko/docs/model/tabs-panes-splits/)을 참조하세요. 터미널 패널을 분할하면 두 셸을 나란히 사용할 수 있습니다. 터미널 패널은 탭에서 유일한 패널일 때도 닫기 버튼을 표시합니다.

에이전트 터미널 탭에는 에이전트 ID와 실시간 상태(작업 중, 입력 대기 중, 완료 또는 완료 후 미확인)가 함께 표시됩니다. Claude 및 Codex의 경우 Orca가 해당 창을 세션에 연결할 수 있으면 탭 제목에 **`AI Vault conversation name`(AI Vault 대화 이름)**(사용자 지정 제목/스레드 이름)도 표시할 수 있습니다. 수동으로 바꾼 이름이 항상 우선합니다. 백그라운드로 이동한 터미널은 돌아올 때 중복 탭을 열지 않고 자체 탭에 다시 연결됩니다. 종료 직전에 닫은 창은 다시 실행해도 더 이상 돌아오지 않으며, 창을 끌어 별도 탭으로 옮겨도 두 탭에 동시에 표시되지 않습니다.

데스크톱 Orca는 출력이 연속되는 동안 창마다 마운트된 숨김 패널을 최대 두 개까지 유지하여 인라인 이미지를 보존할 수 있습니다. 다른 패널로 전환할 때 이미지가 하나 이상 배치되어 있어야 이 조건을 충족합니다. 아직 디코딩 중이거나 업로드만 된 Kitty 이미지는 손실될 수 있으며, 전송 공백 이후의 복구나 완전히 닫았다 다시 열 때의 복구에서는 그래픽 없이 텍스트만 복원될 수 있습니다.

## [에이전트 시작 명령](/orca-docs-ko/docs/terminal/#agent-launch-commands)`Copy Anchor Link`(앵커 링크 복사)

macOS와 Linux에서 길거나 여러 줄로 된 에이전트 시작 명령은 잘리거나 한 줄씩 실행되지 않고 전체가 에이전트에 전달되며, 시작 명령은 실제 Enter 입력으로 제출됩니다. 이 동작은 업데이트 후 새로 연 터미널에 적용됩니다. 이미 열려 있던 터미널은 다시 열 때까지 이전 동작을 유지합니다.

## [리소스 관리자 터미널](/orca-docs-ko/docs/terminal/#resource-manager-terminals)`Copy Anchor Link`(앵커 링크 복사)

**`Resources`(리소스)** 보기는 페이지가 표시되어 있는 동안 데스크톱 앱과 페어링된 웹 클라이언트 모두에서 작동합니다. 별도의 **`PTYs`(PTY)** 보기는 로컬 데스크톱 터미널을 관리하며 웹 클라이언트에서는 해당 터미널을 종료할 수 없습니다.

**`Refresh`(새로 고침)**는 이전 확인 이후 생성된 터미널을 검색합니다. **`End`(종료)**를 실행하려면 중지 전에 선택된 터미널의 ID, 에이전트 소유권, 연결 항목을 확인할 수 있는 호스트가 필요합니다. 호스트가 오래되었거나 소유권이 불명확하거나 연결이 끊기면 안전하게 종료할 수 있는지 확인할 수 없습니다.

터미널 호스트가 지원하지 않아 **`End`(종료)**를 사용할 수 없으면 해당 터미널 탭이나 호스트에서 직접 터미널을 종료합니다.

확인된 **`End`(종료)**는 **`Close`(닫기)**와 마찬가지로 저장된 터미널 기록을 제거합니다. 정리가 대기 중인 동안 더 새로운 터미널이 선택된 터미널을 대체하면 새 터미널은 목록에 남고 기록도 유지합니다.

## [TUI 클립보드(OSC 52)](/orca-docs-ko/docs/terminal/#tui-clipboard-osc-52)`Copy Anchor Link`(앵커 링크 복사)

많은 터미널 UI(Zellij, tmux, Neovim, fzf, Grok)는 OS 클립보드 API 대신 **OSC 52**를 통해 복사합니다. Orca는 이러한 쓰기를 **기본적으로** 허용하므로 copy-from-remote/TUI가 SSH에서도 로컬과 동일하게 동작합니다.

전환 위치: [**`Settings → Terminal → Allow clipboard writes (OSC 52)`(설정 → 터미널 → 클립보드 쓰기 허용(OSC 52))**](/orca-docs-ko/docs/settings/)

## [원격 터미널에서의 예측 입력](/orca-docs-ko/docs/terminal/#predictive-typing-on-remote-terminals)`Copy Anchor Link`(앵커 링크 복사)

느린 SSH 또는 Remote Orca Server 연결에서는 **`Settings → Terminal → Terminal interaction → Predict typing in remote terminals`(설정 → 터미널 → 터미널 상호 작용 → 원격 터미널에서 입력 예측)**을 엽니다. 기본값은 **`Off`(끔)**입니다. 지연 시간이 긴 연결에서 입력을 예측하려면 **`Auto`(자동)**를, 프롬프트에서 에코를 확인한 뒤 항상 예측하려면 **`Always`(항상)**를 선택합니다. Orca는 호스트에서 확인하기 전에 예측 문자를 표시하며 비밀번호와 커서가 숨겨진 화면은 계속 숨겨집니다. 모든 원격 호스트에 모드를 적용하거나 호스트별로 재정의할 수 있으며 예측 텍스트 스타일은 **`Underline`(밑줄)**, **`Dim`(흐리게)**, **`None`(없음)** 중에서 선택합니다. [설정](/orca-docs-ko/docs/settings/#terminal)을 참조합니다.

## [검색](/orca-docs-ko/docs/terminal/#search)`Copy Anchor Link`(앵커 링크 복사)

`Cmd-F`은 스크롤백 검색을 엽니다. 검색 표시줄은 현재 일치 항목과 전체 개수를 표시하며, 대소문자 구분, 정규식, 일치 항목 탐색을 제공합니다. `Cmd-F` / `Ctrl-F`을 다시 누르면 쿼리에 포커스를 두고 전체 선택하며, `Escape`는 표시줄을 닫습니다. 포커스 및 닫기 동작은 편집기 검색 표시줄과 같습니다.

## [링크 작업](/orca-docs-ko/docs/terminal/#link-actions)`Copy Anchor Link`(앵커 링크 복사)

터미널 출력의 HTTP 또는 HTTPS 링크 위에 포인터를 올려 미리 봅니다. GitHub 풀 리퀘스트와 이슈는 미리 보기에서 세부 정보를 표시하며, 웹 페이지도 미리 볼 수 있습니다. `Tab` 키를 눌러 사용 가능한 미리 보기 컨트롤로 이동하거나 긴 콘텐츠를 스크롤하고, `Escape` 키를 눌러 터미널로 돌아갑니다.

터미널 링크(HTTP/OSC 8 URL, 파일 경로, 작업공간, 터미널 또는 작업 핸들)를 일반 클릭하면 즉시 이동하지 않고 간결한 작업 팝오버가 열립니다. 로컬 웹 링크와 기능이 검증된 페어링 런타임 소유 링크는 **`Orca Browser`(Orca 브라우저)**와 **`System Browser`(시스템 브라우저)**를 제공합니다. 이전 런타임의 링크는 시스템 브라우저로만 열 수 있습니다. 호스트가 라우팅된 SSH 링크는 [링크 라우팅](/orca-docs-ko/docs/browser/overview/#link-routing)을 따릅니다. 호스트의 SSH 탐색이 **`This device`(이 장치)**로 설정되어 있으면 이 장치에서만 탐색하는 Orca 탭에서 열리고 링크는 Orca에서 열립니다. 그렇지 않으면 시스템 브라우저로만 열립니다. 웹 링크에는 팝오버를 닫지 않고 숨겨진 OSC 8 대상을 포함한 실제 URL을 복사하는 **`Copy link`(링크 복사)**도 표시됩니다. 파일 및 작업공간 대상은 그대로 유지됩니다. `Cmd`\-click(macOS) / `Ctrl`\-click(Windows/Linux)는 계속 링크를 바로 열며, `Shift+Cmd` / `Shift+Ctrl`\-click는 계속 [링크 라우팅](/orca-docs-ko/docs/browser/overview/#link-routing)의 대체 경로를 사용합니다.

[`Settings → Browser & computer use → File and URL link clicks`(설정 → 브라우저 및 컴퓨터 사용 → 파일 및 URL 링크 클릭)](/orca-docs-ko/docs/settings/)에서 일반 URL 클릭 시 작업 메뉴를 열지, 바로 열지, 보조 키를 기다릴지 선택합니다. 가운데 클릭의 URL 동작은 별도로 설정합니다. 보조 키를 누른 상태에서 클릭하면 한 번에 한해 다른 방식으로 링크를 열 수 있습니다.

미리 볼 수 있는 HTML 파일 링크는 로컬, SSH, 페어링 런타임 작업공간에서 Orca로 열 수 있습니다. 원격 파일 행에는 **`Download & open with default app`(다운로드 후 기본 앱으로 열기)**도 표시됩니다. 연결된 파일이 같은 수준의 작업공간 탭에 이미 열려 있으면 Orca가 중복 탭을 만들지 않고 기존 탭을 활성화합니다. [HTML 뷰어](/orca-docs-ko/docs/editing/viewers/#html)를 참조합니다.

팝오버를 끄려면 [`Settings → Browser & computer use → File and URL link clicks`(설정 → 브라우저 및 컴퓨터 사용 → 파일 및 URL 링크 클릭)](/orca-docs-ko/docs/settings/)에서 **`Plain click`(일반 클릭)**을 macOS의 경우 **`Require ⌘-click for files`(파일에 ⌘ 클릭 필요)**로, Windows 및 Linux의 경우 **`Require Ctrl-click for files`(파일에 Ctrl 클릭 필요)**로 설정합니다. 이후 링크를 열려면 보조 키를 누른 채 클릭해야 합니다.

## [터미널 컨텍스트 복사](/orca-docs-ko/docs/terminal/#copy-terminal-context)`Copy Anchor Link`(앵커 링크 복사)

터미널을 마우스 오른쪽 버튼으로 클릭하고 `Copy Context`(컨텍스트 복사)를 선택하여 해당 창에서 제한된 기록을 복사합니다. Orca 포크를 시작하지 않고 최근 에이전트 출력을 다른 도구에 붙여넣고 싶을 때 사용합니다.

터미널 탭 컨텍스트 메뉴의 **`Copy Session ID`(세션 ID 복사)**를 사용하여 스크립트, 지원 요청 또는 다른 도구에 사용할 세션 식별자를 복사합니다.

## [`Reset Terminal`(터미널 재설정)](/orca-docs-ko/docs/terminal/#reset-terminal)`Copy Anchor Link`(앵커 링크 복사)

충돌한 프로그램 때문에 키보드 또는 마우스 모드가 고정되면 터미널을 마우스 오른쪽 버튼으로 클릭하고 **`Reset Terminal`(터미널 재설정)**을 선택합니다. 셸을 다시 시작하지 않고 호스트와 창에 남은 입력 모드를 지웁니다. `Shift+Enter` 또는 수정자 키가 앱에 전달되지 않을 때 유용합니다.

Orca는 프로그램이 종료되었다고 합리적으로 추정했다는 이유만으로 더 이상 해당 모드를 끄지 않습니다. 따라서 Ctrl+C 이후에도 실행 중인 프로그램은 키보드 모드를 유지합니다. SSH 터미널도 로컬 터미널과 같은 방식으로 충돌한 프로그램의 상태를 정리합니다.

## [파일 및 스크린샷 끌어다 놓기](/orca-docs-ko/docs/terminal/#dropping-files-and-screenshots)`Copy Anchor Link`(앵커 링크 복사)

파일을 터미널에 놓으면 프롬프트에 해당 경로가 붙여 넣어집니다. macOS 스크린샷 썸네일은 로컬 Claude Code 터미널 또는 새 작업 공간 작성기에 놓을 수 있습니다. Orca는 에이전트가 실제로 열 수 있도록 임시 이미지의 읽을 수 있는 복사본을 제공합니다. 끌어다 놓은 파일을 건너뛰면 알림에 그 이유가 표시됩니다.

## [붙여넣거나 끌어 놓은 이미지](/orca-docs-ko/docs/terminal/#pasted-and-dropped-images)`Copy Anchor Link`(앵커 링크 복사)

로컬 이미지를 터미널에 붙여넣거나 끌어 놓으면 Orca가 패널 헤더에 표시합니다. 이미지 칩 위에 마우스를 올리면 썸네일과 경로가 표시되고, 클릭하면 Orca에서 파일이 열립니다. 마운트된 패널마다 최근 이미지 네 개를 유지합니다. 좁은 패널에서 이전 이미지를 보려면 칩 목록을 가로로 스크롤합니다. **`Settings → Terminal → Rendering → Image previews in pane headers`(설정 → 터미널 → 렌더링 → 패널 헤더에서 이미지 미리보기)**에서 칩을 끌 수 있습니다.

## [테마](/orca-docs-ko/docs/terminal/#themes)`Copy Anchor Link`(앵커 링크 복사)

터미널 색상 테마는 [**`Settings → Terminal`(설정 → 터미널)**](/orca-docs-ko/docs/settings/)에서 구성합니다. Orca는 인기 테마 모음을 제공하며 어느 테마든 사용자 지정할 수 있습니다.

Ghostty 색상을 가져온 경우 Orca에서 터미널 테마를 선택하면 해당 테마의 색상이 적용됩니다. 테마를 전환하기 위해 Ghostty 구성을 제거할 필요는 없습니다.

## [색상 대비](/orca-docs-ko/docs/terminal/#color-contrast)`Copy Anchor Link`(앵커 링크 복사)

**`Settings → Terminal → Rendering → Color contrast`(설정 → 터미널 → 렌더링 → 색상 대비)**에서 **`Automatic`(자동)**을 선택하면 Orca가 터미널 텍스트를 읽기 쉽게 유지합니다. **`Off`(끔)**를 선택하면 테마의 흐린 색상과 Powerline 색상을 그대로 유지하며, **`Custom`(사용자 지정)**을 선택하면 대비 목표를 1~21 사이로 설정할 수 있습니다.

## [Ghostty 가져오기](/orca-docs-ko/docs/terminal/#ghostty-import)`Copy Anchor Link`(앵커 링크 복사)

Ghostty를 사용한다면 Orca가 처음 실행할 때 Ghostty의 테마, 글꼴, 커서 구성을 가져올 수 있습니다. 나중에 [**`Settings → Terminal → Import from Ghostty`(설정 → 터미널 → Ghostty에서 가져오기)**](/orca-docs-ko/docs/settings/)에서 다시 가져올 수 있습니다.

## [Warp 테마 가져오기](/orca-docs-ko/docs/terminal/#warp-theme-import)`Copy Anchor Link`(앵커 링크 복사)

Warp에서 모아 둔 테마가 있다면 [`Settings → Terminal`(설정 → 터미널)](/orca-docs-ko/docs/settings/)의 **`Terminal themes`(터미널 테마)** 섹션에서 **`Import from Warp`(Warp에서 가져오기)**를 클릭해 Orca 터미널 테마로 가져옵니다. Orca는 현재 OS의 Warp 테마 디렉터리(macOS의 `~/.warp/themes`, Linux의 `$XDG_DATA_HOME/warp-terminal/themes`, Windows의 `%APPDATA%\warp\Warp\data\themes`)를 검색하며 가져올 YAML 테마를 선택할 수 있습니다. 옆의 **`Import from YAML`(YAML에서 가져오기)** 버튼은 같은 선택기를 사용해 Warp 형식의 `.yaml`/`.yml` 파일이 있는 임의의 폴더를 지정합니다. 기본 위치 이외의 위치에 테마를 저장할 때 유용합니다.

가져온 테마는 테마 드롭다운에서 Orca의 내장 기능과 함께 표시됩니다.

## [도구용 터미널 기능](/orca-docs-ko/docs/terminal/#terminal-capabilities-for-tools)`Copy Anchor Link`(앵커 링크 복사)

Orca 데스크톱 터미널은 24비트 색상, OSC 8 하이퍼링크, 인라인 래스터 이미지를 렌더링합니다. **`Settings → Terminal → Rendering → Inline images`(설정 → 터미널 → 렌더링 → 인라인 이미지)**를 켜면 터미널 이미지 렌더러가 Kitty 그래픽, Sixel, iTerm2 인라인 이미지를 지원합니다.

| 신호 | 의미 |
| --- | --- |
| `TERM_PROGRAM=Orca` | 직접 Orca 터미널의 ID입니다. 도구를 실행할 때 이 값을 유지합니다. |
| `COLORTERM=truecolor` | 프로그램에서 24비트 색상을 출력할 수 있습니다. |
| `FORCE_HYPERLINK=1` | Orca에서 OSC 8 하이퍼링크를 열 수 있음을 나타냅니다. 이 환경 변수를 지원하는 도구는 하이퍼링크를 출력할 수 있습니다. |
| `ORCA_IMAGE_PROTOCOL=kitty` | 인라인 이미지가 켜져 있고 지원 뷰어가 있는 새 터미널의 시작 힌트입니다. 래스터 이미지에는 Kitty 인코더가 권장됩니다. |

실시간 이미지 지원 여부를 확인할 때는 Kitty 그래픽 쿼리를 우선 사용합니다. 기본 장치 속성 쿼리 전에 직접 `a=q` 쿼리를 보내고 제한된 시간 안에 그래픽 응답을 기다립니다. 렌더러가 준비되면 Orca가 기본 장치 속성에 Sixel 지원을 표시합니다. 터미널 설정과 뷰어는 실행 후에도 바뀔 수 있습니다.

헤드리스 Orca 호스트에서 로컬 CLI를 실행하면 이미지 힌트 없이 시작됩니다. 나중에 데스크톱을 연결하면 해당 뷰어 설정에 따라 렌더링할 수 있지만 실행 중인 셸은 시작할 때의 환경을 유지합니다.

tmux에서는 멀티플렉서의 기능 정보를 사용합니다. 패널 안의 `TERM_PROGRAM`는 tmux 자체를 나타내며, Orca 클라이언트에서 상속된 환경 변수는 해당 연결이 끝난 뒤에도 남을 수 있습니다. OSC 8을 사용하려면 하이퍼링크를 지원하는 tmux 버전을 사용하고, 이를 지원하는 외부 터미널 유형과 일치하도록 `hyperlinks` 터미널 기능을 설정합니다. `tmux display-message -p '#{client_termname} #{client_termfeatures}'`는 연결된 클라이언트의 터미널 유형과 기능을 표시합니다. tmux 내부의 Kitty 그래픽 지원 여부는 멀티플렉서와 연결된 뷰어에 따라 달라집니다.

## [macOS 및 Linux 셸](/orca-docs-ko/docs/terminal/#macos-and-linux-shell)`Copy Anchor Link`(앵커 링크 복사)

기본적으로 macOS와 Linux의 로컬 터미널 패널은 시스템 셸(`$SHELL`)을 **로그인 셸**(`-l`)로 엽니다. 기본 인수에서는 다음 파일을 읽습니다.

-   **zsh**는 `$ZDOTDIR`에서 `.zshenv`, `.zprofile`, `.zshrc`, `.zlogin`를 순서대로 읽습니다. 설정되지 않았으면 홈 디렉터리(`~`)를 사용합니다. 각 사용자 파일보다 시스템의 대응 파일(`zshenv`, `zprofile`, `zshrc`, `zlogin`)을 먼저 읽으며, 시스템 파일은 보통 `/etc` 또는 `/etc/zsh` 아래에 있습니다.

-   **bash**는 `/etc/profile`을 읽은 뒤, 존재하는 `~/.bash_profile`, `~/.bash_login`, `~/.profile` 중 첫 번째 파일을 읽습니다. 자체적으로 `~/.bashrc`을 읽지는 **않습니다**. `PATH` 또는 버전 관리자 설정(nvm, asdf, mise)이 `~/.bashrc`에 있다면, 여러 배포판의 기본 `~/.profile` 또는 `~/.bash_profile`처럼 해당 로그인 파일에서 이를 불러옵니다.

    Copy Text

    ```
    [ -n "${BASH_VERSION:-}" ] && [ -f "$HOME/.bashrc" ] && . "$HOME/.bashrc"
    ```

    이 가드는 `set -u`가 활성화되어 있어도 `~/.profile`을 함께 읽는 bash 이외의 셸이 bash 전용 설정을 불러오지 않게 합니다. bash가 읽는 로그인 파일에서 아직 `~/.bashrc`을 불러오지 않는 경우에만 추가합니다.

Orca가 bash 통합 래퍼를 사용하면 `-l` 대신 `--rcfile`로 bash를 시작합니다. 래퍼는 `~/.bashrc`를 별도로 불러오지 않고 동일한 로그인 파일을 불러옵니다. bash 자체는 로그인 모드가 아닙니다.

다른 셸을 열려면 [**`Settings → Terminal → Terminal shell`(설정 → 터미널 → 터미널 셸)**](/orca-docs-ko/docs/settings/)에서 **`Custom shell`(사용자 지정 셸)**을 선택합니다. **`Advanced → Shell arguments / Custom args`(고급 → 셸 인수 / 사용자 지정 인수)**에서 로그인 셸을 사용하려면 **`\-l (default)`(해당 기본 인수)**를 유지합니다. 일반 로컬 패널에 다른 인수를 사용하려면 한 줄에 하나씩 입력합니다. 예를 들어 `--rcfile`와 해당 경로를 서로 다른 줄에 둡니다. 빈 목록은 인수를 전달하지 않도록 요청합니다. 래퍼를 사용하지 않는 대화형 bash는 이 경우 로그인 파일 대신 `~/.bashrc`를 읽습니다. 터미널 데몬을 사용할 수 없으면 Orca의 bash 또는 zsh 통합이 사용자 지정 인수를 재정의하고 로그인 시작 방식을 유지할 수 있습니다. 에이전트 실행, 시작 명령, 일회성 셸 선택에는 이 인수 설정이 적용되지 않습니다.

## [셸 기록](/orca-docs-ko/docs/terminal/#shell-history)`Copy Anchor Link`(앵커 링크 복사)

새 터미널에서 작업공간별 기록 대신 일반 셸 기록을 사용하려면 **`Settings → Terminal → Advanced → Save shell history by workspace`(설정 → 터미널 → 고급 → 작업공간별 셸 기록 저장)**를 끕니다. 기존 터미널은 현재 동작을 유지합니다.

## [Windows 셸](/orca-docs-ko/docs/terminal/#windows-shell)`Copy Anchor Link`(앵커 링크 복사)

Windows의 기본 셸은 [**`Settings → Terminal`(설정 → 터미널)**](/orca-docs-ko/docs/settings/)에서 PowerShell, Command Prompt, WSL 중 하나로 설정합니다. `wsl.exe --status`가 성공하면 WSL이 자동으로 표시됩니다. 이 설정은 새 로컬 패널에 적용되고 기존 패널과 SSH 셸은 현재 동작을 유지합니다. 탭 표시줄의 **`+`(추가)** 드롭다운에도 하위 메뉴가 있어 기본값을 바꾸지 않고 원하는 셸로 일회성 탭을 열 수 있습니다.

WSL 파일 시스템(`\\wsl.localhost\...`)에 있는 저장소에서는 Orca가 `wsl.exe -d <distro>`을 통해 실행됩니다. WSL에서 Windows 경로의 저장소를 열면 Orca가 현재 작업 디렉터리를 `/mnt/<drive>/...`로 변환하고 로그인 bash를 엽니다.

Orca는 관리형 WSL 터미널에서 자동으로 [Orca CLI](/orca-docs-ko/docs/cli/overview/)를 제공합니다.

## [Windows 관리자 모드](/orca-docs-ko/docs/terminal/#windows-administrator-mode)`Copy Anchor Link`(앵커 링크 복사)

**`Settings → Terminal → Administrator mode`(설정 → 터미널 → 관리자 모드)**에서 Orca 앱이 **`Administrator`(관리자)** 또는 **`Standard user`(표준 사용자)**로 실행 중인지 확인할 수 있습니다. **`Unable to determine`(확인할 수 없음)**은 Orca가 Windows 권한 상승 상태를 읽지 못했다는 뜻입니다. 기존 터미널은 앱과 다른 권한으로 실행 중일 수 있습니다.

설치된 Windows 앱에서 **`Restart as administrator`(관리자로 다시 시작)**를 선택하고 확인 내용을 검토한 뒤 평소 계정으로 Windows 권한 요청을 승인합니다. 승인되면 Orca가 현재 로컬 터미널 호스트를 교체합니다. 그러면 해당 호스트의 터미널과 실행 중인 에이전트가 종료되고, 복원된 터미널 탭은 새 관리자 셸을 엽니다. SSH와 WSL 권한은 계속 각 호스트에서 제어됩니다. 유지된 이전 호스트의 터미널은 원래 권한을 유지합니다.

Windows 권한 요청을 취소하거나 권한 상승에 실패하면 Orca가 이전 권한으로 다시 열리고 터미널 세션을 유지합니다.

수동으로 실행하려면 로컬 터미널 작업을 마치고 Orca를 종료합니다. Windows 시작 메뉴에서 Orca를 찾아 마우스 오른쪽 버튼으로 클릭하고 **`Run as administrator`(관리자로 실행)**를 선택합니다. 새 터미널에 계속 일반 권한이 적용되면 **`Settings → Terminal → Manage sessions → Restart daemon`(설정 → 터미널 → 세션 관리 → 데몬 다시 시작)**을 사용합니다. 이 작업은 현재 로컬 호스트의 터미널을 종료하며 새로 연 로컬 셸은 관리자 권한으로 실행 중인 앱의 권한을 상속합니다. 설정의 수동 실행 안내에는 `Manage sessions`(세션 관리)로 이동하는 직접 링크가 포함되어 있습니다.

PowerShell 터미널의 자체 권한을 확인하려면 다음을 실행하세요.

`Copy Text`(텍스트 복사)

```
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

`True`는 PowerShell 프로세스에 관리자 권한이 있음을 의미합니다.

관리자 모드는 전체 앱에 적용됩니다. 외부 PowerShell 창에서 `orca` 명령을 실행하는 경우 Orca와 동일한 관리자 모드로 해당 창을 실행하세요.

일반 권한으로 돌아가려면 모든 로컬 터미널 세션의 작업을 마치고 닫은 뒤 Orca를 종료하고 정상적으로 실행합니다. 세션을 닫으면 Orca의 연결이 끊어진 뒤 유지 중이던 터미널 호스트가 종료될 수 있습니다. 세션을 실행한 채 두면 앱 종료 후에도 관리자 호스트가 유지될 수 있습니다. `Administrator`(관리자) 상태에서는 이 절차를 담은 **`Standard mode guide`(표준 모드 안내)**를 제공합니다.

## [단축키](/orca-docs-ko/docs/terminal/#shortcuts)`Copy Anchor Link`(앵커 링크 복사)

-   `Cmd-T` — 현재 작업 트리에 새 터미널 탭을 엽니다.
-   `Cmd-Alt-T`(macOS) — 기본 에이전트로 새 에이전트 탭을 엽니다. Linux와 Windows에서는 이 단축키가 기본적으로 지정되지 않으므로 [**`Settings → Keyboard shortcuts`(설정 → 단축키)**](/orca-docs-ko/docs/settings/)에서 **`New agent tab`(새 에이전트 탭)**을 검색해 지정합니다. 지원되는 각 에이전트에도 개별 **`New agent tab`(새 에이전트 탭)** 작업이 있습니다. 기본 에이전트를 거치지 않고 특정 CLI를 바로 실행하도록 단축키를 지정할 수 있습니다.
-   `Cmd-W` — 현재 탭을 닫습니다.
-   `Cmd-D`(macOS) / `Ctrl-Shift-D`(Windows/Linux) — 오른쪽으로 분할합니다.
-   `Cmd-Shift-D`(macOS) / `Alt-Shift-D`(Windows/Linux) — 아래쪽으로 분할합니다.

## [네이티브 키 바인딩](/orca-docs-ko/docs/terminal/#native-key-bindings)`Copy Anchor Link`(앵커 링크 복사)

Orca은 키티 키보드 프로토콜을 광고하므로 터미널 앱은 실제 `Shift+Enter`, `Ctrl+Enter` 및 기타 수정자 인식 키 입력을 볼 수 있습니다. 바인딩은 Ghostty, WezTerm 또는 기본 터미널에서와 마찬가지로 Orca에서도 동일하게 작동합니다. macOS의 기본 **`Auto`(자동)** 모드에서는 ABC 키보드에서 `Option`/`Alt` 단축키가 터미널 앱에 전달됩니다.

![kitty 키보드 프로토콜을 통한 네이티브 키 바인딩 — Shift+Enter 같은 키 조합이 독립 실행형 터미널에서와 똑같이 에이전트 CLI에 전달됩니다.](/orca-docs-ko/assets/mirror/5b4b383b58509c12e086db79890586733e77617f33b383789b7a679a1626c99a.jpg)

kitty 키보드 프로토콜을 통한 네이티브 키 바인딩 — Shift+Enter 같은 키 조합이 독립 실행형 터미널에서와 똑같이 에이전트 CLI에 전달됩니다.

macOS의 일본어 JIS 키보드에서 물리적 엔 키가 터미널 세션에 백슬래시를 보내도록 하려면 `Settings → Terminal → JIS Yen (¥) to Backslash (\\)`(설정 → 터미널 → JIS 엔(¥)을 백슬래시(\\)로 변환)를 활성화합니다.

## [플로팅 터미널](/orca-docs-ko/docs/terminal/#floating-terminal)`Copy Anchor Link`(앵커 링크 복사)

부동 터미널은 현재 작업 트리나 탭에 관계없이 항상 한 코드 떨어져 있는 전역 쉘 표면입니다. 새로 설치하는 경우 기본적으로 켜져 있습니다.

-   `Cmd+Option+A`(macOS) / `Ctrl+Alt+A`(Linux/Windows)로 표시를 전환합니다. 이미 열려 있으면 같은 단축키가 패널에 포커스를 맞추고, 이미 포커스가 있으면 패널을 닫습니다.
-   창 가장자리의 플로팅 버튼을 클릭하거나 [**`Settings → Workspaces & input → Floating workspace`(설정 → 작업공간 및 입력 → 플로팅 작업공간)**](/orca-docs-ko/docs/settings/)에서 트리거를 상태 표시줄로 옮깁니다.
-   같은 설정에서 시작 작업 디렉터리(기본값 `~`)를 지정해 새 플로팅 탭이 원하는 위치에서 열리도록 합니다.
-   플로팅 패널은 자체 탭을 제공하며 오케스트레이션 설정을 지원합니다. 작업 트리 패널을 차지하지 않고 백그라운드 실행을 시작할 수 있습니다.

## [`Quick Commands`(빠른 명령)](/orca-docs-ko/docs/terminal/#quick-commands)`Copy Anchor Link`(앵커 링크 복사)

빠른 명령은 `npm run dev`, `pnpm test` 또는 프로젝트별 설정 스크립트와 같이 자주 실행하는 터미널 명령을 저장합니다. 또한 Claude 및 Codex와 같은 시작 시간 프롬프트 에이전트에 대해 재사용 가능한 에이전트 프롬프트를 저장할 수도 있습니다. `Settings → Quick Commands`(설정 → 빠른 명령) 또는 탭 표시줄의 `Add command`(명령 추가) 버튼에서 생성한 다음 작업 트리 탭 표시줄의 빠른 명령 분할 버튼 또는 터미널 컨텍스트 메뉴에서 실행합니다.

각 명령에는 레이블, 명령 텍스트, 범위가 있습니다. 모든 위치에 적용할 명령은 **`Global`(전역)**을, 특정 저장소의 작업 트리에만 표시할 명령은 **`Project`(프로젝트)**를 사용합니다. 탭 표시줄 버튼은 새 터미널 탭을 열어 명령을 실행하고, 터미널 컨텍스트 메뉴는 현재 터미널에 명령을 삽입합니다. 명령 행(`Settings`(설정) 목록, 탭 표시줄 메뉴, [모바일 `Quick Commands`(빠른 명령)](/orca-docs-ko/docs/mobile/#quick-commands))의 복사 컨트롤을 사용하면 명령 본문이 클립보드에 복사됩니다.

페어링된 [Remote Orca Server](/orca-docs-ko/docs/remote-servers/) 또는 다른 실행 호스트를 사용할 때 선택기는 **로컬 및 원격** 컬렉션을 나란히 표시하고 호스트별 레이블(예: *`Local Mac`(로컬 Mac)*, *Orca Server*)을 붙일 수 있습니다. **`Saved on`(저장 위치)**은 명령이 저장된 곳을 뜻합니다. 명령 자체는 호출한 터미널이나 작업공간에서 실행되므로 클라이언트에 저장된 명령도 원격 작업 트리 안에서 실행할 수 있습니다. 다중 호스트 `Quick Commands`(빠른 명령) 지원을 알리지 않는 이전 서버에서는 로컬 전용 목록만 표시합니다.
