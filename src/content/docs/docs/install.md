---
title: "설치"
sourceUrl: https://orca.dev/docs/install
checkedAt: "2026-12-31T01:04:59.473Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

macOS, Windows(x64 및 ARM64), Linux용 Orca을 다운로드하고 설치합니다. 자동 업데이트를 구성하거나 RC 시험판 빌드를 사용하도록 선택할 수도 있습니다.

## [다운로드](/orca-docs-ko/docs/install/#download)`Copy Anchor Link`(앵커 링크 복사)

Orca은 데스크톱 앱입니다. GitHub에서 사용 중인 플랫폼의 최신 빌드를 다운로드합니다.

`Download latest release`(최신 릴리스 다운로드)

-   **macOS:** [Apple Silicon](https://github.com/stablyai/orca/releases/latest/download/orca-macos-arm64.dmg) · [Intel](https://github.com/stablyai/orca/releases/latest/download/orca-macos-x64.dmg)

-   **Windows:** [x64 설치 프로그램](https://github.com/stablyai/orca/releases/latest/download/orca-windows-setup.exe) · [ARM64 설치 프로그램](https://github.com/stablyai/orca/releases/latest/download/orca-windows-setup-arm64.exe)

-   **Linux:** AppImage [x64](https://github.com/stablyai/orca/releases/latest/download/orca-linux.AppImage) · [arm64](https://github.com/stablyai/orca/releases/latest/download/orca-linux-arm64.AppImage) · [.deb](https://github.com/stablyai/orca/releases) · [.rpm](https://github.com/stablyai/orca/releases) — 어떤 패키지를 선택할지는 [Linux](/orca-docs-ko/docs/install/#linux)를 참조합니다.

-   이전 버전: [GitHub Releases](https://github.com/stablyai/orca/releases)

### [Homebrew (macOS)](/orca-docs-ko/docs/install/#homebrew-macos)`Copy Anchor Link`(앵커 링크 복사)

Orca은 또한 Homebrew 캐스크로 게시되어 모든 안정 릴리스에서 자동 범프됩니다.

`Copy Text`(텍스트 복사)

```
brew install --cask stablyai/orca/orca
```

`brew upgrade --cask stablyai/orca/orca`은 새 안정 빌드를 반영합니다. 항상 전체 이름을 사용해야 합니다. 이름만 `orca`로 지정하면 관련 없는 Plotly cask가 설치됩니다. 이 cask는 안정 채널을 따릅니다. RC 빌드는 위의 GitHub Releases 링크를 사용하거나 [업데이트](/orca-docs-ko/docs/install/#updates)에 설명된 앱 내 **`Check for Updates`(업데이트 확인)** 흐름을 사용합니다.

## [첫 실행](/orca-docs-ko/docs/install/#first-launch)`Copy Anchor Link`(앵커 링크 복사)

처음 실행 시 Orca은 다음을 수행합니다.

- 저장소를 추가할 수 있도록 홈 디렉토리에 대한 액세스를 요청하세요.
- `~/.claude`, `~/.codex` 및 Ghostty 터미널 설정(있는 경우)을 가져오도록 제안합니다.
- 첫 번째 저장소를 추가하는 빈 랜딩 화면으로 이동하세요.

## [업데이트](/orca-docs-ko/docs/install/#updates)`Copy Anchor Link`(앵커 링크 복사)

Orca는 **`stable`(안정)** 채널에서 업데이트를 확인합니다. **`Settings → General → Updates`(설정 → 일반 → 업데이트)**에서 자동 설치 없이 확인하려면 **`Check`(확인)**, 백그라운드에서 업데이트를 다운로드한 뒤 **`Restart to Update`(업데이트하려면 다시 시작)**로 설치하려면 **`Install`(설치)**, 백그라운드 확인을 중지하려면 **`Off`(끄기)**를 선택합니다. 기존 설치의 기본값은 `Check`(확인)입니다. `Off`(끄기) 상태에서도 팀 정책으로 비활성화되지 않았다면 수동 확인이 가능하며, 필수 팀 업데이트는 로컬 설정보다 우선할 수 있습니다. 자동 설치는 확인 주기, 채널 및 업데이트 지연 설정을 따릅니다. 설치로 인해 실행 중이거나 시작 중인 인프로세스 터미널이 종료되거나, WSL 이동이 진행 중이거나, 창 상태를 저장할 수 없는 경우 Orca가 기다립니다. 에이전트 CLI 업데이트 확인은 **`Settings → Agents`(설정 → 에이전트)**에서 별도 스위치로 제어합니다.

에이전트를 재개해야 하거나 업데이트에 사용자의 확인이 필요하면 상태 표시줄에 칩이 표시됩니다. 칩을 열면 에이전트 재개 작업과 Orca, 서버, 스킬, 에이전트 CLI의 업데이트를 확인할 수 있습니다.

안정 릴리스는 검증을 거칩니다. **RC (release candidate)** 빌드는 새 기능을 먼저 제공하며, 종종 매일 배포됩니다.

Linux에서 Orca이 업데이트를 직접 적용할 수 있는지는 설치한 패키지에 따라 다릅니다. 패키지를 선택하기 전에 [Linux](/orca-docs-ko/docs/install/#linux)를 참조합니다.

RC 채널을 영구적으로 사용하도록 설정하는 앱 내 옵션은 없습니다. **`Check for Updates`(업데이트 확인)**([`Settings → General → Updates`(설정 → 일반 → 업데이트)](/orca-docs-ko/docs/settings/) 또는 앱 / `Help`(도움말) 메뉴)를 보조 키와 함께 클릭하면 다음과 같이 동작합니다.

| 보조 키 | 효과 |
| --- | --- |
| **Shift+클릭** | 최신 **RC** 시험판을 포함합니다. |
| **Cmd+클릭**(macOS) / **Ctrl+클릭**(Windows/Linux) | 최신 **perf**\-tagged 시험판을 포함합니다. |
| **Option+클릭**(macOS만 해당) | Orca의 호환성 검사를 통과한 **검증된 로컬 macOS 빌드**를 선택합니다. |

[GitHub Releases 페이지](https://github.com/stablyai/orca/releases)에서 원하는 빌드를 직접 다운로드할 수도 있습니다.

현재 업데이트가 마음에 들지 않음

이전 버전은 항상 [GitHub 릴리스 페이지](https://github.com/stablyai/orca/releases)에서 사용할 수 있습니다. Orca은 되돌아가도 작업 트리 데이터를 강제로 다운그레이드하지 않습니다.

## [플랫폼별 참고 사항](/orca-docs-ko/docs/install/#platform-notes)`Copy Anchor Link`(앵커 링크 복사)

### [macOS](/orca-docs-ko/docs/install/#macos)`Copy Anchor Link`(앵커 링크 복사)

Orca에는 macOS 13.4 이상이 필요합니다. 이전 Mac은 앱 내 업데이터를 통해 마지막 호환 버전을 계속 사용합니다. macOS 13.0~13.3 사용자는 Orca을 업그레이드하기 전에 macOS를 업데이트할 수 있습니다. Orca은 서명 및 공증되어 있습니다. 첫 실행 시 macOS에서 확인을 요청할 수 있으며 Electron 기반 앱에서는 정상적인 동작입니다.

### [Windows](/orca-docs-ko/docs/install/#windows)`Copy Anchor Link`(앵커 링크 복사)

기본 셸은 [`Settings → Terminal`(설정 → 터미널)](/orca-docs-ko/docs/settings/)에서 PowerShell 또는 CMD로 설정할 수 있습니다. 대부분의 사용자에게는 PowerShell이 적합합니다. 번들 `orca` 명령은 네이티브 프로그램이므로 Visual C++ Redistributable 없이 실행됩니다.

Windows on Arm에서는 네이티브 빌드인 ARM64 설치 프로그램을 사용합니다. 자동 업데이트도 ARM64 업데이트 채널을 계속 사용합니다.

설치 프로그램에서 Orca를 설치할 위치를 묻습니다. 이미 다른 파일이 들어 있는 폴더를 선택하면 Orca는 그 아래의 `Orca` 하위 폴더에 설치됩니다. 업데이트는 선택한 폴더에 계속 설치됩니다. 나중에 Orca를 이동하려면 설치 프로그램을 다시 실행해 새 폴더를 선택합니다.

무인 설치를 하려면 `/D=`로 폴더를 전달합니다. 경로에 공백이 있더라도 따옴표 없이 반드시 마지막 인수로 지정합니다.

`Copy Text`(텍스트 복사)

```
.\orca-windows-setup.exe /S /D=D:\Apps\Orca
```

Orca는 설정, 업데이트 다운로드 파일, 터미널 호스트의 복사본을 계속 Windows 사용자 프로필에 보관합니다.

### [Linux](/orca-docs-ko/docs/install/#linux)`Copy Anchor Link`(앵커 링크 복사)

각 릴리스에는 x64와 arm64용 Linux 패키지 세 종류인 **AppImage**, **`.deb`**, **`.rpm`**가 제공됩니다. 모두 같은 앱을 포함하며 업데이트를 받는 방식만 다르므로 그 차이를 기준으로 선택합니다.

| 패키지 | 선택 기준 | 업데이트 방식 |
| --- | --- | --- |
| **AppImage** | macOS 및 Windows처럼 Orca이 직접 업데이트하기를 원하는 경우 | Orca이 업데이트를 다운로드하여 현재 파일에 적용합니다. |
| **`.deb`** | Debian 또는 Ubuntu에서 `apt`로 소프트웨어를 관리하는 경우 | Orca이 새 버전을 알리고 설치 명령을 제공합니다. |
| **`.rpm`** | `dnf`, `yum` 또는 `zypper`로 소프트웨어를 관리하는 경우 | `.deb`과 같습니다. |

AppImage는 아키텍처별 고정 다운로드 링크를 제공합니다. x64는 [`orca-linux.AppImage`](https://github.com/stablyai/orca/releases/latest/download/orca-linux.AppImage), arm64는 [`orca-linux-arm64.AppImage`](https://github.com/stablyai/orca/releases/latest/download/orca-linux-arm64.AppImage)입니다. GitHub 릴리스 자산에는 실행 권한 비트가 없으므로 처음 실행하기 전에 `chmod +x`가 필요합니다. `.deb` 및 `.rpm` 파일 이름에는 버전과 아키텍처가 포함되며 두 형식의 아키텍처 표기가 서로 다릅니다(`orca-ide_<version>_amd64.deb` 또는 `_arm64.deb`, `orca-ide-<version>.x86_64.rpm` 또는 `.aarch64.rpm`). 따라서 고정 URL 대신 [Releases 페이지](https://github.com/stablyai/orca/releases)에서 다운로드합니다.

#### [업데이트 방식](/orca-docs-ko/docs/install/#how-updating-works)`Copy Anchor Link`(앵커 링크 복사)

**AppImage는 자동으로 업데이트됩니다.** 자동 업데이트를 원하면 이 패키지를 선택합니다. Orca이 새 릴리스를 확인한 뒤 **`Update`(업데이트)**를 클릭하면 macOS 및 Windows와 같은 방식으로 현재 AppImage를 교체합니다.

**`.deb`과 `.rpm`는 자동으로 업데이트되지 않습니다.** Orca은 새 버전을 감지해 패키지를 다운로드한 뒤 **`Copy command`(명령 복사)** 버튼을 제공합니다. 명령을 다시 입력하지 말고 복사합니다. Orca은 모든 프로그램을 신뢰할 수 있는 시스템 디렉터리의 절대 경로로 확인하고 패키지 경로를 작은따옴표로 묶으므로 붙여 넣는 명령은 다음과 같은 형태입니다.

`Copy Text`(텍스트 복사)

```
/usr/bin/sudo /usr/bin/apt -o Binary::file::APT::Sandbox::User=root install -- '/home/you/.cache/orca-updater/pending/orca-ide_1.4.194_amd64.deb'
```

표시되는 패키지 관리자는 시스템에 실제로 설치된 항목에 따라 달라집니다. `.deb`에는 `apt`을 우선 사용하고 없으면 `dpkg -i`를 사용합니다. `.rpm`에는 `zypper`, `dnf`, `yum`, `rpm -Uvh` 순으로 사용합니다. 다운로드 디렉터리는 `XDG_CACHE_HOME`가 설정되어 있으면 그 값을 따르고, 설정되어 있지 않으면 `~/.cache`을 사용합니다.

**명령을 실행하기 전에 Orca을 종료하고**, 설치가 끝나면 다시 엽니다. 실행 중인 애플리케이션의 파일을 교체하는 작업이므로 패키지 관리자가 활성 프로세스 아래에서 파일을 안전하게 바꿀 수 없습니다. Orca은 의도적으로 권한을 높여 이 작업을 대신 수행하지 않습니다. 시스템 패키지 설치에는 root 권한이 필요하고 `orca serve`은 권한이 없는 사용자로 실행되며 헤드리스 컴퓨터에는 인증을 요청할 에이전트가 없기 때문입니다. VS Code와 Signal도 `.deb`에서 같은 방식을 사용합니다.

**배포판에서 관리하는 빌드는 그대로 둡니다.** AUR 빌드나 Nix derivation처럼 다시 패키징된 Orca을 실행하는 경우, Orca은 자신이 제어할 수 있는 패키지 관리자가 이 설치를 소유하지 않는다는 사실을 감지하고 적용할 수 없는 다운로드를 더 이상 제안하지 않습니다. 새 버전이 있다는 사실은 계속 알리므로 평소 사용하는 방식으로 업데이트할 수 있습니다.

계획: 서명된 apt/yum 저장소

[#18086](https://github.com/stablyai/orca/issues/18086)는 운영 체제 패키지 관리자가 다른 패키지처럼 Orca 업데이트를 관리하도록 서명된 저장소를 게시하는 작업을 추적합니다. 아직 이 저장소는 없습니다. 현재 `.deb` 및 `.rpm` 업데이트에는 위에서 설명한 수동 단계가 필요합니다.

#### [CLI 명령은 `orca-ide`](/orca-docs-ko/docs/install/#the-cli-command-is-orca-ide)`Copy Anchor Link`(앵커 링크 복사)

Linux에서 [Orca CLI](/orca-docs-ko/docs/cli/reference/)는 `orca`가 아니라 **`orca-ide`**로 설치됩니다. Ubuntu와 기타 GNOME 데스크톱에 기본 포함된 화면 읽기 프로그램인 GNOME Orca이 이미 `/usr/bin/orca` 이름을 사용하므로 Orca은 이를 가리지 않습니다. 같은 이유로 `.deb` 및 `.rpm` 패키지 이름도 `orca-ide`입니다.

-   `.deb`과 `.rpm`는 설치할 때 `orca-ide`를 `PATH`에 `/usr/bin/orca-ide`라는 이름으로 배치합니다.
-   AppImage에서는 [`Settings → General → Command line`(설정 → 일반 → 명령줄)](/orca-docs-ko/docs/settings/)에서 CLI를 등록합니다. 그러면 `~/.local/bin/orca-ide`이 설치됩니다.
-   Orca 자체 터미널에서는 이름만 `orca`으로 입력해도 작동합니다. Orca은 자신이 관리하는 터미널의 `PATH`에 shim을 추가하므로 그곳에서 실행되는 에이전트와 스크립트는 macOS 및 Windows와 같은 명령을 사용합니다.
-   헤드리스 호스트에서 패키지로 설치한 `orca serve`는 시작할 때 `orca`이라는 이름의 파일을 `~/.local/bin`에 작성합니다. 단, 자신이 소유하지 않은 파일이 이미 해당 이름을 사용 중이면 덮어쓰지 않습니다. 파일은 *시작 과정에서* 만들어지므로 서버를 시작하는 데 사용할 수 없습니다. 최초 실행에는 항상 [`orca-ide serve`](/orca-docs-ko/docs/remote-servers/)을 사용합니다.

`command -v orca`으로 확인하지 마세요. GNOME 데스크톱에서는 이 명령이 성공하지만 화면 읽기 프로그램을 가리킵니다. 사용자의 셸에서는 `orca-ide`를 사용하고 Orca 내부에서는 `orca`를 사용합니다. 화면 읽기 프로그램을 사용하지 않으며 어디서나 짧은 이름을 쓰고 싶다면 직접 링크를 만듭니다.

`Copy Text`(텍스트 복사)

```
ln -s "$(command -v orca-ide)" ~/.local/bin/orca
```

## [다음 단계](/orca-docs-ko/docs/install/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [첫 3개 에이전트 세션](/orca-docs-ko/docs/first-session/) — 저장소를 추가하고 세 에이전트를 병렬로 실행한 다음 첫 diff를 검토합니다.
-   [지원 에이전트](/orca-docs-ko/docs/agents/supported/) — 사전 구성된 모든 코딩 CLI와 기본 권한 설정을 확인합니다.
-   [Orca 실행 방법](/orca-docs-ko/docs/ways-to-run/) — SSH, Remote Orca Server 또는 클라우드 VM에서 에이전트를 실행합니다.
