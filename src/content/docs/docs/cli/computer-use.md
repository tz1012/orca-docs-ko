---
title: "컴퓨터 사용"
sourceUrl: https://orca.dev/docs/cli/computer-use
checkedAt: "2026-12-30T01:03:35.465Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

접근성 트리, 스크린샷, 안전한 UI 작업을 통해 에이전트에서 로컬 데스크톱 앱을 구동합니다.

`orca computer` CLI를 사용하면 에이전트가 기본 데스크톱 앱을 검사하고 제어할 수 있습니다. 즉, 실행 중인 앱 목록을 표시하고, 접근성 트리를 읽고, 컨트롤을 클릭하고, 값을 설정하고, 텍스트를 입력하고, 스크롤하고, 스크린샷을 찍을 수 있습니다. 터미널이나 내장 브라우저가 아닌 OS나 타사 앱을 구동해야 하는 작업에 사용하세요.

베타

컴퓨터를 사용하려면 플랫폼별로 기본 도우미가 제공되며 접근성(및 macOS에서는 화면 녹화) 권한이 필요합니다. 명령 표면은 기술을 구축하기에 충분히 안정적이지만 플래그 이름은 여전히 ​​바뀔 수 있습니다.

## [최초 설정](/orca-docs-ko/docs/cli/computer-use/#first-time-setup)`Copy Anchor Link`(앵커 링크 복사)

런타임 및 권한을 확인하세요.

`Copy Text`(텍스트 복사)

```
orca status --json
orca computer permissions --json
orca computer capabilities --json
```

`permissions`에서 누락된 항목이 보고되면 시스템 설정에서 `Orca Computer Use`(Orca 컴퓨터 사용)에 접근성(및 macOS의 화면 녹화)을 부여한 다음 `permissions --json`을 다시 실행하여 확인하세요.

## [스냅샷 → 작업 → 스냅샷](/orca-docs-ko/docs/cli/computer-use/#snapshot--act--snapshot)`Copy Anchor Link`(앵커 링크 복사)

모든 상호작용은 동일한 루프를 따릅니다. 즉, 앱의 현재 상태를 읽고 특정 요소에 대해 작업을 수행한 다음 상태를 다시 읽어 결과를 확인합니다.

`Copy Text`(텍스트 복사)

```
orca computer list-apps --json
orca computer get-app-state --app com.spotify.client --json
orca computer click --app com.spotify.client --element-index 42 --json
```

요소 인덱스는 최신 `get-app-state` 결과에만 적용되며 **연속적이지 않을 수 있습니다**. `--json` 출력에서는 `result.snapshot.treeText`에서 트리를 읽습니다. `elementCount`를 보고 인덱스를 만들어 내지 않습니다. 탐색, 포커스 변경, 스크롤 또는 앱 다시 렌더링 후에는 인덱스를 재사용하기 전에 상태를 새로 고칩니다.

작업 결과는 마지막으로 확인한 해당 창 상태 이후 변경된 접근성 트리 줄만 반환합니다(`~` 변경, `+` 추가, `-` 제거). 변경된 줄은 `snapshot.treeDiff`로 표시됩니다. 전체 트리를 가져오려면 `--full-tree`를 전달합니다. 큰 창에서 특정 컨트롤 하나를 찾으려면 `get-app-state --query <text>`을 사용해 일치하는 요소와 그 상위 요소만 출력하고 `--max-elements <n>`으로 출력량을 제한합니다. 창이 스냅샷 제한보다 크면 트리가 잘린 위치에 `... N more not shown (snapshot limit)`이 표시됩니다. `get-app-state --element-index <n>`은 해당 요소의 하위 트리만 읽으므로 잘린 자식 요소의 상위 요소를 전달해야 자식 요소를 볼 수 있습니다.

## [앱 기다리기](/orca-docs-ko/docs/cli/computer-use/#waiting-for-the-app)`Copy Anchor Link`(앵커 링크 복사)

작업 사이에 일정 시간 대기하는 대신 앱에 다음으로 표시되어야 할 항목을 기다립니다. `wait`은 조건이 충족되는 즉시 반환하고 일치하는 요소나 창을 출력하며, `--timeout`밀리초(기본값 10000, 최대 120000)가 지나면 `wait_timeout` 오류로 실패합니다.

`Copy Text`(텍스트 복사)

```
orca computer wait --app com.apple.TextEdit --text "Saved" --json
orca computer wait --app com.apple.TextEdit --enabled "Continue" --json
orca computer wait --app com.apple.TextEdit --window-title "Save As" --json
```

`--text`은 `get-app-state --query`와 같은 방식으로 요소 줄을 일치시킵니다. `--enabled`은 해당 텍스트를 포함하는 요소가 있고 그중 비활성화된 요소가 없을 때 충족됩니다. `--window-title`는 `list-windows`에서 보고한 창 제목을 확인합니다(Windows에서는 기본 창의 제목만 확인). `wait`은 앱을 읽기만 하며 앱이나 창이 아직 없으면 계속 확인합니다. `--enabled`에는 제공자가 비활성화된 요소를 표시하는 런타임(`capabilities`의 `supports.observation.disabledState`)이 필요합니다.

## [다중 창 앱](/orca-docs-ko/docs/cli/computer-use/#multi-window-apps)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca computer list-windows --app com.microsoft.edgemac --json
orca computer get-app-state --app com.microsoft.edgemac --window-id <id> --json
orca computer click --app com.microsoft.edgemac --window-id <id> --element-index 12 --json
```

목록의 ID가 `none`가 아니면 안정적인 `--window-id`을 우선 사용하고, 그렇지 않으면 `--window-index`을 사용합니다.

## [앱 선택](/orca-docs-ko/docs/cli/computer-use/#selecting-an-app)`Copy Anchor Link`(앵커 링크 복사)

`list-apps`에서 반환된 번들 ID를 선호합니다.

`Copy Text`(텍스트 복사)

```
orca computer get-app-state --app com.microsoft.edgemac --json
```

앱 이름은 명확해야 작동합니다(`--app Spotify`). 번들 ID와 이름이 모두 충돌하는 경우에만 `--app pid:<number>`를 사용하세요.

macOS에서는 메뉴 막대 앱처럼 Dock 아이콘이 없는 앱도 창을 표시하는 동안 목록에 나타나며 `accessory: true`로 표시됩니다.

## [앱 시작](/orca-docs-ko/docs/cli/computer-use/#starting-an-app)`Copy Anchor Link`(앵커 링크 복사)

`list-apps`에는 실행 중인 앱만 표시됩니다. 현재 작업을 방해하지 않고 닫힌 앱을 시작하려면 `launch-app`를 사용합니다.

`Copy Text`(텍스트 복사)

```
orca computer launch-app TextEdit --json
```

이 명령은 macOS와 Windows에 앱을 백그라운드에서 시작하도록 요청하며 이미 실행 중인 앱에는 영향을 주지 않습니다. 일부 앱은 스스로 앞으로 나올 수 있으므로 결과의 `delivery`에서 앱이 전면에 표시되었는지 확인할 수 있습니다. 대신 앱을 앞으로 가져오려면 `--activate`를 사용합니다. Linux에서는 아직 지원되지 않습니다.

## [사용 가능한 작업](/orca-docs-ko/docs/cli/computer-use/#available-actions)`Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
orca computer click --app <app> --element-index <i> --json
orca computer set-value --app <app> --element-index <i> --value "text" --json
orca computer type-text --app <app> --text "text" --json
orca computer type-text --app <app> --element-index <i> --text "text" --json
orca computer press-key --app <app> --key Return --json
orca computer hotkey --app <app> --key CmdOrCtrl+A --json
orca computer paste-text --app <app> --text "text" --json
orca computer scroll --app <app> --element-index <i> --direction down --json
orca computer drag --app <app> --from-x 100 --from-y 100 --to-x 300 --to-y 300 --json
orca computer perform-secondary-action --app <app> --element-index <i> --action <name> --json
```

원시 `type-text` 또는 `press-key`보다 의미 체계 작업(`click`, `set-value`, `perform-secondary-action`)을 선호합니다. 이는 접근성 요소를 직접 대상으로 하며 키보드 입력이 수행하지 않는 포커스 변경에도 유지됩니다.

`hotkey`과 `press-key`는 앱 종료 또는 닫기, 로그아웃, 화면 잠금, 강제 종료, 세션 종료를 수행하는 단축키를 거부합니다. 예를 들어 macOS에서는 `Cmd+Q`, `Shift+Cmd+Q`, `Ctrl+Cmd+Q`, `Option+Cmd+Esc`, Windows에서는 `Alt+F4`, `Win+L`, Linux에서는 `Ctrl+Q`, `Alt+F4`, `Super+L`, `Ctrl+Alt+Delete`가 해당합니다. 오류 코드는 `system_shortcut_blocked`입니다. 그래도 단축키를 보내려면 `--allow-system-shortcut`를 전달합니다.

`type-text --element-index <i>`은 해당 필드에 포커스를 주거나 창을 앞으로 가져오지 않고 필드의 캐럿 위치에 텍스트를 삽입합니다. macOS, Linux, Windows에서 작동합니다. macOS와 UI Automation 값으로 작성하는 Windows 필드에서는 캐럿 위치를 보고하지 않는 필드의 끝에 텍스트를 삽입합니다. 앱이 응답 과정에서 자체 창을 앞으로 가져올 수도 있으므로 `action.delivery`를 확인합니다.

macOS에서는 작업이 백그라운드에서 실행됩니다. 대상 앱을 앞으로 가져오지 않고 현재 전면 앱과 키 창이 그대로 유지되며 포인터도 움직이지 않으므로, 에이전트가 다른 창을 조작하는 동안 계속 작업할 수 있습니다. 각 작업 결과에는 `action.delivery`(`background` 또는 `foreground`)이 보고됩니다. Chromium 또는 Electron 앱의 드래그나 게임처럼 앱이 백그라운드 입력을 무시할 때만 `--restore-window`를 전달합니다. 이 옵션은 앱을 앞으로 가져와 실제 포인터와 키보드를 사용하며, 그동안 사용자가 포인터를 움직이지 않았다면 작업 후 원래 위치로 되돌립니다. 일부 시작 창처럼 포커스를 받을 수 없는 창도 해당 지점이 다른 창에 가려져 있지 않으면 클릭을 받으며, 클릭으로 다른 항목을 열지 않은 한 이후 전면 앱이 다시 돌아옵니다. 번들 스킬은 에이전트가 이 옵션을 임의로 추가하지 않고 먼저 사용자에게 묻도록 안내하며 오류 메시지도 같은 내용을 알립니다. 팝업 메뉴와 웹 `<select>` 컨트롤은 클릭 대신 `set-value`으로 설정합니다. Linux에서는 접근성 작업을 통한 요소 클릭, `set-value`, `type-text --element-index`, 보조 작업이 백그라운드에서 실행됩니다. 실제 포인터나 포커스된 창이 필요한 작업은 `--restore-window`를 전달하지 않으면 거부됩니다. Wayland에서는 합성 입력이 네이티브 창에 전달되지 않으므로 이 옵션을 사용해도 거부됩니다. Windows에서는 컨트롤이 지원할 경우 요소 클릭, `set-value`(슬라이더 포함), 스크롤, 보조 작업(`Invoke`, `Toggle`, `Select`, `Expand`, `Collapse`, `ScrollToVisible`)이 포인터를 움직이거나 키를 전송하지 않고 UI Automation을 통해 실행됩니다. 텍스트 상자에서는 `type-text --element-index`도 작동합니다. 일부 앱은 이 방식으로 조작해도 자체 창을 앞으로 가져옵니다(WPF 앱은 이러한 작업 대부분에서 그렇게 동작함). 대상 창이 앞으로 나오면 `action.delivery`에서 항상 `foreground`를 보고합니다. 좌표 클릭, 오른쪽 클릭, 드래그처럼 실제 마우스가 필요한 작업은 `--restore-window`을 전달하지 않으면 거부됩니다. 이 옵션을 사용하면 대상 창만 앞으로 나오고 포인터는 원래 위치로 돌아갑니다. 창이 전면에 없을 때 키보드 입력(인덱스 없는 `type-text`, `press-key`, `hotkey`, `paste-text`)도 같은 방식으로 거부됩니다.

접근성 대상으로 지정하지 못하면 좌표를 신중하게 대안으로 사용합니다.

`Copy Text`(텍스트 복사)

```
orca computer click --app com.apple.Safari --x 120 --y 340 --json
orca computer drag --app <app> --from-element-index 3 --to-element-index 9 --json
```

## [민감한 입력](/orca-docs-ko/docs/cli/computer-use/#sensitive-input)`Copy Anchor Link`(앵커 링크 복사)

쉘 기록에 기록되지 않도록 stdin을 통해 비밀을 전달하십시오.

`Copy Text`(텍스트 복사)

```
printf '%s' "$TEXT" | orca computer set-value \
  --app com.apple.Safari --element-index 7 --value-stdin --json
```

`--text-stdin`은 `type-text` 및 `paste-text`에 대해 동일한 방식으로 작동합니다.

Linux와 Windows에서는 도우미가 실행되는 동안 작업 페이로드가 로컬 작업 파일도 잠시 거칩니다. stdin을 사용하면 비밀이 셸 기록에 남지 않지만 모든 로컬 관찰자에게서 숨겨지는 것은 아닙니다. 작업에 명시적으로 필요하지 않다면 비밀을 전송하지 않습니다.

## [스크린샷](/orca-docs-ko/docs/cli/computer-use/#screenshots)`Copy Anchor Link`(앵커 링크 복사)

`get-app-state`은 접근성 트리와 기본적으로 스크린샷을 반환합니다. `--json`를 사용하면 이미지 바이트를 디스크에 쓰고 응답에 포함하지 않으며 `screenshot.path`에 경로를 반환합니다. 이 옵션을 사용하지 않으면 출력에 저장된 파일 이름이 표시됩니다. 픽셀이 필요하지 않을 때는 `--no-screenshot`를 전달하면 더 빠르고 페이로드가 작아집니다. 캡처 전에 숨겨졌거나 최소화된 창을 표시하려면 `--restore-window`를 전달합니다. 픽셀은 유지하면서 전송 바이트를 줄이려면 `--screenshot-scale 1`으로 이미지를 창 포인트당 1픽셀로 제한하고(Retina 캡처는 그렇지 않으면 2픽셀), `--screenshot-max-edge <px>`으로 긴 변의 길이를 제한하며, `--screenshot-format jpeg`로 JPEG 인코딩합니다. `screenshot.format`과 `screenshot.scale`에서 반환된 내용을 확인할 수 있습니다. macOS에서는 최소화되었거나 숨겨졌거나 다른 Stage Manager 스테이지에 있는 창에 픽셀이 없으므로 접근성 트리는 반환되지만 스크린샷은 실패합니다. 다른 Space에 있는 창은 캡처됩니다.

Wayland에서는 KDE Plasma, Hyprland, Sway에서 스크린샷이 작동합니다. Hyprland와 Sway에서는 `grim`, GdkPixbuf, `hyprctl` 또는 `swaymsg`이 필요합니다. Orca은 프로세스 ID와 제목으로 대상 창을 찾아 해당 영역을 캡처하므로 겹쳐진 다른 창이 이미지에 나타날 수 있습니다.

KDE Plasma에서 Orca은 KWin에 창 위치를 요청하고 `xdg-desktop-portal`(`xdg-desktop-portal-kde` 사용)를 통해 데스크톱 스크린샷을 찍은 다음 창 영역으로 자릅니다. 포털은 이 스크린샷을 Pictures 폴더에 저장하고 Orca이 이를 읽은 뒤 삭제합니다. 첫 스크린샷을 찍으면 데스크톱에서 앱의 스크린샷 촬영 허용 여부를 묻습니다. 프롬프트에 답한 다음 `get-app-state`을 다시 실행합니다. `get-app-state`이 대기를 포기한 뒤 프롬프트에 답하면 포털이 해당 스크린샷 하나를 Pictures에 남길 수 있습니다. 거부하면 데스크톱 권한 설정에서 다시 허용할 때까지 스크린샷이 계속 실패합니다. KDE 창이 다른 창에 가려진 경우에는 다른 창의 이미지 대신 스크린샷 오류를 반환합니다.

GNOME은 앱에 창 위치를 알려 주지 않으므로 스크린샷 오류를 반환합니다. 어떤 Wayland 데스크톱에서든 창이 최소화되었거나 다른 작업 공간에 있거나, 둘 이상의 창과 일치하거나, 접근성 경계와 크기가 다르면 `get-app-state`은 접근성 트리와 함께 스크린샷 오류를 반환합니다.

## [에이전트에서 사용](/orca-docs-ko/docs/cli/computer-use/#use-it-from-an-agent)`Copy Anchor Link`(앵커 링크 복사)

함께 제공되는 `orca-computer-use` 스킬에는 동일한 명령 인터페이스와 안전 지침이 들어 있습니다. [Node.js 22.20 이상](/orca-docs-ko/docs/cli/skills/#installable-orca-skills)을 사용해 에이전트의 스킬 디렉터리에 설치합니다.

`Copy Text`(텍스트 복사)

```
npx skills add https://github.com/stablyai/orca --skill orca-computer-use
```

스킬이 검색되는 방식은 [스킬 레지스트리 및 MCP](/orca-docs-ko/docs/cli/skills/)를 참조합니다.

이 스킬의 이전 이름은 `computer-use`이었습니다. 해당 이름을 사용하는 기존 Orca CLI 요청도 계속 지원됩니다. 에이전트 호출에는 `$orca-computer-use`을 사용합니다. Orca은 검증되었고 수정되지 않은 설치를 스킬 업데이터로 마이그레이션하며, 편집된 사본은 유지합니다. 이전 공유 폴더는 기존 에이전트 프로필을 위한 전달 링크로 남을 수 있습니다.

## [다음 단계](/orca-docs-ko/docs/cli/computer-use/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [Orca CLI 개요](/orca-docs-ko/docs/cli/overview/) — 나머지 CLI 인터페이스(작업 트리, 터미널, 브라우저)를 살펴봅니다.
-   [스킬 레지스트리 및 MCP](/orca-docs-ko/docs/cli/skills/) — 이 CLI를 에이전트에 배포하는 방법을 설명합니다.
