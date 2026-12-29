---
title: "WSL 호스트"
sourceUrl: https://orca.dev/docs/wsl-hosts
checkedAt: "2026-12-29T01:04:14.988Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Windows의 WSL 배포판 안에서 프로젝트의 git, 파일, 터미널을 기본 Linux 방식으로 실행합니다.

Windows에서 Orca은 WSL 2 배포판을 호스트로 사용할 수 있습니다. Orca은 배포판 안에서 소형 Orca 서버를 실행하므로 해당 호스트 프로젝트의 git, 파일 접근, 터미널이 Windows 경로를 거치지 않고 Linux에서 기본 방식으로 실행됩니다.

Windows 전용

WSL 호스트에는 Windows의 Orca과 WSL 2 배포판이 필요합니다. WSL 1 배포판도 목록에는 표시되지만 호스트를 실행할 수 없습니다.

## [WSL 호스트 켜기 또는 끄기](/orca-docs-ko/docs/wsl-hosts/#turning-wsl-hosts-on-or-off) `Copy Anchor Link`(앵커 링크 복사)

WSL 호스트는 기본적으로 켜져 있습니다. 스위치는 `Settings → Remote hosts`(설정 → 원격 호스트)의 `WSL hosts`(WSL 호스트) 섹션에 있으며 레이블은 `WSL distros as hosts`(WSL 배포판을 호스트로 사용)입니다.

이 기능을 끄면 다음과 같이 동작합니다.

-   새 WSL 호스트를 추가할 수 없습니다.
-   프로젝트를 WSL 호스트로 이동할 수 없습니다.
-   Orca은 저장된 WSL 호스트에 자동으로 연결하지 않습니다. 사용자가 연결할 때까지 프로젝트, 터미널, 파일 미리 보기가 로드되지 않으며 터미널을 열어도 연결되지 않습니다.
-   이미 저장한 호스트는 `Connect`(연결) 또는 `Start`(시작)를 사용하거나 사이드바에서 해당 프로젝트 옆의 표시를 클릭해 수동으로 연결하면 계속 프로젝트를 제공합니다. 연결할 때 중지된 배포판은 시작됩니다. 이후에는 남은 세션 동안 호스트가 자동으로 다시 연결됩니다.

## [배포판 추가](/orca-docs-ko/docs/wsl-hosts/#adding-a-distro) `Copy Anchor Link`(앵커 링크 복사)

1.  `Settings → Remote hosts`(설정 → 원격 호스트)를 열고 `WSL hosts`(WSL 호스트) 섹션에서 `Add WSL distro`(WSL 배포판 추가)를 클릭합니다. `Add a project`(프로젝트 추가)에서 시작해 `Add remote host… → Add WSL distro`(원격 호스트 추가… → WSL 배포판 추가)를 선택해도 됩니다.
2.  배포판을 선택합니다. 각 배포판에는 `Running`(실행 중) 또는 `Stopped`(중지됨) 상태가 표시됩니다.
3.  `Add host`(호스트 추가)를 클릭합니다.

중지된 배포판도 추가할 수 있습니다. 이때 버튼에는 `Start and add`(시작 및 추가)가 표시되고 Orca이 먼저 배포판을 시작합니다. 최초 설정에서는 배포판에 Orca 서버를 설치하고 시작하므로 1분 정도 걸릴 수 있습니다.

## [`Connect on launch`(실행 시 연결)](/orca-docs-ko/docs/wsl-hosts/#connect-on-launch) `Copy Anchor Link`(앵커 링크 복사)

저장된 각 호스트에는 기본적으로 켜져 있는 `Connect on launch`(실행 시 연결) 스위치가 있습니다. 스위치가 켜져 있고 배포판이 이미 실행 중이면 Orca이 앱 실행 시 호스트에 연결합니다. Orca은 실행 시 연결만을 위해 중지된 배포판을 시작하지 않습니다. 중지된 배포판을 시작하려면 `Start`(시작)를 클릭하거나, 호스트에서 터미널을 열거나, `Connect`(연결)를 클릭합니다. WSL 호스트 기능이 꺼져 있다면 먼저 호스트를 연결해야 하며, 터미널을 열어도 연결하거나 시작하지 않습니다.

## [`\\wsl.localhost` 프로젝트를 호스트로 이동](/orca-docs-ko/docs/wsl-hosts/#moving-wsllocalhost-projects-onto-a-host) `Copy Anchor Link`(앵커 링크 복사)

`\\wsl.localhost\<distro>\…` 경로에서 연 프로젝트는 이동하기 전까지 Windows에서 계속 실행됩니다. 직접 이동하려면 사이드바의 프로젝트 메뉴에서 `Move to <distro> host…`(<distro> 호스트로 이동…)를 선택합니다.

배포판이 실행 중일 때 Orca이 프로젝트를 호스트로 옮기도록 제안하는 카드를 표시할 수도 있습니다. `Not now`(나중에)는 카드를 일주일 동안 숨기며, 이후 Orca이 다시 묻지만 프로젝트를 임의로 이동하지는 않습니다. `Don't ask again`(다시 묻지 않기)을 선택하면 해당 배포판에 대해 더 이상 묻지 않습니다.

WSL 호스트 기능이 켜져 있으면 Orca이 배포판의 프로젝트를 자동으로 이동할 수도 있습니다. 단, 배포판이 이미 실행 중이고 프로젝트의 터미널, 에이전트, 자동화가 모두 유휴 상태일 때만 이동합니다. 이를 위해 중지된 배포판을 시작하지 않으며 `Not now`(나중에) 또는 `Don't ask again`(다시 묻지 않기)을 선택한 배포판의 프로젝트도 이동하지 않습니다.

`\\wsl.localhost` 경로에서 새 폴더를 추가하면 `Add a project`(프로젝트 추가) 대화 상자가 해당 배포판을 호스트로 실행하도록 제안합니다. 배포판이 이미 호스트이면 해당 호스트에 프로젝트를 추가하도록 제안합니다.

WSL 호스트는 Orca 앱에서만 실행됩니다. Windows의 `orca serve`는 프로젝트를 이동할 수 없으며 앱에서 이동한 프로젝트도 열 수 없습니다. 다른 컴퓨터에서 해당 프로젝트에 접근하려면 [앱을 서버로 사용합니다](/orca-docs-ko/docs/remote-servers/#desktop-app-or-orca-serve).

## [WSL의 봇](/orca-docs-ko/docs/wsl-hosts/#bots-on-wsl) `Copy Anchor Link`(앵커 링크 복사)

Windows에서 만든 봇은 에이전트의 Windows 설치를 실행하므로 WSL 안에서 로그인한 계정은 해당 봇에 적용되지 않습니다. 배포판 안에서 에이전트에 로그인했다면 봇을 만들 때 그 배포판의 WSL 호스트를 컴퓨터로 선택합니다.

새 프로젝트의 기본 호스트가 WSL 호스트이거나 Windows 런타임 기본값이 WSL 배포판이면, 해당 호스트가 연결되어 있고 봇을 실행할 수 있을 때 `New bot`(새 봇)이 자동으로 그 호스트를 선택합니다. 그렇지 않으면 `New bot`(새 봇)은 이 컴퓨터에서 열리고 그 이유를 표시합니다.

## [최초 설정에서 Node 다운로드](/orca-docs-ko/docs/wsl-hosts/#first-setup-downloads-node) `Copy Anchor Link`(앵커 링크 복사)

배포판의 Orca 서버는 Orca이 최초 설정 때 업로드하는 고정 버전 Node 런타임에서 실행됩니다. 아카이브 크기는 약 55MB입니다. 최초 설정을 빠르게 유지하기 위해 Orca은 앱 실행 약 1분 후 백그라운드에서 아카이브를 다운로드합니다. 단, WSL 호스트 기능이 켜져 있고 컴퓨터에 사용자 WSL 배포판이 하나 이상 등록되어 있을 때만 다운로드합니다. WSL이 없는 컴퓨터는 다운로드하지 않습니다. 다운로드에 실패하면 최초 연결 시 대신 다운로드합니다.
