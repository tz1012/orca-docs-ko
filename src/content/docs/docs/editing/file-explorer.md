---
title: "파일 탐색기 및 외부 드래그-드롭"
sourceUrl: https://orca.dev/docs/editing/file-explorer
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

실시간 파일 추적, git 상태 색상, 드래그 앤 드롭 업로드, 빠른 폴더 검색을 사용해 로컬·SSH·희소 체크아웃 워크트리를 탐색합니다.

파일 탐색기는 각 워크스페이스의 오른쪽 패널에 있는 `Files`(파일) 아래에 있습니다. 디스크의 파일을 실시간으로 추적하므로 생성, 이름 변경, 삭제, 이동이 모두 파일 시스템 작업에 연결되고 에이전트 같은 외부 프로그램의 변경 사항도 즉시 표시됩니다. 디렉터리 목록은 디렉터리를 먼저, 파일을 그다음에 정렬하며 **자연스러운 숫자 인식 이름 순서**를 사용합니다. 따라서 사전식 `100`, `99` 순서가 아니라 `9`, `99`, `100` 순서로 표시됩니다. SSH, 원격 런타임, Source Control 트리 노드, 폴더 선택기, 모바일 파일 트리에도 같은 정렬이 적용됩니다.

`Explorer`(탐색기)는 자식 폴더가 하나뿐인 연속 폴더를 한 행으로 합칩니다. 탐색기 도구 모음에서 컴팩트 폴더 표시를 전환합니다.

업데이트된 SSH 및 페어링 서버에서는 큰 원격 폴더를 스크롤할 때 항목을 더 불러옵니다. 큰 폴더가 완전히 로드되지 않으면 호스트 서버를 업데이트합니다.

작업 트리가 Git **`sparse checkout`(스파스 체크아웃)**을 사용하면 탐색기는 체크아웃 디렉터리로 트리 범위를 제한합니다. 따라서 전체 저장소 대신 실제로 작업하는 폴더부터 볼 수 있습니다.

## [외부 드래그 앤 드롭](/orca-docs-ko/docs/editing/file-explorer/#external-drag-drop) `Copy Anchor Link`(앵커 링크 복사)

드롭한 항목은 활성 작업 공간이 아니라 파일 트리, 프로젝트 사이드바, 편집기, 탭 표시줄 또는 커서 아래의 특정 터미널 창처럼 정확히 가리킨 위치에 놓입니다.

-   Finder/Explorer에서 파일 트리로 파일을 놓아 복사합니다.
-   이미지를 Markdown 편집기에 놓아 커서 위치에 삽입합니다.
-   에이전트 터미널에 파일을 놓아 프롬프트에 경로를 붙여 넣습니다.
-   [SSH 워크트리](/orca-docs-ko/docs/ssh/)에서도 드래그 앤 드롭이 작동합니다. Orca은 드롭 작업을 완료하기 전에 파일을 원격 호스트에 업로드하므로 에이전트는 실제 디스크 경로로 파일을 확인합니다.

## [Git 상태](/orca-docs-ko/docs/editing/file-explorer/#git-status) `Copy Anchor Link`(앵커 링크 복사)

파일은 추적되지 않음, 수정됨, 스테이징됨, 무시됨과 같은 Git 상태에 따라 색상이 지정됩니다. 마우스 오른쪽 버튼을 클릭하면 변경 취소, 스테이징, 이름 변경, **`Copy Path`(경로 복사)** 및 **`Copy Relative Path`(상대 경로 복사)** 같은 일반 작업을 사용할 수 있습니다(기본값은 `Cmd+Option+Shift+C` / `Ctrl+Alt+Shift+C`이며 다시 매핑할 수 있습니다).

단일 파일을 마우스 오른쪽 버튼으로 클릭하고 `Copy`(복사)를 선택하여 파일 자체를 OS 클립보드에 배치합니다. SSH 작업 트리의 경우 Orca은 먼저 원격 파일을 로컬로 준비한 다음 해당 준비된 파일 참조를 클립보드에 씁니다. 원격 폴더는 제외됩니다.

## [`Download`(다운로드): SSH/원격](/orca-docs-ko/docs/editing/file-explorer/#download-ssh--remote) `Copy Anchor Link`(앵커 링크 복사)

데스크톱 앱에서 원격 파일을 마우스 오른쪽 버튼으로 클릭한 후 **`Download`(다운로드)**를 선택하거나, 연결이 재귀 전송을 지원하는 경우 원격 폴더에서 **`Download Folder`(폴더 다운로드)**를 선택합니다. Orca가 네이티브 save/folder 대화 상자를 엽니다. 웹 클라이언트에서는 사용할 수 없으며 로컬 작업 트리에는 이 작업이 표시되지 않습니다.

## [`Reveal in Finder / File Explorer`(Finder/File Explorer에서 표시)](/orca-docs-ko/docs/editing/file-explorer/#reveal-in-finder--file-explorer) `Copy Anchor Link`(앵커 링크 복사)

탐색기의 파일, `Source Control`(소스 제어)의 변경된 파일 또는 터미널의 파일 경로 링크를 마우스 오른쪽 버튼으로 클릭하고 **`Reveal in Finder`(Finder에서 보기)**(macOS) 또는 **`Reveal in File Explorer`(파일 탐색기에서 보기)**(Windows)를 선택하면 운영 체제의 파일 관리자에서 해당 위치를 엽니다.

## [폴더 검색](/orca-docs-ko/docs/editing/file-explorer/#search-a-folder) `Copy Anchor Link`(앵커 링크 복사)

**`Files`(파일)**에서 검색 아이콘을 클릭하거나 탐색기에 입력을 시작하여 일치하는 파일 이름을 찾습니다. 오른쪽 패널 어디에서든 macOS에서는 `Cmd-F`, Windows 및 Linux에서는 `Ctrl-F`을 눌러 파일 검색을 엽니다. 파일 내용을 검색하려면 **`Search text for "…"`(텍스트 검색)**을 선택하거나 macOS에서 `Cmd-Enter`, Windows 및 Linux에서 `Ctrl-Enter`을 누릅니다. 검색 중에도 파일 트리는 계속 업데이트됩니다.

폴더를 마우스 오른쪽 버튼으로 클릭하고 `Find in Folder`(폴더에서 찾기)를 선택하면 해당 폴더로 범위가 지정된 검색이 열립니다. 파일 탐색기에서 폴더를 선택한 다음 macOS에서는 `Cmd-Shift-F`, Windows와 Linux에서는 `Ctrl-Shift-F`를 눌러도 됩니다.

매우 큰 워크스페이스가 목록 한도에 도달해도 탐색기의 이름 필터는 전체 로컬 파일 목록을 검색하므로 최초 목록에 없던 파일도 일치 항목으로 찾을 수 있습니다. 입력하는 동안 일치 검색에는 짧은 디바운스가 적용되며, 작은 워크스페이스에서는 즉시 필터링하는 동작이 유지됩니다.

`Find in Files`(파일에서 찾기)는 전후방 탐색과 역참조를 포함한 정규 표현식을 지원합니다.

## [다음 단계](/orca-docs-ko/docs/editing/file-explorer/#next-steps) `Copy Anchor Link`(앵커 링크 복사)

-   [Monaco 편집기 및 자동 저장](/orca-docs-ko/docs/editing/monaco/) — 필요한 일치 항목을 찾은 뒤 파일을 편집합니다.
-   [Diff 뷰어](/orca-docs-ko/docs/review/diff-viewer/) — 에이전트나 편집기가 만든 변경 사항을 검토합니다.
