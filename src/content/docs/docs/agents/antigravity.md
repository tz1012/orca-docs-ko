---
title: "Antigravity CLI 설정"
sourceUrl: https://orca.dev/docs/agents/antigravity
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

사용자 지정 설치 경로, WSL, 원격 호스트를 포함하여 Google의 agy CLI를 설치하고 찾아 실행합니다.

Orca은 명령이 `agy`인 Google의 **Antigravity CLI**를 실행합니다. Antigravity 데스크톱 애플리케이션만 설치해도 해당 명령이 컴퓨터에 추가되지는 않으며, 별도의 `gemini` 명령은 Orca의 다른 에이전트입니다. 여러 `agy` 로그인을 저장하고 전환하려면 [Antigravity 계정](/orca-docs-ko/docs/agents/antigravity-accounts/)을 참조합니다.

## [먼저 CLI 확인](/orca-docs-ko/docs/agents/antigravity/#check-the-cli-first) `Copy Anchor Link`(앵커 링크 복사)

Orca은 `agy`을 대신 설치하지 않습니다. [Google 설치 프로그램](https://antigravity.google/docs/getting-started?tab=cli)으로 설치한 뒤, 업데이트된 `PATH`을 인식하도록 새 터미널을 엽니다.

macOS 또는 Linux에서는 다음 명령으로 설치합니다(`~/.local/bin/agy`에 설치됨).

`Copy Text`(텍스트 복사)

```
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

Windows에서는 PowerShell에서 다음 명령을 실행합니다(`%LOCALAPPDATA%\agy\bin`에 설치됨).

`Copy Text`(텍스트 복사)

```
irm https://antigravity.google/cli/install.ps1 | iex
```

`agy`이 없는 호스트에서 Antigravity 채팅을 열면 `Install`(설치)이 표시됩니다. 이 버튼은 해당 호스트의 터미널에서 같은 명령을 실행하며, 완료 후 `Check again`(다시 확인)을 선택합니다.

## [최신 상태 유지](/orca-docs-ko/docs/agents/antigravity/#keep-it-up-to-date) `Copy Anchor Link`(앵커 링크 복사)

Orca은 자체적으로 시작한 채팅과 터미널에서 `agy`의 백그라운드 업데이트를 끄므로, 채팅 도중 `agy`이 스스로 교체되지 않습니다. 새 `agy` 버전이 출시되었거나 현재 설치 버전이 채팅에 필요한 버전보다 오래되면 Orca는 채팅, `Settings → Agents`(설정 → 에이전트), `Settings → AI Provider Accounts → Antigravity`(설정 → AI 제공자 계정 → 해당 제공자)에 `Update`(업데이트)를 표시합니다. 이 버튼은 `agy update`을 실행합니다. 사용자가 직접 `agy update`을 실행할 수도 있습니다.

Windows(PowerShell)에서는 다음과 같이 확인합니다.

`Copy Text`(텍스트 복사)

```
Get-Command agy -All | Select-Object CommandType, Source, Definition
agy --version
```

macOS, Linux 또는 WSL 배포판 내부에서는 다음과 같이 확인합니다.

`Copy Text`(텍스트 복사)

```
command -v agy
agy --version
```

PowerShell 별칭이나 함수는 Orca이 실행할 수 있는 실행 파일이 아닙니다. 실제 CLI 실행 파일의 경로를 사용합니다.

프로젝트 디렉터리에서 `agy`을 실행하고 Google 로그인을 완료한 뒤 짧은 프롬프트를 보냅니다. 바이너리를 찾거나 `agy models`으로 모델을 나열할 수 있다는 사실만으로는 계정이 응답을 생성할 수 있음을 확인할 수 없습니다.

## [Orca에서 찾기](/orca-docs-ko/docs/agents/antigravity/#find-it-in-orca) `Copy Anchor Link`(앵커 링크 복사)

`Settings → Agents`(설정 → 에이전트)를 열고 `Refresh`(새로 고침)를 클릭합니다. 설치된 에이전트를 다시 검색할 뿐 CLI를 설치하거나 로그인하지는 않습니다.

`agy`이 Orca의 검색 위치가 아닌 곳에 설치되어 있다면 `Antigravity` 행을 펼치고 `Command`(명령)에 실행 파일의 전체 경로를 입력합니다.

`Copy Text`(텍스트 복사)

```
/opt/agent-tools/agy
```

Windows에서 공백이 없는 경로는 따옴표가 필요하지 않습니다(`C:\Tools\agy.exe`). 공백이 있는 경로에는 따옴표를 사용합니다. Orca의 기본 Windows 터미널 셸인 PowerShell에서는 따옴표로 묶은 경로 앞에 `&` 호출 연산자도 필요하지만 Command Prompt에서는 필요하지 않습니다.

`Copy Text`(텍스트 복사)

```
& "C:\Agent Tools\agy.exe"
```

실행 플래그는 `Command`(명령)에 넣지 않습니다. 이 필드는 Enter를 누르거나 포커스를 옮기면 저장되며 `Reset`(재설정)은 `agy`을 복원합니다. 호스트의 해당 경로에 실행 파일이 존재하면 Orca은 Antigravity을 설치된 것으로 표시합니다. `New Tab`(새 탭) 메뉴와 새 워크스페이스 에이전트 선택기에 나타나며 기본 에이전트로 지정할 수 있습니다. Orca이 찾을 수 없는 경로를 입력하면 Antigravity은 설치되지 않은 것으로 표시됩니다.

## [WSL 및 원격 호스트](/orca-docs-ko/docs/agents/antigravity/#wsl-and-remote-hosts) `Copy Anchor Link`(앵커 링크 복사)

워크스페이스를 실행하는 컴퓨터, 즉 WSL 배포판, [SSH 호스트](/orca-docs-ko/docs/ssh/), [원격 Orca 서버](/orca-docs-ko/docs/remote-servers/)에 `agy`을 설치하고 로그인합니다. 노트북에서 CLI가 작동한다고 해서 해당 호스트에서도 사용할 수 있는 것은 아닙니다.

Windows에서는 `Command`(명령) 값이 Windows와 WSL 워크스페이스에 공유됩니다. Windows 경로는 Linux 실행 파일을 가리키지 않으므로 WSL 워크스페이스는 이를 통해 `agy`을 찾지 못합니다. WSL 워크스페이스가 자체 `PATH`에서 `agy`을 찾아도 여전히 Windows 경로를 실행합니다. 양쪽에서 Antigravity을 실행한다면 `Command`(명령)를 설정하는 대신 Windows 설치 경로를 `PATH`에 추가합니다. SSH 호스트 또는 원격 Orca 서버에서는 `Command`(명령)를 편집하기 전에 `Settings`(설정) 호스트 메뉴에서 해당 호스트를 선택합니다. 값은 해당 호스트에 저장되고 그곳에서 확인됩니다.

## [WSL의 API 키 인증](/orca-docs-ko/docs/agents/antigravity/#api-key-authentication-in-wsl) `Copy Anchor Link`(앵커 링크 복사)

Google 로그인은 `agy`의 일반적인 인증 방식이며 API 키가 필요하지 않습니다. 의도적으로 Gemini API 키를 대신 사용하는 경우 `agy`을 실행하는 컴퓨터에 두 가지가 필요합니다.

1.  `GEMINI_API_KEY` 환경 변수

2.  `~/.gemini/antigravity-cli/settings.json`에서 선택한 API 키 제공자. 다음 내용을 기존 JSON에 병합하고 다른 설정은 유지합니다.

    `Copy Text`(텍스트 복사)

    ```
    {
      "modelProvider": "gemini"
    }
    ```

    이 설정이 없으면 키가 있어도 `agy`이 계속 Google 로그인을 요청할 수 있습니다.

WSL에서는 두 항목 모두 **배포판 안의 Linux 사용자**에 속합니다. Windows 환경 변수는 자동으로 Linux 환경 변수가 되지 않으며, Windows 변수를 변경해도 이미 실행 중인 Orca 인스턴스나 터미널은 업데이트되지 않습니다.

가장 간단한 설정은 배포판의 셸 시작 파일(예: `~/.bashrc`)에서 키를 내보낸 뒤 해당 워크스페이스에서 새 Orca 터미널을 여는 것입니다. Windows 환경 변수로 보관한 키를 대신 전달하려면 PowerShell에서 다음 명령을 실행합니다. 시스템 변수에는 `'User'` 대신 `'Machine'`을 사용합니다. 기존 `WSLENV` 항목은 유지됩니다.

`Copy Text`(텍스트 복사)

```
$env:GEMINI_API_KEY = [Environment]::GetEnvironmentVariable('GEMINI_API_KEY', 'User')
$entries = @($env:WSLENV -split ':' | Where-Object { $_ -and ($_ -split '/')[0] -ne 'GEMINI_API_KEY' })
$env:WSLENV = ($entries + 'GEMINI_API_KEY/u') -join ':'
```

이 할당은 현재 PowerShell 프로세스와 여기서 시작하는 프로그램에만 영향을 줍니다. 키가 WSL에 전달되도록 Orca을 종료하고 이 PowerShell 창에서 다시 시작합니다. 키를 `Command`(명령) 또는 `Arguments`(인수) 필드에 넣지 않습니다.

배포판 안에서 키 값을 출력하지 않고 전달 여부를 확인한 다음 짧은 응답을 요청합니다.

`Copy Text`(텍스트 복사)

```
if [ -n "${GEMINI_API_KEY:-}" ]; then echo 'API key present'; else echo 'API key missing'; fi
agy --print 'Reply exactly AGY_AUTH_OK. Do not use tools.' --output-format json --print-timeout 30s
```

키가 있다는 사실은 전달되었음만 증명합니다. 응답이 성공해야 `agy`이 인증하고 결과를 생성할 수 있음이 확인됩니다.

## [문제 해결](/orca-docs-ko/docs/agents/antigravity/#troubleshooting) `Copy Anchor Link`(앵커 링크 복사)

| 증상 | 다음 확인 항목 |
| --- | --- |
| Antigravity 데스크톱 앱은 열리지만 Orca에 에이전트가 표시되지 않음 | `agy --version`이 작동하는지 확인합니다. Orca에는 CLI 실행 파일이 필요합니다. |
| 새 터미널에서 `agy`은 작동하지만 Orca에 표시되지 않음 | `Settings → Agents`(설정 → 에이전트)에서 `Refresh`(새로 고침)를 클릭하거나 `Command`(명령)에 실행 파일의 전체 경로를 입력합니다. |
| 공백이 있는 사용자 지정 경로를 찾지 못함 | 경로를 따옴표로 묶고 PowerShell에서는 앞에 `&`을 붙입니다. 셸 별칭이 아닌 실행 파일을 가리키고 플래그는 `Command`(명령)에 넣지 않습니다. |
| Windows 워크스페이스에서는 작동하지만 WSL에 없음 | 배포판 안에 `agy`을 설치하고 위의 `Command`(명령) Windows 경로 관련 설명을 확인합니다. |
| 요청이 401 또는 `UNAUTHENTICATED`을 반환함 | 같은 호스트에서 Orca 밖의 `agy`을 실행하여 Google 로그인을 완료하거나 위의 API 키 인증을 설정합니다. |
| 모델 이름이 거부됨 | 호스트에서 `agy models`을 실행하고 목록에 있는 모델을 선택합니다. |

설정 문제를 신고할 때는 Orca 버전, 워크스페이스를 실행하는 호스트, `agy --version`, 오류 텍스트를 포함합니다. 먼저 계정 식별자, 키, 비공개 경로를 제거합니다.
