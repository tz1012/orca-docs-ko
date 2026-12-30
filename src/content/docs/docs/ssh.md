---
title: "SSH 작업 트리"
sourceUrl: https://orca.dev/docs/ssh
checkedAt: "2026-12-30T01:03:35.465Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

관리형 Orca 서버, 포트 전달, MFA 지원을 사용해 SSH로 원격 Linux, macOS, Windows 컴퓨터에서 코딩 에이전트와 Git 작업 트리를 실행합니다.

Orca는 SSH를 통해 원격 컴퓨터의 에이전트를 제어할 수 있습니다. 장시간 빌드, GPU 서버, 또는 노트북에서 작업을 실행하기에 적합하지 않은 환경에 유용합니다.

네 가지 실행 모드 중 하나

SSH는 원격 컴퓨팅 환경에서 에이전트를 실행하는 한 가지 방법입니다. 로컬, 자체 호스팅 서버 및 임시 VM 방식은 [Orca 실행 방식](/orca-docs-ko/docs/ways-to-run/)을 참조합니다.

![SSH 원격 작업공간 — 에이전트는 원격 호스트에서 실행되고 편집기와 diff는 로컬에 유지됩니다](/orca-docs-ko/assets/mirror/7927caeb8acdb148029bd23edc29d2f97400d39ef3df292650577242909158f3.jpg)

SSH 원격 작업공간 — 에이전트는 원격 호스트에서 실행되고 편집기와 diff는 로컬에 유지됩니다.

## [SSH 대상 추가](/orca-docs-ko/docs/ssh/#add-an-ssh-target)`Copy Anchor Link`(앵커 링크 복사)

1.  [`Settings → Remote hosts`(설정 → 원격 호스트)](/orca-docs-ko/docs/settings/)를 엽니다.
2.  **`Add Target`(대상 추가)**을 클릭합니다. 호스트 양식은 목록 아래가 아니라 모달로 열리므로 호스트 목록이 길어도 `Host`(호스트), `Advanced`(고급), `Save`(저장)에 접근할 수 있습니다. 편집에도 같은 대화 상자를 사용하며 대상 레이블과 `user@host:port`가 표시됩니다.
3.  호스트, 사용자, 포트, 선택적 ID 파일을 입력합니다. 또는 같은 대화 상자에서 **`OpenSSH config`(OpenSSH 구성)** 선택기를 열어 `~/.ssh/config`과 `Include`로 포함된 파일을 검색하고 호스트 하나를 선택해 양식을 미리 채웁니다. Orca에 이미 저장된 호스트에는 **`In Orca`(해당 앱에 있음)** 배지가 표시됩니다. 해당 흐름이 제공되면 구성에서 호스트를 한꺼번에 가져올 수도 있습니다.
4.  키가 암호로 보호되어 있으면 처음 사용할 때 Orca가 암호 입력을 요청합니다.
5.  **`Test`(테스트)**로 연결을 확인한 다음 **`Save`(저장)**를 클릭합니다.

변경 사항이 있는 add/edit 양식은 바깥쪽 클릭을 무시하므로 실수로 다른 곳을 클릭해도 입력한 필드가 사라지지 않습니다. 입력 내용을 버리려면 `Escape`(Esc 키), `Cancel`(취소) 또는 ×를 사용합니다.

Orca는 Orca에 이미 등록된 컴퓨터를 두 번째 대상으로 추가하지 않습니다. 실행 시, **`Add all`(모두 추가)** 또는 Settings에서 `~/.ssh/config`을 가져오면 OpenSSH(`ssh -G`)에 새 별칭의 실제 연결 위치(호스트, 포트, 사용자, 점프 호스트 또는 프록시 명령)를 묻습니다. 저장된 대상과 같은 위치로 해석되는 별칭은 건너뛰고 선택기에 **`In Orca`(해당 앱에 있음)**으로 표시합니다. 포트, 사용자, `ProxyJump`, `ProxyCommand`가 다르면 별도 대상으로 유지됩니다. 호스트 이름은 대소문자를 구분하지 않지만 SSH 사용자 이름의 대소문자는 유지합니다. `HostName`가 없는 별칭은 별칭 자체의 이름으로 연결되므로, `HostName`를 해당 IP로 지정한 경우에만 IP 대상과 일치합니다. Orca는 DNS로 이름을 조회하지 않습니다. `ssh -G`를 사용할 수 없으면 별칭 이름만으로 일치 여부를 판단합니다.

가져오기는 `Host` 블록만 읽습니다. `Host` 줄의 구체적인 별칭은 각각 추가하지만 `*`, `?`, `!`가 포함된 패턴은 건너뜁니다. `Match` 블록에서는 대상을 추가하지 않습니다. `Match` 줄이 위의 `Host` 블록을 끝내며, 가져오기는 다음 `Host` 줄까지 그 안의 줄을 무시합니다. 자체 SSH 구성 블록을 작성하는 도구는 `Host <name>` 대신 `Match originalhost <name>`를 사용해 컴퓨터가 가져오기 대상이 되지 않도록 할 수 있습니다. Orca는 구문 분석 전에 `Include` 파일을 해당 위치에 펼칩니다. 따라서 포함된 파일의 `Host` 블록은 `Include` 줄이 `Match` 블록 안에 있어도 가져옵니다.

`~/.ssh/config`에서 가져온 대상을 Settings 또는 `orca host rm`로 제거하면, 실행 시 자동으로 이루어지는 가져오기나 **`Sync ~/.ssh/config**`(해당 구성 동기화)**, **`Add all`(모두 추가)**이 그 별칭을 다시 추가하지 않습니다. **`Restore removed hosts…`(제거한 호스트 복원…)**를 `Settings → Remote hosts`(설정 → 원격 호스트)에서 선택하면 다시 추가할 수 있습니다.

## [호스트 키 확인](/orca-docs-ko/docs/ssh/#host-key-verification)`Copy Anchor Link`(앵커 링크 복사)

Orca는 기본 제공 SSH 연결을 유효한 OpenSSH `known_hosts` 파일 및 이전에 저장한 키와 대조해 확인합니다. 기존 항목이 일치하면 별도 안내 없이 연결합니다. 기본 정책에서는 Orca가 호스트에 처음 접속할 때 이를 허용하고 기억하며 지문을 표시합니다. `StrictHostKeyChecking yes`는 알 수 없는 호스트를 거부하고, `no` / `off`는 신뢰 기록을 저장하지 않고 허용합니다.

변경되었거나 폐기되었거나 예기치 않게 유형이 다른 키는 Orca가 암호 또는 키 암호를 묻기 전에 거부됩니다. 호스트를 의도적으로 재구축하거나 다시 프로비저닝했다면 먼저 새 지문을 확인한 다음 오류에 표시된 복구 절차를 따릅니다. `known_hosts` 불일치인 경우 Orca는 적절한 `ssh-keygen -R` 명령어를 제공합니다(필요한 경우 대괄호로 묶인 호스트와 포트 포함).

## [대상 사용](/orca-docs-ko/docs/ssh/#use-a-target)`Copy Anchor Link`(앵커 링크 복사)

작업 트리를 생성할 때 로컬 대신 SSH 대상을 선택합니다. Orca은 다음을 수행합니다.

- 원격 호스트에 git 작업 트리를 만듭니다.
- SSH 연결을 통해 원격으로 에이전트를 실행합니다.
- 편집기, 차이점 및 브라우저가 여전히 로컬처럼 느껴지도록 파일 이벤트를 동기화합니다.

처음 연결할 때 Orca는 사용자의 SSH 연결을 통해 호스트에 관리형 서버를 설치합니다. Settings에는 **`Orca on your SSH hosts`(SSH 호스트의 해당 서버)** 아래에 표시됩니다. 코드와 파일은 기존 위치에 남고 Orca의 프로젝트, 탭, 터미널 목록만 호스트로 이동합니다.

관리형 서버가 SSH 호스트에서 실행되므로 호스트, 클라이언트, 에이전트가 구조화된 세션을 지원하는 경우 지원되는 에이전트를 해당 호스트의 [구조화된 채팅 UI](/orca-docs-ko/docs/agents/native-chat/)에서 열 수 있습니다. 이때 에이전트는 SSH 호스트에서 실행됩니다. 관리형 Orca 서버 없이 직접 연결된 SSH 세션이나 지원되지 않는 에이전트 및 실행 방식은 터미널 기반 채팅 UI 또는 터미널을 사용합니다.

## [고급 연결 옵션](/orca-docs-ko/docs/ssh/#advanced-connection-options)`Copy Anchor Link`(앵커 링크 복사)

`Settings → Remote hosts`(설정 → 원격 호스트)를 열고, 대상을 편집하고, 호스트에 프록시, 점프 호스트 또는 SSH 멀티플렉싱 재정의가 필요한 경우 `Advanced Connection`(고급 연결)을 확장합니다. Orca은 기본적으로 `Reuse SSH connection for faster setup`(더 빠른 설정을 위해 SSH 연결 재사용)을 활성화합니다. 이는 macOS 및 Linux에서 OpenSSH 연결 재사용을 사용하므로 설정 명령이 각각 새로운 SSH 핸드셰이크를 지불하지 않습니다. SSH 정책이 멀티플렉싱 세션을 거부하는 호스트에 대해서만 이 기능을 끄십시오.

**`Reconnect on launch`(실행 시 다시 연결)**는 기본적으로 켜져 있습니다. 앱을 종료할 때 연결되어 있던 호스트는 Orca가 시작될 때 다시 연결됩니다. 자주 절전 상태가 되거나 네트워크에서 분리되는 컴퓨터처럼 필요할 때만 연결할 호스트에서는 이 기능을 끕니다. 그러면 Orca는 해당 호스트와 이를 통해 연결되는 Orca 서버를 시작 시 연결하지 않으며, 사용자가 연결할 때까지 작업공간에 **`Connect`(연결)**가 표시됩니다. 그동안 해당 호스트의 예약 자동화는 실행되지 않습니다.

## [암호](/orca-docs-ko/docs/ssh/#passphrases)`Copy Anchor Link`(앵커 링크 복사)

암호는 Orca 세션이 지속되는 동안 메모리에 보관됩니다. Orca를 닫으면 해당 내용이 지워집니다. SSH 설정에서 더 긴 TTL을 선택할 수 있습니다.

## [다단계 로그인](/orca-docs-ko/docs/ssh/#multi-factor-sign-in)`Copy Anchor Link`(앵커 링크 복사)

확인 코드나 기타 키보드 대화형 프롬프트(일회용 암호, MFA 요청 또는 유사한 프롬프트)를 요구하는 호스트도 기본 제공 연결을 통해 사용할 수 있습니다. Orca가 프롬프트를 사용자에게 전달하고 답변을 호스트로 전달합니다. 프롬프트가 스크립트로 작성된 설정 단계의 일부이면 연결에 실패하는 대신 사용자가 답할 수 있는 단계로 연기됩니다.

기본 제공 클라이언트와 호스트 사이에 호환되는 SSH 알고리즘이 없으면 Orca는 시스템의 `ssh`를 통해 다시 시도합니다. 이때 해당 설치에 구성된 알고리즘을 사용할 수 있습니다.

## [상태](/orca-docs-ko/docs/ssh/#status)`Copy Anchor Link`(앵커 링크 복사)

원격 작업 트리는 SSH 상태를 실시간 칩으로 표시합니다. 연결됨은 녹색, 다시 연결 중은 노란색, 연결 끊김은 빨간색입니다. SSH 호스트가 연결 중일 때 Orca는 **저장된 로컬 메타데이터**에서 작업공간 목록을 가져와 실제 공급자가 준비될 때까지 사이드바가 비지 않도록 합니다. 연결이 완료되면 해당 행이 권한 있는 원격 상태로 갱신됩니다. 연결이 끊겨도 실행 중인 에이전트는 종료되지 않습니다. Orca가 다시 연결해 세션을 재부착하고 스크롤된 출력을 재생하며, 전체 화면 앱 패널을 빈 화면이나 깨진 화면 대신 마지막 렌더링 프레임에서 복원합니다. 복원된 SSH 터미널이 다시 연결되는 동안 입력한 키도 버리지 않고 유지합니다. 호스트 연결이 끊기면 해당 작업공간 카드에 **`Connect`(연결)** 또는 재연결 컨트롤이 인라인으로 표시되어 터미널 오버레이나 상태 표시줄을 찾지 않고도 복구할 수 있습니다. “Multiplexer disposed” 유형 오류로 SSH 연결이 끊겨도 Orca가 자동 복구하므로 앱을 다시 시작할 때까지 패널이 멈추지 않습니다. 에이전트 상태(작업 중/유휴/차단)는 로컬과 동일하게 SSH를 통해 전파되므로 사이드바와 [에이전트 피드](/orca-docs-ko/docs/activity/)에 원격 에이전트가 실시간으로 반영됩니다.

## [앱 종료 시 세션](/orca-docs-ko/docs/ssh/#sessions-across-app-close)`Copy Anchor Link`(앵커 링크 복사)

데스크톱 앱을 닫아도 더 이상 원격 PTY 세션이 종료되지 않습니다. 세션은 호스트의 관리형 Orca 서버에 있으므로 노트북에서 Orca를 닫아도 유지됩니다. 앱을 다시 열고 대상에 연결하면 스크롤백이 유지된 **`attached`(연결됨)** 상태로 세션이 해당 탭에 복원됩니다. 관리 서버의 구조화된 채팅은 응답 실행 중이거나 질문이 대기 중일 때 공급자를 계속 로드하므로 데스크톱 연결이 끊겨도 승인이 남아 있습니다. 호스트와 연결이 끊겼다는 사실만으로 작업이 중지된 것은 아니므로 같은 작업 트리에서 두 번째 에이전트를 시작하기 전에 호스트를 확인합니다.

## [다시 연결 및 다시 시작](/orca-docs-ko/docs/ssh/#reconnect-and-restart)`Copy Anchor Link`(앵커 링크 복사)

열린 파일, 실행 중인 에이전트 탭 및 일시 중지된 Claude 또는 Codex 재개 제안은 SSH 재연결과 앱 재시작 후에도 유지되므로 작업 공간이 떠났을 때의 상태로 돌아옵니다. 연결이 끊긴 동안 입력한 키는 연결이 복구되면 순서대로 정확히 한 번 전달되며, 창의 스크롤백과 크기도 재연결 후 유지됩니다. 관리형 서버 업데이트 후에는 열린 탭이 다시 연결됩니다. 오래전에 닫은 탭이 더 이상 빈 셸로 돌아오지 않으며, 마지막 탭을 닫은 SSH 작업 트리를 클릭하면 새 터미널이 열립니다.

텍스트를 출력하는 셸 시작 파일, 항목이 수만 개인 폴더, 64비트 ARM Linux 서버도 더 이상 연결을 실패시키거나 끊지 않습니다. 두 컴퓨터가 같은 경로를 공유하더라도 파일, 브라우저 탭, 링크, 끌어 놓기는 각각이 속한 컴퓨터에 유지됩니다.

## [SSH 호스트의 orca CLI](/orca-docs-ko/docs/ssh/#the-orca-cli-on-an-ssh-host)`Copy Anchor Link`(앵커 링크 복사)

기본적으로 SSH 호스트에서 실행되는 `orca` 명령은 해당 호스트 자체의 터미널 및 오케스트레이션 메시지에만 접근합니다. 그곳의 에이전트는 자신을 파견한 코디네이터에 계속 보고할 수 있지만 다른 호스트, 데스크톱 제어, 계정 또는 설정에는 접근할 수 없습니다. 해당 호스트의 에이전트가 `orca`를 통해 작업 트리를 만들고, 터미널을 열고, 작업을 파견하도록 허용하려면 해당 호스트의 **`Allow this host's orca CLI to control Orca`(이 호스트 CLI의 앱 제어 허용)**을 켭니다(`Settings → Remote hosts → edit the host → Advanced Connection`(설정 → 원격 호스트 → 호스트 편집 → 고급 연결)). v1.4.224에서 이어진 터미널에는 `orca`가 없습니다. 같은 호스트의 새 터미널에서 `orca` 명령을 실행합니다.

Orca가 호스트에서 삭제할 수 없는 SSH 작업 공간을 삭제할 때 **`Remove from Orca`(Orca에서 제거)**를 선택하면 앱에서만 제거하고 호스트의 파일은 그대로 둡니다.

## [원격 파일 및 폴더 다운로드](/orca-docs-ko/docs/ssh/#downloading-remote-files-and-folders)`Copy Anchor Link`(앵커 링크 복사)

SSH 작업 트리 파일 탐색기에서 마우스 오른쪽 버튼을 클릭합니다.

-   **`File`(파일)** → **`Download`(다운로드)** — 네이티브 저장 대화 상자를 열고 파일을 노트북에 복사합니다.
-   **`Folder`(폴더)** → **`Download Folder`(폴더 다운로드)** — 선택한 폴더에 재귀적으로 다운로드합니다(데스크톱만 해당).

Orca는 연결과 동일한 SSH 전송 경로를 사용합니다. 폴더 다운로드는 연결에서 재귀 폴더 전송(일반적으로 전체 SFTP)을 지원한다고 알릴 때만 표시됩니다. 시스템 OpenSSH 전용 전송을 유지하는 연결은 **파일**을 다운로드할 수 있어도 **`Download Folder`(폴더 다운로드)**가 표시되지 않을 수 있습니다.

이 작업은 데스크톱 전용입니다. Electron의 저장 대화 상자를 사용하므로 웹 클라이언트에는 `Download`(다운로드)가 제공되지 않습니다.

## [VS Code, Cursor 또는 Zed에서 원격 작업공간 열기](/orca-docs-ko/docs/ssh/#open-a-remote-workspace-in-vs-code-cursor-or-zed)`Copy Anchor Link`(앵커 링크 복사)

SSH 작업 트리에서는 구성된 앱이 VS Code, VS Code Insiders, Cursor, Zed일 때 작업 트리 메뉴의 **`Open in`(다음에서 열기)** 목록으로 원격 경로를 자체적으로 SSH 호스트를 여는 편집기에 전달할 수 있습니다. `code` / `code-insiders` / `cursor` / `zed` 또는 해당 실행기의 직접 경로를 사용할 수 있습니다.

1.  편집기가 목록에 나오도록 **`Settings → General → Workspaces → Open in`(설정 → 일반 → 작업공간 → 다음에서 열기)**를 구성합니다. 사전 설정이나 사용자 지정 명령을 사용할 수 있습니다.
2.  SSH 작업 트리를 오른쪽 클릭하거나 작업 트리 오버플로 메뉴를 열고 **`Open in`(다음에서 열기)**에서 편집기를 선택합니다.
3.  Orca가 해당 호스트와 작업 트리 경로를 대상으로 편집기를 실행합니다. 메뉴 항목에는 **`Remote SSH`(원격 SSH)** 배지가 표시될 수 있습니다.
    -   VS Code와 Cursor는 Remote-SSH `--remote ssh-remote+<host> <path>`를 사용합니다. 22번 이외의 포트를 쓰는 호스트는 로컬 SSH 구성에 별칭이 필요합니다.
    -   Zed는 SSH URL `zed ssh://[user@]host[:port]/<path>`를 사용하므로 사용자 지정 포트도 별칭 없이 작동합니다. ID 파일, 점프 호스트, 프록시 명령이 있는 수동 호스트는 URL에 이 정보를 담을 수 없으므로 여전히 별칭이 필요합니다.

**`Not supported for this remote path:`(이 원격 경로에서 지원되지 않음)** 다른 편집기, 복합 셸 명령, 활성 **Remote Orca Server** 런타임을 통한 열기는 지원하지 않으며 이러한 항목은 **`Local only`(로컬 전용)**로 유지됩니다. Finder/Explorer 항목은 로컬 경로에만 사용하세요.

## [Kerberos/GSSAPI](/orca-docs-ko/docs/ssh/#kerberos--gssapi)`Copy Anchor Link`(앵커 링크 복사)

OpenSSH 구성의 호스트에 `GSSAPIAuthentication yes`가 설정되어 있으면 Orca는 해당 대상에 **시스템 OpenSSH** 전송을 우선 사용합니다(내장 ssh2 클라이언트는 GSSAPI를 지원하지 않음). 연결하기 전에 유효한 Kerberos 티켓(`kinit` / 조직의 SSO)을 유지합니다. 수동 대상도 시스템 SSH를 사용하도록 구성하면 GSSAPI를 활성화할 수 있습니다.

구성에서 가져온 호스트에 별도의 `Kerberos mode`(Kerberos 모드) 스위치를 켤 필요는 없습니다. 가져오기/`ssh -G`가 플래그를 전달합니다.

## [FIDO2 / 보안 키](/orca-docs-ko/docs/ssh/#fido2--security-keys)`Copy Anchor Link`(앵커 링크 복사)

하드웨어 기반 OpenSSH ID(`ed25519-sk`, `ecdsa-sk`, 에이전트 기반 보안 키 포함)도 내장 ssh2 클라이언트 대신 **시스템 OpenSSH**를 사용합니다. Orca은 ID 파일에서 키 유형을 감지하고 연결을 OS OpenSSH 바이너리에 넘기므로 터치/PIN 프롬프트가 평소처럼 작동합니다. 일반 Ed25519, ECDSA 및 RSA 키는 내장 전송 방식을 계속 사용합니다. 시스템에서 OpenSSH를 사용할 수 없으면 이를 설치해 `PATH`에 추가하거나 일반적인 Windows/macOS/Linux 위치에 배치할 때까지 해당 FIDO2 대상에서 인증할 수 없습니다.

## [관리형 Orca 서버](/orca-docs-ko/docs/ssh/#managed-orca-server)`Copy Anchor Link`(앵커 링크 복사)

처음 연결할 때 Orca는 호스트에 자체 서버, 즉 함께 제공하며 최신 상태로 유지하는 고정 버전 런타임을 설정합니다. 따라서 호스트의 Node 버전이 잘못되었거나 빌드 도구가 없어도 더 이상 연결이 실패하지 않습니다. 이 기능을 켜는 별도 설정은 없습니다.

컴퓨터와 호스트 어느 쪽에서도 Node.js 런타임을 다운로드할 수 없으면 연결 오류에 **`Use a Node.js mirror…`(Node.js 미러 사용…)**가 표시됩니다. 미리 입력된 미러를 검토하거나 바꾼 다음 **`Save and retry`(저장 후 재시도)**를 선택합니다. Orca는 각 다운로드를 고정된 체크섬과 대조해 확인합니다. 구성한 미러도 실패하면 다시 연결하기 전에 **`Settings → Advanced → Network`(설정 → 고급 → 네트워크)**를 열어 미러를 수정합니다.

-   비어 있는 호스트는 설정 후 관리 서버에 연결됩니다.
-   이미 Orca 프로젝트가 있지만 열린 터미널이 없는 호스트는 다음 연결 시 프로젝트, 폴더, 프로젝트 그룹 및 열린 편집기 탭을 관리 서버로 이동합니다.
-   v1.4.224에서 실행 중인 채로 남은 터미널은 업그레이드와 재연결 중에도 기존 탭에서 계속 작동하며, 해당 호스트의 새 터미널은 관리 서버에서 열립니다.
-   관리 서버를 실행할 수 없는 호스트는 더 이상 이전 SSH 런타임으로 대체되지 않습니다. 해당 이유와 함께 연결이 실패하고 **`Settings → SSH Hosts`(설정 → SSH 호스트)**에 이유가 표시됩니다. 해당 호스트에 계속 연결하려면 이전 Orca 버전을 사용합니다.

각 서버는 **`Settings → Orca on your SSH hosts`(설정 → SSH 호스트의 해당 서버)**에서 관리합니다. 버전과 실행 중인 터미널을 확인하고 **`Update`(업데이트)**, **`Roll back`(롤백)**, 중단된 업데이트의 **`Recover`(복구)**, **`Stop…`(중지…)** 또는 **`Forget…`(등록 해제…)**을 사용할 수 있습니다. 터미널이 실행 중이어도 **`Update anyway`(그래도 업데이트)**를 선택하면 터미널을 닫지 않고 서버를 업데이트합니다. CLI에서도 `orca environment status|update|rollback|recover|stop|forget`로 같은 작업을 수행할 수 있습니다. [CLI 참조](/orca-docs-ko/docs/cli/reference/#automations-environments-and-hooks)를 확인하세요.

### [Alpine Linux 호스트](/orca-docs-ko/docs/ssh/#alpine-linux-hosts)`Copy Anchor Link`(앵커 링크 복사)

Orca가 관리하는 서버에는 기본 Alpine 설치에 포함되지 않은 `libstdc++`가 필요합니다. 호스트에서 root 권한으로 `apk add libstdc++`를 실행한 뒤 다시 연결합니다.

### [런타임 선택](/orca-docs-ko/docs/ssh/#runtime-choices)`Copy Anchor Link`(앵커 링크 복사)

이전의 호스트별 **`Runtime`(런타임)** 선택기(Auto / Orca 관리형 Node / Host Node)와 릴레이 전용 수명 주기 설정은 제거되었습니다. 모든 SSH 연결은 관리형 Orca 서버에서 실행됩니다. 지원되지 않는 OS나 CPU, `noexec` 홈 디렉터리 또는 포트 전달을 거부하는 SSH 서버 때문에 Orca가 호스트에서 관리 서버를 실행할 수 없으면 자동으로 대체하지 않고 **`Settings → SSH Hosts`(설정 → SSH 호스트)**에 연결할 수 없는 이유를 표시합니다.

### [네이티브 빌드 도구가 필요한 Linux 호스트](/orca-docs-ko/docs/ssh/#linux-hosts-needing-native-build-tools)`Copy Anchor Link`(앵커 링크 복사)

Linux 호스트에 맞는 미리 빌드된 네이티브 `node-pty` 바이너리가 없으면 Orca가 호스트에서 직접 컴파일합니다. 이때 **make**, **C++ 컴파일러**, **python3**가 필요합니다.

-   Debian/Ubuntu: `sudo apt-get install -y build-essential python3`
-   Fedora/RHEL: `sudo dnf install -y make gcc gcc-c++ python3`
-   SLES/openSUSE: `sudo zypper install -y make gcc gcc-c++ python3`(SLES 15/openSUSE Leap 15에서는 `gcc13 gcc13-c++` 이상을 설치하고 `CC`/`CXX` 또는 `/usr/bin/g++`가 이를 가리키도록 설정합니다. Node 24 네이티브 애드온에는 GCC 12.2 이상이 필요합니다.)
-   Alpine: `sudo apk add build-base python3`
-   Arch: `sudo pacman -S --needed base-devel python`

도구를 설치한 뒤 다시 연결하면 Orca가 네이티브 모듈을 빌드할 수 있습니다.

## [Windows 호스트](/orca-docs-ko/docs/ssh/#windows-hosts)`Copy Anchor Link`(앵커 링크 복사)

Orca는 Windows PC를 SSH 호스트로 사용할 수 있습니다. OpenSSH 서버에는 Windows 10 빌드 1809 이상 또는 Windows Server 2019 이상이 필요합니다. 해당 PC가 이미 Orca 데스크톱 앱을 실행 중인 경우 [원격 Orca 서버](/orca-docs-ko/docs/remote-servers/)는 OpenSSH 서버 설정이 필요하지 않기 때문에 일반적으로 더 간단합니다. 대신 SSH를 사용하려면 PC를 한 번 준비하세요. Microsoft의 [Windows용 OpenSSH 시작하기](https://learn.microsoft.com/windows-server/administration/openssh/openssh_install_firstuse)에서는 각 단계를 더 자세히 다룹니다.

### [1\. OpenSSH 서버 설치](/orca-docs-ko/docs/ssh/#1-install-openssh-server)`Copy Anchor Link`(앵커 링크 복사)

Settings에서 **`OpenSSH Server`(OpenSSH 서버)**를 **`Optional features`(선택적 기능)**로 설치합니다. Windows 버전에 따라 위치가 다르므로 Settings에서 “Optional features”를 검색하세요. 또는 관리자 권한 PowerShell에서 다음 명령을 실행합니다.

`Copy Text`(텍스트 복사)

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```

### [2\. sshd 서비스 시작](/orca-docs-ko/docs/ssh/#2-start-the-sshd-service)`Copy Anchor Link`(앵커 링크 복사)

어떤 방법으로 설치했든 서비스를 시작하고 Windows가 시작될 때 자동으로 실행되도록 설정합니다. 관리자 권한 PowerShell에서 다음을 실행합니다.

`Copy Text`(텍스트 복사)

```
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

Orca에서 연결을 수락하는 대상이 없다고 표시되면 일반적으로 `sshd` 서비스가 실행 중이 아닙니다.

### [3\. 방화벽 규칙 확인](/orca-docs-ko/docs/ssh/#3-check-the-firewall-rule)`Copy Anchor Link`(앵커 링크 복사)

OpenSSH Server를 설치하면 포트 22에 `OpenSSH-Server-In-TCP`라는 인바운드 방화벽 규칙이 생성되고 활성화됩니다. 다음과 같이 확인합니다.

`Copy Text`(텍스트 복사)

```
Get-NetFirewallRule -Name OpenSSH-Server-In-TCP | Select-Object Name, Enabled, Profile
```

-   `Enabled`가 `False`이고 `Profile`가 SSH를 활성화하려는 네트워크 유형만 나열하는 경우 `Enable-NetFirewallRule -Name OpenSSH-Server-In-TCP`를 사용하여 활성화하세요.

-   규칙이 없으면 Windows가 비공개로 처리하는 네트워크에서만 SSH를 허용하는 규칙을 만듭니다.

    Copy Text

    ```
    New-NetFirewallRule -Name OpenSSH-Server-In-TCP -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22 -Profile Private
    ```

다른 포트나 네트워크 프로필과 같은 다른 설정에 대해서는 Microsoft의 [Windows 방화벽 개요](https://learn.microsoft.com/windows/security/operating-system-security/network-security/windows-firewall/)를 참조하세요.

노트북에서 PC로 연결되는 네트워크 경로가 여전히 필요합니다. 신뢰할 수 있는 홈 네트워크나 Tailscale을 사용할 수 있습니다. 포트 22를 공용 인터넷으로 전달하지 마세요.

### [4\. 로그인](/orca-docs-ko/docs/ssh/#4-sign-in)`Copy Anchor Link`(앵커 링크 복사)

별도의 Windows 사용자를 만들 필요는 없습니다. 아래 방법 중 하나를 사용할 수 있으면 현재 사용 중인 계정으로 SSH에 로그인할 수 있습니다. 해당 PC의 에이전트가 접근할 수 있는 범위를 제한하려는 경우에는 별도의 표준 계정을 선택적으로 만들 수 있습니다.

-   **`User name:`(사용자 이름:)** PC에서 `whoami`를 실행합니다. 로컬 계정이면 `computer\name`, 도메인 계정이면 `domain\name` 형식으로 출력됩니다. 로컬 계정에는 백슬래시 뒤의 부분을 사용하고, 도메인 계정에는 전체 `domain\name` 형식을 사용합니다.
-   **`Password:`(비밀번호:)** 비밀번호 로그인에는 해당 계정의 Windows 비밀번호를 사용합니다. Microsoft 계정으로 Windows에 로그인한다면 Windows Hello PIN이 아니라 Microsoft 계정 비밀번호를 사용해야 합니다. 비밀번호 없는 Microsoft 계정처럼 SSH에서 사용할 비밀번호가 없는 계정도 있습니다.
-   **`Key:`(키:)** Microsoft는 로컬 계정과 Active Directory 계정의 키 로그인을 지원합니다. 공개 키를 둘 위치는 계정 유형에 따라 다릅니다.
    -   **`Standard account:`(표준 계정:)** 로그인할 계정의 프로필 폴더에 있는 `.ssh\authorized_keys`이며, 일반적으로 `C:\Users\<name>\.ssh\authorized_keys`입니다.

    -   **`Administrator account:`(관리자 계정:)** `sshd`는 프로필 파일을 무시하고 대신 `C:\ProgramData\ssh\administrators_authorized_keys`를 읽습니다. 기본적으로 PC의 모든 관리자 계정이 이 파일 하나를 공유하므로 여기에 추가한 키로 어느 관리자 계정으로든 로그인할 수 있습니다. SYSTEM과 Administrators 그룹만 이 파일에 접근할 수 있어야 하며 둘 다 모든 권한을 가져야 합니다. 관리자 권한 PowerShell에서 다음을 실행합니다.

        Copy Text

        ```
        Add-Content -Force -Path "$env:ProgramData\ssh\administrators_authorized_keys" -Value '<your public key>'
        icacls.exe "$env:ProgramData\ssh\administrators_authorized_keys" /inheritance:r /grant "*S-1-5-32-544:F" /grant "*S-1-5-18:F"
        ```

        `/inheritance:r`는 상속된 항목을 제거하지만 파일에 직접 설정된 항목은 유지합니다. 이후 `icacls.exe "$env:ProgramData\ssh\administrators_authorized_keys"`를 실행하고 SYSTEM과 Administrators 이외의 항목을 모두 제거하세요.

Windows OpenSSH는 Microsoft Entra ID 계정으로 비밀번호 또는 키를 사용해 로그인하는 방식을 지원하지 않습니다. 대신 해당 PC의 로컬 계정이나 Active Directory 계정을 사용하세요.

Microsoft의 [키 기반 인증 가이드](https://learn.microsoft.com/windows-server/administration/openssh/openssh_keymanagement)에 더 자세한 내용이 있습니다.

### [5\. 도구 및 파일 전송](/orca-docs-ko/docs/ssh/#5-tools-and-file-transfer)`Copy Anchor Link`(앵커 링크 복사)

사용할 Git과 에이전트 CLI를 PC에 설치하고 해당 PC에서 로그인합니다. Orca는 처음 연결할 때 SSH를 통해 자체 서버를 설치합니다. `C:\ProgramData\ssh\sshd_config`의 기본 `Subsystem sftp sftp-server.exe` 줄을 유지하세요. SFTP가 없으면 PC에 PowerShell 7이 설치된 경우에만 Orca가 파일을 안정적으로 쓸 수 있습니다.

## [포트 포워딩](/orca-docs-ko/docs/ssh/#port-forwarding)`Copy Anchor Link`(앵커 링크 복사)

원격 작업 트리의 오른쪽 사이드바에는 **`Ports`(포트)** 탭이 있으며 `Cmd+Shift+I`로 전환할 수 있습니다. Orca는 노트북이 아니라 작업 트리가 실행되는 자체 호스트, 즉 관리형 SSH 서버나 페어링된 서버를 검사하고 수신 대기 포트를 **`Detected`(감지됨)** 아래에 나열합니다. 한 번 클릭하면 사용자에게 전달할 수 있고 같은 패널에서 감지된 포트를 중지할 수도 있습니다. 전달을 수동으로 추가·편집·제거할 수 있습니다. 저장된 전달은 관리형 호스트가 다시 연결되면 복원되고 앱을 다시 시작해도 유지됩니다. 권한이 필요한 원격 포트는 로컬에서 자동으로 다른 포트에 매핑됩니다(예: 원격 80 → 로컬 10080). 저장된 전달을 시작하지 못하면 해당 행에 이유가 표시되고 제거할 수 있습니다. 관리형 SSH 호스트에서는 감지된 포트의 **`Forward`(전달)**를 선택해 전달 대화 상자를 엽니다. 공유 Linux 호스트의 감지 목록에서는 다른 로그인 사용자가 소유한 포트를 제외하지만 root 및 시스템 서비스 포트는 계속 표시합니다.

## [macOS 호스트: 로컬 네트워크 액세스](/orca-docs-ko/docs/ssh/#macos-hosts-local-network-access)`Copy Anchor Link`(앵커 링크 복사)

macOS 15 이상에서는 SSH 호스트의 터미널이 호스트의 로컬 네트워크 장치에 접근하지 못할 수 있습니다. 예를 들어 `kubectl`, Homebrew `node` 또는 `python`, `.local` 이름이 `no route to host` 오류로 실패할 수 있습니다. macOS는 호스트에서 Orca 서버를 시작한 SSH 세션에 네트워크 접근 권한을 부여하며, 해당 세션이 끝나면 서버 터미널에서 시작한 프로그램을 차단합니다. `/usr/bin/curl` 같은 Apple 자체 도구는 계속 작동하며 루프백 연결도 영향을 받지 않습니다. **`Allow full disk access for remote users`(원격 사용자에게 전체 디스크 접근 허용)**를 통해 부여한 전체 디스크 접근 권한도 같은 방식으로 중단될 수 있습니다.

Orca가 이 상태를 감지하면 **`Settings → Remote hosts`(설정 → 원격 호스트)**의 호스트 상태에 안내가 표시되고 **`Restart Orca’s server…`(해당 서버 다시 시작…)**가 제공됩니다. 이 작업은 현재 연결에서 서버를 다시 시작합니다. Orca는 아직 열린 터미널이 잃어버린 접근 상태를 유지하므로 호스트에서 실행 중인 터미널이 없을 때만 서버를 다시 시작합니다. 먼저 터미널을 닫으세요.

문제를 완전히 방지하려면 호스트의 관리자가 로컬 네트워크 검사에서 로컬 주소 범위를 제외할 수 있습니다(macOS 15.5 이상, Apple의 [TN3179](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy) 참조). 예외는 나열된 범위에 대해 해당 Mac의 모든 앱에 적용됩니다.

`Copy Text`(텍스트 복사)

```
sudo defaults write com.apple.network.local-network AllowedEthernetLocalNetworkAddresses -array "10.0.0.0/8" "172.16.0.0/12" "192.168.0.0/16"
sudo defaults write com.apple.network.local-network AllowedWiFiLocalNetworkAddresses -array "10.0.0.0/8" "172.16.0.0/12" "192.168.0.0/16"
```

변경 사항을 적용하려면 Mac을 다시 시작합니다. 되돌리려면 `sudo defaults delete com.apple.network.local-network AllowedEthernetLocalNetworkAddresses`를 실행하고 Wi-Fi 키에도 같은 작업을 한 뒤 다시 시작합니다.
