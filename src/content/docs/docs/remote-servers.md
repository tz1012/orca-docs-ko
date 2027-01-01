---
title: "원격 Orca 서버"
sourceUrl: https://orca.dev/docs/remote-servers
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

orca serve을 사용하여 데스크톱 또는 헤드리스 서버에서 Orca을 실행하고, Tailscale을 통해 연결하며, 페어링된 기기를 관리하고, 에이전트 세션을 계속 실행합니다.

원격 Orca 서버를 사용하면 한 컴퓨터가 작업을 수행하고 다른 컴퓨터가 UI를 제공합니다. 서버에는 프로젝트, 작업 트리, 터미널, 탭, 공급자 계정 및 에이전트 세션이 유지됩니다. 노트북은 실행 중인 해당 Orca 인스턴스에 연결됩니다.

가장 간단한 설정은 두 컴퓨터에 Orca 데스크톱 앱을 설치하고 [Tailscale](https://tailscale.com/)을 통해 연결하는 것입니다. 이 방식에서는 `orca serve`을 실행할 필요가 없습니다.

베타

원격 Orca 서버는 베타 기능입니다. 서버와 클라이언트는 동일한 Tailscale tailnet이나 LAN처럼 사용자가 제어하는 비공개 네트워크 경로에 두어야 합니다.

## [구성 요소별 실행 위치](/orca-docs-ko/docs/remote-servers/#what-runs-where) `Copy Anchor Link`(앵커 링크 복사)

`Copy Text`(텍스트 복사)

```
Client computer · Orca client
  Shows the UI and sends your input
                 │
                 │ private network route
                 ▼
Server computer · Orca server
  Stores repos and worktrees
  Runs terminals and agents
```

**서버 컴퓨터**에 Codex, Claude Code, OpenCode, `git` 및 사용할 공급자 CLI를 설치하고 인증합니다. 노트북의 로그인 정보가 서버로 자동 이전되지는 않습니다.

헤드리스 `orca serve` 호스트에서 서버 셸을 통해 관리형 Claude/Codex 계정을 등록합니다.

`Copy Text`(텍스트 복사)

```
orca account add --agent claude
orca account add --agent codex
orca account list
```

`Settings`(설정) UI 없이 에이전트 스킬을 설치하거나 새로 고칩니다.

`Copy Text`(텍스트 복사)

```
orca skills install --skill orca-cli --skill orchestration
orca skills update --all
```

서버에서 실행되는 봇은 서버 자체의 Orca Cloud 로그인을 통해 Slack, GitHub, Linear, 웹훅에 접근합니다. 노트북의 로그인은 서버로 전달되지 않습니다. 서버 셸에서 로그인하면 `orca auth login`이 어느 브라우저에서나 승인할 수 있는 링크와 코드를 출력합니다. 또는 데스크톱 앱의 봇 `Connectors`(커넥터) 탭에서 로그인할 수 있으며, 버튼에는 **`Sign in on`(다음에서 로그인)**과 서버 이름이 표시됩니다.

`Copy Text`(텍스트 복사)

```
orca auth login
orca auth status
```

## [권장 방식: 데스크톱 앱 + Tailscale](/orca-docs-ko/docs/remote-servers/#recommended-desktop-app--tailscale) `Copy Anchor Link`(앵커 링크 복사)

다음 항목이 필요합니다.

-   두 컴퓨터 모두에 Orca이 설치되어 있고 최신 상태여야 합니다.
-   두 컴퓨터 모두에 Tailscale이 설치되어 있어야 합니다.
-   두 컴퓨터 모두 동일한 tailnet에 로그인되어 있어야 합니다.
-   서버 컴퓨터가 절전 상태가 아니고 온라인이며 Orca을 실행 중이어야 합니다.

Tailscale은 일반적으로 `100.`으로 시작하는 비공개 주소를 서버에 할당합니다. Orca은 연결 주소 선택기에 이 주소를 가장 먼저 표시합니다.

### [1\. 서버에서 액세스 링크 만들기](/orca-docs-ko/docs/remote-servers/#1-create-an-access-link-on-the-server) `Copy Anchor Link`(앵커 링크 복사)

세션을 계속 실행할 컴퓨터에서 다음을 수행합니다.

1.  Orca 데스크톱 앱을 엽니다.
2.  **`Settings → Remote hosts`(설정 → 원격 호스트)**를 엽니다.
3.  **`This computer`(이 컴퓨터)** 아래의 **`Share this computer`(이 컴퓨터 공유)** 옆에서 **`Share`(공유)**를 클릭합니다. 링크가 있으면 버튼에 **`Manage`(관리)**가 표시됩니다.
4.  **`Who will open the link`(링크를 열 대상)**에서 **`Another device`(다른 기기)**를 선택합니다.
5.  **`Address`(주소)**에서 Tailscale 주소를 선택합니다. 일반적으로 `100.x.y.z`과 같은 형식입니다.
6.  **`Create link`(링크 만들기)**를 클릭합니다.
7.  **`Access link`(액세스 링크)**를 복사합니다.

Tailscale 주소가 없으면 Tailscale이 연결되어 있는지 확인하고 **`Address`(주소)** 옆의 새로 고침 버튼을 클릭합니다.

![비공개 네트워크를 통해 Orca 데스크톱 런타임을 다른 클라이언트와 공유합니다.](/orca-docs-ko/assets/mirror/4446ed634dea153f641c1ea09bafa43e16a60e280fa7182749571c3cd9be8158.png)

비공개 네트워크를 통해 Orca 데스크톱 런타임을 다른 클라이언트와 공유합니다.

액세스 링크를 비공개로 유지합니다

페어링 URL은 이 Orca 런타임에 대한 액세스 권한을 부여합니다. 비밀번호처럼 취급하고 페어링하려는 클라이언트에만 전송합니다.

### [2\. 노트북에 서버 추가하기](/orca-docs-ko/docs/remote-servers/#2-add-the-server-on-your-laptop) `Copy Anchor Link`(앵커 링크 복사)

클라이언트로 사용할 컴퓨터에서 다음을 수행합니다.

1.  **`Settings → Remote hosts`(설정 → 원격 호스트)**를 엽니다.
2.  **`Add server`(서버 추가)**를 클릭합니다.
3.  서버에서 받은 액세스 링크를 **`Access link`(액세스 링크)**에 붙여 넣습니다.
4.  선택적으로 `Remote Server`처럼 알아보기 쉬운 **`Name`(이름)**을 입력합니다.
5.  **`Add server`(서버 추가)**를 클릭합니다.
6.  저장된 서버에 **`Disconnected`(연결 끊김)**가 표시되면 **`Connect`(연결)**를 클릭합니다.

사이드바에서도 추가할 수 있습니다. 프로젝트 추가 메뉴에서 프로젝트 호스트 선택기를 열고 **`Add remote host… → Add remote server`(원격 호스트 추가… → 원격 서버 추가)**를 선택합니다. 이 대화 상자에는 **`Name in Orca`(표시 이름)**이 필요합니다. 같은 링크를 **`Access link`(액세스 링크)**에 붙여 넣고 **`Save`(저장)**를 클릭합니다.

![클라이언트에서 서버 이름을 지정하고 액세스 링크를 붙여 넣은 뒤 서버를 추가합니다. 이 예시에서는 페어링 코드가 가려져 있습니다.](/orca-docs-ko/assets/mirror/cb14b13e90d8568d51468843b777629655a6c17f6e0fe62c07c1f7c07581fb70.png)

클라이언트에서 서버 이름을 지정하고 액세스 링크를 붙여 넣은 뒤 서버를 추가합니다. 이 예시에서는 페어링 코드가 가려져 있습니다.

서버를 추가하면 모든 새 프로젝트가 해당 서버에 강제로 배치되지 않고 서버가 저장됩니다. 서버로 라우팅하는 프로젝트, 터미널, 제공자 확인 및 브라우저 또는 모바일 인계에 해당 서버를 기본으로 사용하려는 경우에만 **`Settings → Remote hosts`(설정 → 원격 호스트)**의 서버 **`⋯`(더 보기)** 메뉴에서 **`Open new projects here`(여기에서 새 프로젝트 열기)**를 선택합니다.

## [원격 서버 사용하기](/orca-docs-ko/docs/remote-servers/#use-the-remote-server) `Copy Anchor Link`(앵커 링크 복사)

서버에 **`Connected`(연결됨)**가 표시되면 서버 또는 서버의 프로젝트 중 하나를 선택하고 평소처럼 Orca을 사용합니다. 터미널, 에이전트 프로세스, 파일, 작업 트리 및 세션 상태는 서버 컴퓨터에 있습니다.

여러 페어링 클라이언트가 해당 서버를 공유하면 사이드바 필터에서 **`Hide other-client workspaces`(다른 클라이언트의 워크스페이스 숨기기)**를 제공하여 이 기기에서 만든 워크스페이스만 표시할 수 있습니다. [워크트리 → 사이드바 레이아웃](/orca-docs-ko/docs/model/worktrees/#sidebar-layout)을 참조합니다.

즉, 다음과 같이 동작합니다.

-   클라이언트 노트북이 절전 모드로 전환되거나 연결이 끊겨도 에이전트는 계속 실행됩니다.
-   서버에는 해당 에이전트가 사용하는 저장소, 도구, 자격 증명이 있어야 합니다.
-   서버는 절전 모드로 전환되지 않고 tailnet에 연결된 상태를 유지해야 합니다.
-   클라이언트를 다시 연결하거나 Orca을 다시 열면 페어링된 탭을 중복 생성하지 않고 서버 소유의 작업 공간, 탭, 표시 창 상태로 돌아갑니다. 페어링된 서버 탭은 데스크톱을 재시작해도 유지되지만 닫은 탭은 닫힌 상태로 유지됩니다.
-   호스트 앱을 다시 실행하면 페어링된 터미널에서 입력을 다시 받을 수 있고, 네트워크 연결이 끊겼다가 복구되면 원격 브라우저 탭이 돌아오며, `orca serve`가 재시작된 뒤에도 휴대폰의 터미널이 유지됩니다.
-   원격 호스트에 작업 공간을 만들어도 연결된 다른 데스크톱이 해당 작업 공간으로 이동하지 않습니다.
-   서버에서 삭제한 프로젝트는 페어링된 모든 클라이언트의 사이드바에서 사라지며 영구적인 유령 행이 남지 않습니다.

### [서버에서 봇 실행](/orca-docs-ko/docs/remote-servers/#run-a-bot-on-the-server)`Copy Anchor Link`(앵커 링크 복사)

페어링된 서버에서 봇을 호스팅할 수 있습니다. 봇의 폴더, 메모리, 에이전트가 서버에 유지되므로 노트북이 절전 모드에 들어가도 봇은 계속 작동합니다.

1.  사이드바의 **`Bots`(봇)** 섹션에서 **`+`(추가)**를 선택한 다음 **`New bot`(새 봇)**을 선택합니다.
2.  **`Host`(호스트)**에서 서버를 선택합니다. **`Agent`(에이전트)**에서 해당 서버에 로그인되어 있는 에이전트를 선택합니다.
3.  봇의 이름을 지정한 후 **`Create`(만들기)**를 선택합니다.

서버를 사용할 수 없는 상태로 표시하는 경우, Orca가 서버에 연결할 수 없다면 **`Reconnect`(다시 연결)**를 선택하고 서버의 Orca가 너무 오래되어 봇을 실행할 수 없다면 **`Update`(업데이트)**를 선택합니다.

Orca가 SSH 호스트에 [관리형 서버](/orca-docs-ko/docs/ssh/#managed-orca-server)를 설정하고 나면 해당 호스트에서도 봇을 호스팅할 수 있습니다. 그전까지는 호스트에 **`Needs Orca server`(서버 필요)**가 표시되어 선택할 수 없습니다.

## [액세스 및 보안](/orca-docs-ko/docs/remote-servers/#access-and-security) `Copy Anchor Link`(앵커 링크 복사)

Orca은 페어링된 클라이언트마다 별도로 취소할 수 있는 토큰을 만듭니다. 서버에서 **`Settings → Remote hosts → Share this computer`(설정 → 원격 호스트 → 이 컴퓨터 공유)**를 열면 **`Active links`(활성 링크)** 아래에서 확인할 수 있습니다.

-   링크 옆의 **`Revoke`(취소)**를 클릭하면 해당 링크를 취소합니다. 링크를 사용하는 활성 클라이언트의 연결은 즉시 끊깁니다.
-   새 링크를 만들면 이전의 **사용하지 않은** 링크가 대체됩니다. 이미 페어링된 클라이언트는 직접 취소할 때까지 자체 권한을 유지합니다.
-   Tailscale ACL 또는 권한 범위를 설정에서 허용하는 만큼 좁게 유지합니다.
-   Orca 포트를 공용 인터넷으로 직접 전달하지 않습니다. Tailscale, WireGuard, 신뢰할 수 있는 LAN, SSH 전달 또는 인증된 터널을 사용합니다.
-   다른 컴퓨터에서는 `127.0.0.1`를 선택하지 않습니다. 이 주소는 서버 자체에서만 작동합니다.

## [대안: `orca serve`](/orca-docs-ko/docs/remote-servers/#alternative-orca-serve) `Copy Anchor Link`(앵커 링크 복사)

헤드리스 Linux 서버나 서비스에서 관리하는 VM처럼 호스트를 데스크톱 창 없이 실행해야 할 때는 `orca serve`을 사용합니다. 로그인 상태로 둘 수 있는 MacBook이나 데스크톱에서는 위의 앱 내 설정이 더 간단합니다.

헤드리스 Linux x64에서 페어링된 클라이언트로 서버를 업데이트하려면 `--supervise`을 사용하여 실행합니다. 가장 간단한 방법은 [서비스로 실행하기](/orca-docs-ko/docs/remote-servers/#orca-serve-as-a-service)입니다. 이미 사용자 지정 systemd 사용자 유닛이 있다면 유지하고 설치를 건너뜁니다. 새 서비스를 설치할 경우 먼저 포그라운드에서 실행 중인 `orca-ide serve`을 모두 중지합니다(다른 Orca가 같은 프로필을 제공하는 동안 서비스는 대기합니다). 그런 다음 서비스를 설치하고 실행된 후 페어링 URL을 생성합니다. `orca-ide`가 `PATH`에 있으면 `orca-ide serve service install` 및 `orca-ide pair --address <server-tailscale-ip-or-lan-address>`을 실행합니다(기본적으로 Tailscale 및 LAN 클라이언트에서 작동합니다. 공용 주소로 페어링하는 경우 `--pairing-address <public-hostname>` 또는 `--allow-public`을 `serve service install`에 전달합니다). [서버 전용 tarball](/orca-docs-ko/docs/remote-servers/#install-only-the-server-on-linux)을 `PATH`에 추가하지 않고 설치한 경우 두 명령에서 `"$HOME/.local/share/orca-server/bin/orca-ide"`를 직접 호출하거나(`--command "$HOME/.local/share/orca-server/bin/orca-ide"`를 `serve service install`에 전달), 먼저 `"$HOME/.local/share/orca-server/bin"`을 `PATH` 앞에 추가합니다.

대신 포그라운드에서 실행하려면 서버에 Orca과 번들 CLI를 설치한 후 다음을 실행합니다.

Linux에서는 orca-ide serve로 시작합니다

Linux CLI의 이름은 `orca-ide`입니다. GNOME Orca의 화면 읽기 프로그램이 이미 `/usr/bin/orca`을 사용하기 때문입니다. 패키징된 `orca serve`은 시작하는 동안에만 기본 `orca`을 `~/.local/bin`에 쓰므로 이 shim은 서버를 시작하는 명령으로 사용할 수 없습니다. 호스트가 Linux인 경우 이 페이지 전체에서 `orca serve`을 `orca-ide serve`로 해석합니다. [설치 → Linux](/orca-docs-ko/docs/install/#linux)를 참조합니다.

`Copy Text`(텍스트 복사)

```
orca serve --pairing-address <server-tailscale-ip-or-hostname>
# Linux
orca-ide serve --pairing-address <server-tailscale-ip-or-hostname>
```

런타임 연결을 받을 인터페이스는 `--bind <literal-ip>`으로 선택합니다. SSH 터널이나 역방향 프록시를 통해 접근하는 서버는 로컬에 바인딩하고, 클라이언트가 직접 연결해야 하면 Tailscale 또는 LAN IP를 사용합니다. `--pairing-address`은 여전히 페어링 링크에 포함되는 주소만 제어합니다. `--mobile-pairing`에는 모든 인터페이스가 필요하므로 `--bind` 없이 사용하거나 `--bind 0.0.0.0`와 함께 사용합니다.

`Copy Text`(텍스트 복사)

```
orca-ide serve --bind 127.0.0.1 --pairing-address 127.0.0.1
```

예를 들면 다음과 같습니다.

`Copy Text`(텍스트 복사)

```
orca serve --pairing-address 100.64.1.20
# Linux
orca-ide serve --pairing-address 100.64.1.20
```

이 명령은 다음 작업을 수행합니다.

-   데스크톱 창을 열지 않고 Orca 런타임을 시작합니다.
-   macOS에서는 데스크톱 창을 열기 전까지 Dock과 Cmd-Tab 전환기에 표시되지 않습니다.
-   `Ctrl-C`을 누를 때까지 포그라운드에서 실행됩니다.
-   바인딩된 엔드포인트와 런타임 페어링 URL을 출력합니다.
-   `--pairing-address`은 클라이언트가 연결할 주소에만 사용합니다.

출력된 페어링 URL을 클라이언트의 **`Settings → Remote hosts → Add server`(설정 → 원격 호스트 → 서버 추가)**에 붙여 넣습니다.

`orca serve`은 localhost, LAN, Tailscale 주소에서 오는 클라이언트를 허용하며, 서버 자체 네트워크 접두사 중 하나에 속하는 주소(예: 같은 네트워크의 글로벌 IPv6 주소)도 포함합니다. 다음 조건 중 하나를 충족하지 않으면 그 밖의 공용 인터넷 주소는 거부합니다.

-   `--allow-public`을 전달합니다.
-   `--pairing-address`이 호스트 이름 또는 공용 IP입니다.
-   페어링된 클라이언트가 이미 공용 주소에서 연결했습니다.
-   이 검사가 추가되기 전에 페어링된 클라이언트가 여전히 페어링되어 있습니다.

시작 로그에는 적용되는 규칙이 표시되며, 매시간 처음으로 거부된 공용 주소가 기록됩니다. 예전 페어링 때문에 공용 주소가 계속 허용될 수 있는 서버 등에서 모든 경우에 공용 주소를 거부하려면 `--refuse-public`을 전달합니다.

방화벽, 터널 또는 서비스 정의에 고정 포트가 필요하면 `--port 6768`을 추가합니다.

`Copy Text`(텍스트 복사)

```
orca serve --port 6768 --pairing-address 100.64.1.20
# Linux
orca-ide serve --port 6768 --pairing-address 100.64.1.20
```

한 번에 하나의 호스트 모드만 사용합니다. Orca 데스크톱 앱이 이미 해당 컴퓨터를 공유하고 있다면 같은 설정에 두 번째 `orca serve` 프로세스를 시작하지 않습니다.

`orca serve`은 기본적으로 Orca의 자체 Node 서버(orcad)에서 실행됩니다. 이 컴퓨터에서 orcad가 서비스를 제공할 수 없으면 데스크톱 앱 서버를 대신 사용하고 그 이유를 한 줄로 출력합니다. 패키징된 macOS 앱에서는 페어링된 클라이언트가 계속 업데이트할 수 있도록 데스크톱 앱 서버를 사용하지만, `ORCA_SERVE_RUNTIME=orcad`을 설정하면 예외입니다([SSH를 통해서만 접근하는 Mac](/orca-docs-ko/docs/remote-servers/#a-mac-reached-only-over-ssh) 참조). 항상 데스크톱 앱 서버를 사용하려면 `ORCA_SERVE_RUNTIME=electron`을 설정합니다.

### [Linux에 서버만 설치하기](/orca-docs-ko/docs/remote-servers/#install-only-the-server-on-linux) `Copy Anchor Link`(앵커 링크 복사)

각 릴리스는 Linux x64 및 arm64용 서버 전용 구성 요소도 제공합니다. orcad, 필요한 런타임 및 `orca-ide` CLI가 포함됩니다. 데스크톱 패키지(GTK, X11, Xvfb)가 필요하지 않으므로 자체 헤드리스 Linux 서버, VM 및 컨테이너에 적합합니다. 서버에는 glibc 2.28 이상(Ubuntu 20.04, Debian 10, RHEL 8 이상)이 필요하며 `sudo` 없이 실행됩니다.

`~/.local/share/orca-server`에 관리형 `~/.local/bin/orca-ide` 런처를 포함한 최신 릴리스를 설치합니다.

`Copy Text`(텍스트 복사)

```
curl -fsSL https://github.com/stablyai/orca/releases/latest/download/install-orca-server.sh | sh
```

특정 릴리스로 고정하려면 `--version`을 전달합니다.

`Copy Text`(텍스트 복사)

```
curl -fsSL https://github.com/stablyai/orca/releases/latest/download/install-orca-server.sh | sh -s -- --version v1.4.327
```

설치 프로그램은 `orca-ide` CLI와 서버 런타임만 설치합니다. 압축을 풀기 전에 `orca-server-sha256sums.txt`를 검증하고 셸 시작 파일을 그대로 유지하며, `PATH` 안내를 출력합니다(`~/.local/bin`가 `PATH`에 없을 경우). 백그라운드 서비스는 시작하지 않습니다. 설치 후 사용자 서비스로 시작하거나 `orca-ide serve --supervise`으로 직접 시작한 뒤 클라이언트를 페어링합니다. Linux `x64`에서는 감독 프로세스로 실행하면 페어링된 클라이언트가 서버를 업데이트할 수 있으며, `arm64` 및 감독되지 않는 서버는 수동으로 업데이트합니다.

`Copy Text`(텍스트 복사)

```
orca-ide serve service install
orca-ide pair --address <server-tailscale-ip-or-lan-address>
```

수동 또는 오프라인 설치의 경우 빈 작업 디렉터리에 아카이브를 다운로드한 뒤 `sudo` 없이 Orca 프로필(기본값 `~/.config/orca`, `XDG_CONFIG_HOME` 또는 `ORCA_USER_DATA_PATH` 준수) 외부의 쓰기 및 실행이 가능한 새 영구 디렉터리에 압축을 풉니다. 다음 예시는 대상이 이미 존재하면 중지합니다. `100.64.1.20`을 서버의 Tailscale IP 또는 호스트 이름으로 바꿉니다.

`Copy Text`(텍스트 복사)

```
arch=$(uname -m | sed 's/x86_64/x64/; s/aarch64/arm64/')
base=https://github.com/stablyai/orca/releases/latest/download
dest="$HOME/.local/share/orca-server"
curl -fsSLO "$base/orca-server-linux-$arch.tar.gz" -O "$base/orca-server-sha256sums.txt" &&
  sha256sum --check --ignore-missing orca-server-sha256sums.txt &&
  mkdir -p "$HOME/.local/share" &&
  mkdir "$dest" &&
  tar -xzf "orca-server-linux-$arch.tar.gz" -C "$dest" --strip-components=1 &&
  "$dest/bin/orca-ide" serve --pairing-address 100.64.1.20
```

특정 릴리스로 고정하려면 `latest/download`을 `download/v<version>`로 바꾸고, 체크섬을 아카이브 옆에 다운로드하지 말고 스크립트에 해당 릴리스의 체크섬을 보관합니다. 서버에는 glibc 2.28 이상이 필요합니다(Ubuntu 20.04, Debian 10, RHEL 8 이상).

`orca-ide serve`은 서비스 관리자에서 사용하는 `--supervise` 및 `--recipe-json`을 포함해 위와 같은 플래그를 받습니다. 이미 사용자 지정 systemd 사용자 유닛이 있다면 그 위에 `service install`를 실행하지 않습니다. `"$HOME/.local/share/orca-server/bin"`를 `PATH`에 추가하지 않고 새 사용자 서비스를 설치하려면(먼저 포그라운드에서 실행 중인 `orca-ide serve`을 중지합니다) 두 명령에서 압축을 푼 바이너리를 직접 호출합니다.

`Copy Text`(텍스트 복사)

```
cli="$HOME/.local/share/orca-server/bin/orca-ide"
"$cli" serve service install --command "$cli"
"$cli" pair --address <server-tailscale-ip-or-lan-address>
```

또는 `"$HOME/.local/share/orca-server/bin"`을 `PATH` 앞에 추가한 후 `orca-ide serve service install` 및 `orca-ide pair --address <server-tailscale-ip-or-lan-address>`를 실행합니다. 이 기본값은 Tailscale 및 LAN 클라이언트에서 작동합니다. 공용 주소로 페어링하는 경우 `--pairing-address <public-hostname>` 또는 `--allow-public`을 `serve service install`에 전달합니다. 서버 전용 설치에는 브라우저 패널, 받아쓰기, 페어링된 웹 클라이언트가 포함되지 않습니다. 이러한 기능은 데스크톱 앱과 함께 제공됩니다.

Linux x64에서는 페어링된 데스크톱(및 페어링된 데스크톱을 통해 연결된 휴대전화)이 기본 `orcad` 런타임을 실행하는 서버를 업데이트할 수 있습니다. 서버 tarball(Node 또는 독립 실행형 Bun), AppImage 또는 `.deb`/`.rpm` 패키지에서 설치되었고 `--supervise`로 실행되며(예: `orca-ide serve service install`를 통해) 쓰기 가능한 데이터 디렉터리가 있어야 합니다. 이러한 서버는 스스로도 최신 상태를 유지합니다. 새 안정 버전이 출시되면 다운로드하고 실행 중인 작업이 없을 때 재시작하여 적용합니다. 이를 끄려면 휴대전화의 **`Edit computer`(컴퓨터 편집)**에서 **`Update automatically`(자동 업데이트)**를 사용하거나 데스크톱의 **`Settings → General → Updates`(설정 → 일반 → 업데이트)**에서 서버를 선택합니다. 이러한 `orcad` 업데이트에는 `sudo`이 필요하지 않습니다. 데이터 디렉터리의 `.orca-remote/`에서 준비 및 활성화하며 기본 설치 디렉터리 또는 기존 `systemd` 사용자 서비스 유닛을 수정하지 않습니다. 감독되지 않는 `orcad` 서버(`--supervise` 없음), `arm64` Linux `orcad` 설치, 데스크톱 GUI(**`Share this computer`(이 컴퓨터 공유)**)를 실행하는 Linux `.deb`/`.rpm` 설치 또는 `ORCA_SERVE_RUNTIME=electron`을 실행하는 해당 설치는 계속 수동으로 업데이트합니다. 원격 업데이트 기능이 구현되기 전의 빌드는 먼저 수동으로 한 번 업그레이드해야 합니다.

수동으로 업그레이드하려면 서버를 중지합니다. tarball의 경우 검증된 릴리스를 새 디렉터리에 압축 해제하고 실행 명령이나 기존 서비스에서 새 런처를 가리키도록 변경합니다. 패키지 또는 AppImage는 제자리에서 업그레이드합니다. 서버에서 기존 데이터와 페어링을 사용하도록 서비스 계정, 인수, 환경 및 프로필 경로를 동일하게 유지합니다. systemd 사용자 유닛을 편집했다면 서버를 다시 시작하기 전에 `systemctl --user daemon-reload`을 실행합니다.

페어링된 `orcad` 업데이트 후 서버는 기본 설치 디렉터리 또는 패키지 대신 데이터 디렉터리의 `.orca-remote/` 아래 활성 복사본에서 부팅합니다. 나중에 슬롯 선택을 지원하는 기본 릴리스를 실행할 때 기본 설치를 엄밀히 더 최신인 릴리스로 바꾸면 해당 릴리스로 부팅하며 원격 업데이트도 계속 작동합니다. 더 오래된 기본 설치(시작 시 로그에 기록)나 동일한 기본 설치는 무시되므로 기본 디렉터리만 덮어써서 수동으로 다운그레이드할 수 없습니다. 패키지 서버는 브라우저 창 및 음성 입력에 설치된 패키지를 계속 사용합니다. 새 버전이 시작 검사에 실패하면 서버가 이전 버전으로 롤백을 시도합니다. 이전 버전을 복원하지 못하면 감독 프로세스가 중지되고 운영자가 복구할 때까지 서버는 중지 상태로 유지됩니다. 업데이트 후 일주일 이내에 서버에서 반복적으로 충돌(15분 내 6번 실패)이 발생하면 업데이트로 교체된 버전으로 돌아가며 현재 데이터는 유지됩니다. 해당 버전이 실행을 인계받지 못하거나 최근 업데이트가 없으면 감독 프로세스가 재시작을 중지하며 관리자가 개입할 때까지 서버가 중지됩니다. 원인을 해결한 후 생성된 서비스를 수정하지 않았고 원래 옵션을 사용 중인 경우에만 `orca-ide serve service install`을 사용합니다. 서비스 외부에서는 `orca-ide serve --supervise --force`를 사용합니다.

### [`orca serve`을 서비스로 실행](/orca-docs-ko/docs/remote-servers/#orca-serve-as-a-service) `Copy Anchor Link`(앵커 링크 복사)

서비스 관리자 아래에서 서버를 계속 실행하려면 `orca serve`가 자체 프로세스를 감독하고 사용자별 서비스를 설치하도록 할 수 있습니다.

`Copy Text`(텍스트 복사)

```
orca serve service install --port 6768
orca serve service status
orca serve service uninstall
```

`install`은 이 프로필에 대해 `orca serve --supervise --no-pairing`을 실행하는 LaunchAgent(macOS) 또는 systemd 사용자 유닛(Linux)을 작성합니다. 페어링된 클라이언트의 업데이트는 유닛 파일과 데이터 디렉터리를 그대로 유지합니다. 사용자 지정 유닛에서 `orca serve service install`을 다시 실행하지 않습니다. 그러면 사용자 지정 `Environment=` 설정을 포함한 수동 편집 사항이 반영되지 않은 상태로 파일을 다시 쓰고 서비스를 다시 시작합니다. 감독자는 반복해서 실패할 때 계속 순환하는 대신 점점 길어지는 지연 시간으로 서버를 재시작하고, 업데이트가 앱을 교체하는 동안 기다립니다. 서비스는 로그에 페어링 링크를 출력하지 않습니다. [`orca pair`](/orca-docs-ko/docs/remote-servers/#pair-without-restarting-the-server)이나 데스크톱 앱으로 페어링을 만들거나, 서비스를 중지한 상태에서 터미널에서 `orca serve`을 실행합니다. Linux에서는 lingering이 켜져 있지 않으면 로그아웃할 때 서비스가 중지되며(`loginctl enable-linger`), `install`이 이 상태를 보고합니다. `status`은 실행 중인지 알려 주고, `uninstall`은 터미널 데몬과 해당 세션은 계속 실행한 채 서비스를 중지하고 유닛을 제거합니다. 이러한 서비스 명령은 아직 Windows에서 사용할 수 없습니다.

다른 서비스 관리자나 컨테이너가 이미 프로세스를 재시작한다면 `orca serve --supervise`을 직접 사용합니다.

### [Linux 서버의 터미널 메모리 제한](/orca-docs-ko/docs/remote-servers/#limit-terminal-memory-on-a-linux-server) `Copy Anchor Link`(앵커 링크 복사)

기본적으로 터미널 프로세스의 메모리 사용량에는 제한이 없으므로 제어되지 않는 작업 하나가 전체 서버를 커널의 메모리 부족 종료 대상으로 만들 수 있습니다. Linux에서는 `orca serve`을 시작하는 환경이나 해당 서비스 유닛에 다음 변수를 설정하여 각 터미널을 제한할 수 있습니다.

`Copy Text`(텍스트 복사)

```
export ORCA_TERMINAL_MEMORY_MAX=16G      # memory per terminal, 256M or more
export ORCA_TERMINAL_MEMORY_SWAP_MAX=0   # swap per terminal; 0 means no swap
orca-ide serve --pairing-address 100.64.1.20
```

-   각 터미널은 이미 자체 systemd 사용자 범위에서 실행됩니다. 제한은 해당 범위의 `MemoryMax`과 `MemorySwapMax`이 됩니다.
-   터미널이 제한을 초과하면 커널이 가장 큰 프로세스를 종료합니다. 일반적으로 해당 작업이 종료되고 셸은 계속 실행됩니다. 서버와 다른 모든 터미널도 계속 실행됩니다.
-   Orca은 워크로드에 적합한 제한을 알 수 없으므로 기본적으로 제한은 꺼져 있습니다.
-   systemd와 cgroup v2, 그리고 로그아웃 후에도 유지되는 사용자 관리자(`loginctl enable-linger <user>`)가 필요합니다. 호스트에서 제한을 적용할 수 없으면 Orca은 이를 건너뛰고 터미널 호스트 로그에 `terminal-memory-limits`을 기록한 뒤 제한 없이 터미널을 시작합니다.
-   Orca은 터미널 호스트 프로세스가 시작될 때만 이를 읽습니다. 이 프로세스는 `orca serve`이 재시작되어도 계속 실행되므로 서버가 재부팅되는 등 해당 프로세스도 재시작될 때까지 터미널은 이전 제한을 유지합니다.
-   macOS 또는 Windows에는 영향을 주지 않습니다.

### [Linux 서버에서 GPU 사용](/orca-docs-ko/docs/remote-servers/#use-the-gpu-on-a-linux-server) `Copy Anchor Link`(앵커 링크 복사)

Linux에서 `orca serve`은 기본적으로 하드웨어 가속을 끕니다. 대부분의 헤드리스 호스트에는 GPU가 없고 GPU 프로세스 실패로 서버가 시작되지 않을 수 있기 때문입니다. 그러면 브라우저 창은 소프트웨어로 렌더링됩니다. 호스트에서 Orca 프로세스에 GPU(예: `/dev/dri/renderD128` 같은 렌더 노드)를 제공한다면, 하드웨어 가속을 유지하도록 `orca serve`을 시작하는 환경이나 해당 서비스 유닛에 `ORCA_SERVE_GPU=1`을 설정합니다.

`Copy Text`(텍스트 복사)

```
export ORCA_SERVE_GPU=1
orca-ide serve --pairing-address 100.64.1.20
```

이 설정은 Orca이 GPU를 끄는 것만 방지합니다. 자체 GPU가 없는 Orca의 Xvfb에서는 Chromium이 여전히 소프트웨어로 렌더링할 수 있습니다. 브라우저 창에서 `chrome://gpu`을 열어 확인하고, 소프트웨어 렌더링으로 표시되면 `DISPLAY`이 GPU 지원 X 서버를 가리키게 합니다. `orca serve service install`으로 서버를 설치했다면 서비스 유닛에 변수를 직접 추가합니다. 이 변수를 설정한 뒤 서버가 시작되지 않거나 브라우저 창이 충돌하면 설정을 해제하여 소프트웨어 렌더링으로 돌아갑니다.

### [컴퓨터 이미지 복사본](/orca-docs-ko/docs/remote-servers/#copies-of-a-machine-image) `Copy Anchor Link`(앵커 링크 복사)

컴퓨터 이미지의 복사본은 페어링 키, 페어링된 기기, 설치 ID를 포함한 서버 ID를 공유합니다. 한 복사본에서 기기를 취소해도 다른 복사본에서는 계속 작동하며, 데스크톱 앱은 모든 복사본을 하나의 서버로 취급합니다. `orca serve`을 시작하는 환경에서 인스턴스마다 `ORCA_INSTANCE_ID`(예: cloud-init 인스턴스 ID)을 설정하거나 각 복사본에서 `orca serve reset-identity`을 실행합니다.

-   `ORCA_INSTANCE_ID`이 설정되어 있으면 Orca은 해당 값을 서버 ID와 함께 기록합니다. 이후 시작할 때 다른 값이 감지되면 Orca은 새 ID를 만들고 해당 복사본의 페어링된 기기를 모두 제거하므로 클라이언트가 다시 페어링합니다.
-   기존 서버에서 Orca이 처음 확인한 값은 기록만 되므로 나중에 변수를 설정해도 기존 페어링이 유지됩니다. 인스턴스 하나가 재시작되어도 동일하게 유지되는 값을 사용합니다. 부팅할 때마다 값이 바뀌면 매번 새로 페어링해야 합니다.
-   `ORCA_INSTANCE_ID`이 설정되지 않으면 Orca은 자체적으로 ID를 변경하지 않습니다.
-   Orca이 새 ID를 쓸 수 없으면(예: 디스크가 가득 찼거나 읽기 전용인 경우) 현재 ID를 변경하지 않고 계속 제공하며, 오류를 기록하고 다음 시작 시 다시 시도합니다.
-   `orca serve reset-identity`은 요청 시 같은 재설정을 수행합니다. 먼저 해당 컴퓨터에서 Orca을 중지합니다. 명령이 확인을 요청하며, 이를 생략하려면 `--yes`을 전달합니다.
-   재설정할 때마다 교체된 파일을 Orca 데이터 디렉터리의 `orca-identity-backups` 아래 새 폴더로 옮기며 최근 5개를 보관합니다. 원하지 않은 재설정을 되돌리려면 Orca을 중지하고 해당 폴더의 파일을 데이터 디렉터리에 다시 복사합니다.

### [헤드리스 서버에서 모바일 연결하기](/orca-docs-ko/docs/remote-servers/#mobile-from-a-headless-server) `Copy Anchor Link`(앵커 링크 복사)

Orca 모바일 앱에서는 모바일 범위로 제한된 QR 코드와 링크를 요청합니다.

`Copy Text`(텍스트 복사)

```
orca serve --pairing-address 100.64.1.20 --mobile-pairing
# Linux
orca-ide serve --pairing-address 100.64.1.20 --mobile-pairing
```

`--pairing-address`이 없으면 QR 코드는 이 컴퓨터의 LAN 또는 Tailscale 주소, 즉 `orca pair --mobile`가 선택하는 것과 같은 주소를 사용합니다. 역방향 프록시 URL 같은 다른 주소를 선택하려면 `--pairing-address`을 전달합니다.

휴대전화를 같은 tailnet에 연결해 두고 Orca Mobile을 연 다음 **`Pair`(페어링)**를 선택하고 터미널 QR 코드를 스캔하거나 출력된 링크를 붙여 넣습니다.

### [서버를 재시작하지 않고 페어링](/orca-docs-ko/docs/remote-servers/#pair-without-restarting-the-server) `Copy Anchor Link`(앵커 링크 복사)

`orca pair`은 이 컴퓨터에서 이미 실행 중인 Orca에 새 페어링을 요청하므로 서비스를 중지하거나 `orca serve`을 재시작하지 않아도 됩니다. 서버에서 Orca이 실행되는 사용자로 다음 명령을 실행합니다.

`Copy Text`(텍스트 복사)

```
orca pair --mobile --address 100.64.1.20   # QR code and link for Orca Mobile
orca pair --address 100.64.1.20            # access link for another Orca
# Linux
orca-ide pair --mobile --address 100.64.1.20
```

데스크톱 앱, 포그라운드에서 실행 중인 `orca serve` 또는 `orca serve service install`에서 동일하게 작동합니다. 머신 자체의 사용자만 이를 실행할 수 있습니다.

서버와 페어링된 브라우저에서 휴대폰용 QR 코드를 직접 표시할 수 있습니다. **`Orca Mobile`(모바일)**을 레일의 **`Customize`(사용자 지정)** 메뉴에서 켠 다음 엽니다. 서버가 네트워크에서 수신 대기하면 페어링된 브라우저 또는 데스크톱에서 요청하는 QR 코드에 서버의 `--pairing-address`가 사용됩니다. 설정되지 않았거나 루프백 주소인 경우 서버는 바인딩한 주소를 사용하거나 LAN 또는 Tailscale 주소를 선택합니다. 일회성으로 주소를 재정의하려면 서버에서 `orca pair --mobile --address`를 실행합니다.

Orca이 SSH 또는 `--bind 127.0.0.1`을 통해 관리하는 서버처럼 loopback에 바인딩된 서버는 계속 loopback을 사용합니다. Orca Relay를 통해 휴대전화와 페어링합니다. `orca auth login`으로 서버에 로그인한 뒤 `orca pair --mobile --relay`을 실행합니다. 또는 해당 서버로 전달하는 터널에는 `--address`을 전달합니다.

### [SSH를 통해서만 접근하는 Mac](/orca-docs-ko/docs/remote-servers/#a-mac-reached-only-over-ssh) `Copy Anchor Link`(앵커 링크 복사)

패키징된 macOS 앱에서 `orca serve`은 데스크톱 로그인이 필요한 데스크톱 앱 서버를 사용합니다. 아무도 로그인하지 않은 상태에서 SSH 세션을 통해 시작하면 시작 중에 종료됩니다. 이런 Mac에서 서버를 제공하려면 Orca의 Node 서버를 사용합니다. 앱 내 업데이터가 없으므로 앱을 직접 업데이트하고(예: `brew upgrade --cask stablyai/orca/orca`) 서버를 재시작합니다.

`Copy Text`(텍스트 복사)

```
ORCA_SERVE_RUNTIME=orcad orca serve --pairing-address 100.64.1.20
```

## [데스크톱 앱과 `orca serve` 중 선택](/orca-docs-ko/docs/remote-servers/#desktop-app-or-orca-serve) `Copy Anchor Link`(앵커 링크 복사)

|  | 서버의 데스크톱 앱 | `orca serve` |
| --- | --- | --- |
| 적합한 용도 | 이전에 사용하던 노트북, Mac mini 또는 데스크톱 | 헤드리스 Linux 시스템, VM 또는 관리형 서비스 |
| 설정 | 설정 화면과 버튼 | 터미널 명령과 서비스 구성 |
| 서버 창 | 열림 | 없음 |
| 액세스 링크 | **`Share this computer → Create link`(이 컴퓨터 공유 → 링크 만들기)** | 터미널에 출력됨 |
| 실행 기간 | 데스크톱 앱이 실행되는 동안 | 포그라운드 프로세스 또는 서비스가 실행되는 동안 |
| WSL 호스트 | Windows에서 지원 | 지원하지 않음 |

Windows에서 WSL 배포판 내부에 프로젝트가 있는 경우 데스크톱 앱을 사용합니다. [WSL 호스트](/orca-docs-ko/docs/wsl-hosts/)는 앱에서만 실행됩니다. [`orca serve`가 WSL 프로젝트에 Orca 앱이 필요하다고 표시하는 경우](/orca-docs-ko/docs/remote-servers/#orca-serve-says-wsl-projects-need-the-orca-app)를 참조합니다.

## [원격 Orca 서버와 SSH 중 선택](/orca-docs-ko/docs/remote-servers/#remote-orca-server-or-ssh) `Copy Anchor Link`(앵커 링크 복사)

노트북의 Orca이 런타임을 소유하고 다른 컴퓨터는 선택한 워크트리와 터미널을 실행하는 용도로만 사용해야 할 때 [SSH 워크트리](/orca-docs-ko/docs/ssh/)를 사용합니다.

원격 Orca 서버는 다른 컴퓨터가 전체 Orca 런타임을 소유하고 데스크톱, 브라우저, 모바일 또는 자동화 클라이언트가 공유할 세션을 유지해야 할 때 사용합니다.

다른 컴퓨터가 Windows PC나 Mac mini처럼 Orca 데스크톱 앱과 함께 이미 사용 중인 컴퓨터라면 일반적으로 원격 Orca 서버가 더 간단합니다. 이미 로그인한 사용자로 실행되므로 SSH 서버나 추가 사용자 계정이 필요하지 않습니다. 두 방식 모두 Tailscale이나 같은 네트워크처럼 두 컴퓨터 사이의 네트워크 경로는 필요합니다.

전체 비교는 [Orca 실행 방식](/orca-docs-ko/docs/ways-to-run/)을 참조합니다.

## [문제 해결](/orca-docs-ko/docs/remote-servers/#troubleshooting) `Copy Anchor Link`(앵커 링크 복사)

### [네트워크 홈 디렉터리에서 서버가 시작되지 않음](/orca-docs-ko/docs/remote-servers/#the-server-cannot-start-on-a-network-home-directory) `Copy Anchor Link`(앵커 링크 복사)

일부 네트워크 파일 시스템은 Unix 소켓(`listen ENOTSUP`)을 만들거나 SQLite 공유 메모리(`SQLITE_IOERR_SHMMAP`)를 매핑할 수 없습니다. 시작할 때 두 오류 중 하나가 표시되면 서버의 영구 로컬 디스크에서 사용자가 소유한 비공개 디렉터리를 선택합니다.

[서비스를 설치](/orca-docs-ko/docs/remote-servers/#orca-serve-as-a-service)했다면 설치 시 선택한 프로필이 유지됩니다. 경로를 변경하기 전에 설치 옵션을 기록하고 서비스 유닛에 추가한 사용자 지정 설정(예: `ORCA_TERMINAL_MEMORY_MAX`, `ORCA_TERMINAL_MEMORY_SWAP_MAX`, `ORCA_SERVE_GPU`)을 저장합니다. `uninstall`은 이전 유닛 파일을 삭제하고 `install`은 수동으로 편집한 유닛 내용을 복사하지 않기 때문입니다. 그런 다음 이전 프로필을 선택한 상태에서 `orca-ide serve service uninstall`을 실행합니다. 경로를 먼저 변경하면 다른 서비스가 대상이 됩니다.

Linux에서는 아래 디렉터리를 사용자의 로컬 디렉터리로 바꿉니다. 서비스의 경우 두 번째 줄을 이전에 사용한 것과 같은 옵션의 `orca-ide serve service install`으로 바꾼 다음, 저장해 둔 유닛 사용자 지정 내용을 새 유닛에 다시 적용하고 `systemctl --user daemon-reload`을 실행한 뒤 서비스를 재시작합니다. 터미널 호스트 프로세스가 재시작되면 [터미널 메모리 제한](/orca-docs-ko/docs/remote-servers/#limit-terminal-memory-on-a-linux-server)도 적용됩니다.

`Copy Text`(텍스트 복사)

```
export ORCA_USER_DATA_PATH=/path/to/local/orca-profile
orca-ide serve
```

이후 시작과 해당 프로필의 다른 CLI 명령에서도 같은 설정을 사용합니다. 빈 디렉터리를 지정하면 새 프로필로 시작합니다. 기존 설정과 페어링은 원래 디렉터리에 남습니다.

`orcad`을 직접 실행한다면 대신 `ORCA_USER_DATA`을 설정합니다. CLI의 `--data-root` 옵션은 `--reclaim-stale-lock`으로 확인할 디렉터리만 선택합니다.

### [Tailscale 주소가 목록에 없음](/orca-docs-ko/docs/remote-servers/#the-tailscale-address-is-not-listed) `Copy Anchor Link`(앵커 링크 복사)

서버에서 Tailscale이 연결되어 있는지 확인한 다음 **`Address`(주소)** 옆의 새로 고침 버튼을 클릭합니다. 두 컴퓨터 모두 같은 tailnet에 로그인되어 있어야 합니다. Tailscale IPv4 주소는 일반적으로 `100.`로 시작합니다.

### [서버 연결이 끊김](/orca-docs-ko/docs/remote-servers/#the-server-is-disconnected) `Copy Anchor Link`(앵커 링크 복사)

서버 컴퓨터가 절전 상태가 아니고 Orca이 계속 실행 중이며 Tailscale에서 두 장치가 모두 온라인으로 표시되는지 확인합니다. 한 장치에서 다른 장치에 연결할 수 없다면 tailnet ACL 또는 권한을 확인합니다.

서버 행에 호환되지 않는 프로토콜 버전이 표시되면 두 컴퓨터의 Orca을 모두 업데이트합니다.

### [Windows 서버에 연결할 수 없음](/orca-docs-ko/docs/remote-servers/#a-windows-server-is-not-reachable) `Copy Anchor Link`(앵커 링크 복사)

클라이언트 연결 시간이 초과되고 서버가 Windows PC라면 Windows Defender Firewall이 Orca으로 들어오는 연결을 차단하고 있을 수 있습니다. 서버에서 **`Windows Security → Firewall & network protection → Allow an app through firewall`(Windows 보안 → 방화벽 및 네트워크 보호 → 방화벽을 통해 앱 허용)**을 열고, 클라이언트가 연결하는 네트워크 유형에서 Orca이 허용되어 있는지 확인합니다.

홈 네트워크나 tailnet처럼 신뢰하는 네트워크에서만 Orca을 허용합니다. 카페나 공항 Wi-Fi 같은 공용 네트워크를 **`Private`(개인)**으로 표시하거나, 페어링을 작동시키기 위해 **`Public`(공용)** 네트워크에서 Orca을 허용하지 않습니다. 그렇게 하면 해당 네트워크의 모든 기기가 Orca에 연결을 시도할 수 있습니다. 두 컴퓨터가 신뢰하는 네트워크를 공유하지 않는다면 Tailscale로 연결합니다. Microsoft의 [Windows Firewall 개요](https://learn.microsoft.com/windows/security/operating-system-security/network-security/windows-firewall/)에서 네트워크 프로필과 앱 규칙을 설명합니다.

해당 네트워크에서 Orca이 이미 허용되어 있는데도 클라이언트 연결 시간이 초과되면 차단 규칙을 확인합니다. 일치하는 차단 규칙은 허용 규칙보다 우선하며, Orca이 처음 연결을 수신할 때 표시되는 방화벽 프롬프트를 누군가 닫거나 취소하면 Windows가 차단 규칙을 만들 수 있습니다. 서버에서 **`Windows Defender Firewall with Advanced Security → Inbound Rules`(고급 보안이 포함된 Windows Defender 방화벽 → 인바운드 규칙)**를 열고, 작업이 **`Block`(차단)**이고 프로그램이 설치된 Orca 실행 파일이며 프로필에 **`Private`(개인)**이 포함된 활성 규칙을 찾습니다. 해당 규칙을 발견하면 PC 방화벽 관리자(사용자가 관리자라면 사용자 본인)에게 개인 프로필에 대해서만 해당 차단을 검토하도록 요청합니다. **`Public`(공용)** 네트워크에 적용되는 차단은 유지하고 조직에서 설정한 규칙은 변경하지 않습니다. Orca이라는 이름의 모든 규칙을 삭제하거나 방화벽을 끄지 않습니다. Microsoft의 [Windows Firewall 규칙](https://learn.microsoft.com/windows/security/operating-system-security/network-security/windows-firewall/rules)에서 차단 규칙과 허용 규칙의 상호 작용을 설명합니다.

서버로 사용하는 동안 Orca 데스크톱 앱을 열어 두고 PC가 절전 상태가 되지 않게 합니다. `orca serve service`은 아직 Windows에서 사용할 수 없습니다.

### [`orca serve`에서 WSL 프로젝트에 Orca 앱이 필요하다고 표시하는 경우](/orca-docs-ko/docs/remote-servers/#orca-serve-says-wsl-projects-need-the-orca-app) `Copy Anchor Link`(앵커 링크 복사)

Windows에서 `orca serve`과 Orca 앱은 동일한 프로젝트를 사용하지만 [WSL 호스트](/orca-docs-ko/docs/wsl-hosts/)는 앱에서만 실행됩니다. 일부 프로젝트가 WSL 배포판 안에 있으면 `orca serve`가 시작할 때 안내를 출력하고 `orca status`도 같은 안내를 표시합니다. 서버에 연결된 컴퓨터에서는 **`Settings → Remote hosts`(설정 → 원격 호스트)**에서 해당 서버 옆에 안내가 표시됩니다.

-   **`\\wsl.localhost` 경로에서 연 프로젝트**는 `orca serve`에서도 계속 열 수 있지만 WSL 호스트로 이동할 수 없습니다.
-   **앱에서 WSL 호스트로 이동한 프로젝트**는 `orca serve`에서 열 수 없습니다.

다른 컴퓨터에서 이러한 프로젝트를 사용하려면 `orca serve`을 중지하고 Windows 컴퓨터에서 Orca 앱을 연 뒤 **`Share this computer → Create link`(이 컴퓨터 공유 → 링크 만들기)**로 공유합니다.

### [액세스 링크를 잘못된 사람과 공유함](/orca-docs-ko/docs/remote-servers/#the-access-link-was-shared-with-the-wrong-person) `Copy Anchor Link`(앵커 링크 복사)

데스크톱 서버에서 **`Settings → Remote hosts → Share this computer`(설정 → 원격 호스트 → 이 컴퓨터 공유)**를 열고 **`Active links`(활성 링크)** 아래의 링크 옆에서 **`Revoke`(취소)**를 클릭합니다.

헤드리스 서버에서, 또는 서버에서 Orca을 실행하는 사용자로 SSH 셸을 열어 다음 명령을 실행합니다. 페어링된 데스크톱 CLI는 `--environment <server>`을 통해 서버 액세스를 관리할 수 없습니다.

`Copy Text`(텍스트 복사)

```
orca pair devices --environment local
orca pair revoke <id> --environment local
```

목록에는 페어링 자격 증명을 노출하지 않고 기기 이름, ID, 액세스 유형, 타임스탬프를 표시합니다. ID를 취소하면 활성 세션의 연결이 즉시 끊기고 해당 기기가 만든 링크를 통한 액세스가 제거됩니다. 의도한 클라이언트용 새 링크를 만들려면 `orca pair`을 실행하거나 데스크톱에서 **`Create link`(링크 만들기)**를 클릭합니다.

### [서버에서 에이전트 CLI를 찾을 수 없음](/orca-docs-ko/docs/remote-servers/#the-server-cannot-find-an-agent-cli) `Copy Anchor Link`(앵커 링크 복사)

서버 컴퓨터에 해당 CLI를 설치하고 인증합니다. 원격 세션은 클라이언트가 아니라 서버의 `PATH`, 홈 디렉터리 및 자격 증명을 사용합니다.

### [`orca serve`이 잘못된 주소를 알림](/orca-docs-ko/docs/remote-servers/#orca-serve-advertises-the-wrong-address) `Copy Anchor Link`(앵커 링크 복사)

명령을 중지한 후 클라이언트가 연결할 수 있는 주소로 다시 시작합니다.

`Copy Text`(텍스트 복사)

```
orca serve --pairing-address <reachable-tailscale-ip-or-hostname>
```

원격 클라이언트에는 와일드카드 주소나 `127.0.0.1`을 사용하지 않습니다.

## [다음 단계](/orca-docs-ko/docs/remote-servers/#next-steps) `Copy Anchor Link`(앵커 링크 복사)

-   [Orca 실행 방식](/orca-docs-ko/docs/ways-to-run/)에서 모든 실행 모드를 비교합니다.
-   노트북이 Orca 런타임을 소유해야 할 때 [SSH 워크트리](/orca-docs-ko/docs/ssh/)를 사용합니다.
-   [Orca CLI 참조](/orca-docs-ko/docs/cli/reference/)에서 `orca serve` 플래그와 자동화 명령을 확인합니다.
