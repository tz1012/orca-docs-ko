---
title: "Orca에서 커밋 및 푸시"
sourceUrl: https://orca.dev/docs/review/commit-push
checkedAt: "2026-12-31T01:04:59.473Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca에서 파일을 스테이징하고 커밋하며, lease를 적용한 강제 푸시를 수행하고, AI 작업 레시피로 커밋 및 PR 정보를 생성합니다. Git Graph를 살펴보고 충돌도 해결할 수 있습니다.

Orca을 벗어나지 않고도 커밋하고 푸시한 뒤 코드 리뷰를 열 수 있습니다. 커밋 패널은 diff 뷰어 옆에 있으며 검토, 스테이징, 커밋, 푸시로 이어지는 일반적인 흐름에 맞게 설계됐습니다.

## [`Commit`(커밋)](/orca-docs-ko/docs/review/commit-push/#commit)`Copy Anchor Link`(앵커 링크 복사)

1.  `Source Control`(소스 제어) 패널에서 변경된 파일을 스테이징합니다.
2.  아래쪽 패널에 커밋 메시지를 작성하거나, 스테이징된 변경 사항을 바탕으로 Orca이 초안을 만들게 하려면 **`Generate with AI`(AI로 생성)**를 사용합니다.
3.  `Source Control`(소스 제어)에 포커스가 있고 기본 작업이 Commit일 때 **`Commit`(커밋)**을 실행합니다(macOS에서는 `Cmd-Enter`, Windows/Linux에서는 `Ctrl-Enter`).

저장소의 사전 커밋 후크는 평소와 같이 실행됩니다. 후크가 실패하면 Orca이 출력을 인라인으로 표시합니다.

커밋이 실패하면 실패 세부 정보에서 `Fix with AI`(AI로 수정)를 사용하여 후크 출력, 커밋 시도 메시지 및 준비된 파일 목록을 통해 활성 작업 트리에서 기본 에이전트를 시작합니다. 에이전트는 복구 메시지만 받습니다. 후크 우회, 커밋, 푸시 또는 검토 열기는 요청되지 않습니다.

## [`Push`(푸시)](/orca-docs-ko/docs/review/commit-push/#push)`Copy Anchor Link`(앵커 링크 복사)

`Push`(푸시)는 작업 트리의 분기를 `origin`로 푸시하여 처음으로 업스트림을 설정합니다. 분기가 뒤에 있으면 Orca는 자동으로 강제 푸시하지 않습니다.

기록(리베이스, 수정, 스쿼시)을 다시 작성했고 원격에 로컬 커밋의 이전 복사본만 있는 경우 소스 제어 패널에는 `Force push with lease`(임대를 통한 강제 푸시)가 명시적이고 별도의 작업으로 표시되며 일반 푸시에 대한 폴백은 절대 표시되지 않습니다. 레이블에는 대체되는 커밋 수와 업스트림 브랜치 이름이 표시되므로 무엇이 변경될지 정확히 알 수 있습니다. 강제 푸시는 `--force-with-lease`을 사용하므로 원격의 오래된 로컬 보기는 다른 사람의 커밋을 방해하는 대신 푸시를 중단합니다.

## [호스팅된 리뷰 열기](/orca-docs-ko/docs/review/commit-push/#open-a-hosted-review)`Copy Anchor Link`(앵커 링크 복사)

브랜치를 푸시한 뒤 `Source Control`(소스 제어) 패널의 호스팅 검토 작업을 사용하여 풀 리퀘스트 또는 병합 요청을 만듭니다. 제출하기 전에 기준 브랜치, 제목, 설명, 초안 상태를 확인합니다. Bitbucket Cloud에서는 같은 작성기에서 풀 리퀘스트를 만들 수 있습니다. 초안 PR을 지원하지 않으므로 `Draft`(초안)는 숨겨집니다. GitHub의 경우 선택한 기준 브랜치에 열린 PR이 이미 있으면 **`Stack this PR above #N`(이 PR을 #N 위에 스택)**을 사용할 수 있습니다. [스택형 풀 리퀘스트](/orca-docs-ko/docs/review/github/#stacked-pull-requests)를 참조합니다.

이미 푸시된 브랜치에서 **`Create PR`(PR 만들기)**을 실행하면 자리 표시자 제목과 빈 본문을 보내는 대신, 구성된 생성 에이전트가 제출 전에 제목과 설명의 초안을 작성합니다. 에이전트가 다른 초안 상태를 반환하더라도 사용자가 선택한 `Draft`(초안) 설정은 유지됩니다.

Orca가 `Create PR`(PR 만들기) 흐름의 일부로 후속 커밋을 실행해야 하고 해당 커밋이 실패하는 경우(후크가 거부하거나 작업 트리가 커밋할 수 없는 상태인 경우), 컨텍스트 없이 패널로 돌아가는 대신 대화 상자에 후크 출력과 다음 단계 버튼이 포함된 자세한 실패 요약이 표시됩니다. 요약에서 **`Fix with AI`(AI로 수정)**를 사용해 실패를 에이전트에 전달하거나 직접 해결한 후 다시 실행합니다.

Orca가 브랜치 diff와 커밋을 바탕으로 제목, 설명 및 초안 상태를 작성하게 하려면 리뷰 생성 대화 상자에서 **`Generate pull request details with AI`(AI로 풀 리퀘스트 세부 정보 생성)**를 사용합니다. 생성된 문구는 짧고 이해하기 쉬운 problem/solution 섹션과 연결된 이슈 안내를 목표로 하며, 이 안내는 `Fixes`와 `Refs` 중 GitHub 이슈에 맞는 표현을 제시합니다. Orca는 선택한 기준 브랜치를 유지하고 빈 설명을 거부하며, 빈 본문을 게시하는 대신 다시 시도할 수 있도록 명확한 오류를 표시합니다. 리뷰를 생성하기 전에 필드를 확인합니다. Source Control AI는 OMP를 통해 이러한 생성 작업을 실행할 수 있으며, 이는 OMP가 선택된 작업 에이전트인 경우입니다.

## [저장소별 AI 액션 레시피](/orca-docs-ko/docs/review/commit-push/#per-repo-ai-action-recipes)`Copy Anchor Link`(앵커 링크 복사)

**`Generate with AI`(AI로 생성)**, **`Generate pull request details with AI`(AI로 풀 리퀘스트 정보 생성)**, **`Fix with AI`(AI로 수정)**, **`Resolve with AI`(AI로 해결)**는 모두 `Source Control`(소스 제어)의 AI 작업입니다. 각 작업은 실행할 에이전트, CLI 인수, Orca이 해당 작업을 시작할 때 사용하는 프롬프트 템플릿을 정하는 **작업 레시피**를 기반으로 합니다. [`Settings → Git & review`(설정 → Git 및 검토)](/orca-docs-ko/docs/settings/)의 **`Action recipes`(작업 레시피)**에서 전역 기본값 또는 현재 저장소 범위로 편집합니다. 커밋 메시지, 풀 리퀘스트 정보, 브랜치 이름, 채팅 이름에 사용할 에이전트와 **`Model`(모델)**, **`Effort`(작업량)**를 작업 카드에서 선택하고 저장합니다. 별도 모델을 지정하지 않은 다른 텍스트 작업에는 커밋 메시지 모델이 기본값으로 사용됩니다. 기존 Arguments도 계속 작동하며, 선택기가 인식된 모델 또는 effort 플래그를 대체하면 Orca는 저장할 때 해당 플래그를 제거합니다.

템플릿에는 커밋 메시지용 `{basePrompt}`, `{branch}`, `{stagedFiles}`, `{stagedPatch}`, **`{linkedIssue}`** 같은 변수를 포함할 수 있습니다. PR 세부 정보에서는 `{baseBranch}`, `{currentTitle}`, `{currentBody}`, `{commitSummary}`, `{changedFiles}`, `{patch}`도 지원합니다.

`{linkedIssue}`은 작업 공간에 연결된 **GitHub 이슈 번호**로 확장되며, 연결된 이슈가 없으면 비어 있습니다(순수 Linear/GitLab 작업 공간 포함). 지시형 문구를 사용하는 것이 좋습니다. 이슈가 연결되지 않으면 단독 `Fixes #{linkedIssue}`가 `Fixes #`가 됩니다.

저장소에 특정 작업의 자체 레시피가 있으면 전역 기본값을 저장해도 해당 레시피는 변경되지 않습니다. 설정 창에는 어떤 저장소가 달라졌고 무엇(에이전트, CLI 인수 또는 명령 템플릿)을 재정의하는지 나열하는 **`Repository overrides`(저장소 재정의)** 메모가 표시되며, **`Review`(검토)** 링크를 사용하면 해당 저장소의 설정으로 이동하여 재정의를 업데이트하거나 제거할 수 있습니다.

## [`Amend`(수정)](/orca-docs-ko/docs/review/commit-push/#amend)`Copy Anchor Link`(앵커 링크 복사)

수정은 명시적입니다. `Commit → Amend`(커밋 → 수정). Orca은 확인하지 않는 한 이미 푸시된 커밋을 수정하지 않습니다.

## [`Source Control`(소스 제어) 패널](/orca-docs-ko/docs/review/commit-push/#source-control-panel)`Copy Anchor Link`(앵커 링크 복사)

사이드바의 **`Source Control`(소스 제어)** 패널에서는 현재 보기를 벗어나지 않고도 파일을 스테이징하거나 변경 사항을 버리고, 커밋 메시지를 작성하며, **`Commit`(커밋)**, **`Push`(푸시)**, **`Pull`(풀)** 또는 **`Sync`(동기화)**를 원클릭 작업으로 실행할 수 있습니다. 경로에 ASCII가 아닌 문자가 포함되어 있어도 UTF-8로 표시됩니다. 호스트가 전체 경로 집합을 확인하므로 변경된 파일 목록의 표시 개수가 제한되어 있어도 **`Stage all`(모두 스테이징)**은 모든 변경 사항을 스테이징합니다.

상단의 브랜치 컨텍스트 행에는 현재 브랜치(또는 분리된 HEAD)가 비교 기준(`branch → base`) 위에 쌓여 표시되므로 **`Create PR`(PR 만들기)** 및 원격 작업을 사용할 때도 현재 브랜치를 항상 확인할 수 있습니다. 브랜치에 사용할 수 있는 병합 기준점이 있으면 간결한 칩에 해당 분기점 대비 추가·삭제된 전체 줄 수가 표시됩니다. 이는 staged/unstaged 영역의 합계가 아니라 하나의 범위 차이입니다. 호스트에서 구분 정보를 제공하면 칩에 마우스를 올려 **`Code breakdown`(코드 분석)**을 확인할 수 있습니다. **`Source`(소스)**, **`Tests`(테스트)** 및 0이 아닐 때만 표시되는 **`Generated`(생성됨)**으로 나뉘며, 콘텐츠 분석이 아니라 경로 휴리스틱만 사용합니다. 긴 브랜치 이름은 칩을 가리지 않도록 잘립니다.

`Committed`(커밋됨)는 선택한 기준 브랜치와의 공통 조상 이후 변경 사항을 표시합니다. 기준 브랜치에만 적용된 변경 사항은 제외됩니다. 추적되지 않은 파일이 공통 조상에서 삭제되거나 이름이 바뀐 파일과 겹치면 정확한 합계를 다시 계산할 수 있을 때까지 줄 합계 칩에서 이전 숫자를 지웁니다. 해당 파일을 스테이징하면 정확한 합계가 복원됩니다.

`Source Control`(소스 제어)에서 브랜치 이름을 클릭하면 현재 위치에서 브랜치를 전환하거나 새로 만들 수 있습니다. 폴더 작업 공간에도 `Source Control`(소스 제어)이 있으며, 연결된 저장소마다 카드가 하나씩 표시됩니다.

변경된 파일 헤더 또는 **`More`(더 보기)** 메뉴에서 **`Graph`(그래프)**를 열어 로컬·원격 브랜치, 태그, 커밋, 변경된 파일을 살펴봅니다. 커밋을 체크아웃하거나 체리픽하거나 되돌릴 수도 있습니다.

변경된 파일 헤더의 버튼으로 **`View as tree`(트리로 보기)**와 **`View as list`(목록으로 보기)** 사이를 전환합니다. 변경된 파일을 마우스 오른쪽 버튼으로 클릭하면 **`Copy Path`(경로 복사)** 또는 작업 트리 루트를 기준으로 하는 **`Copy Relative Path`(상대 경로 복사)**를 사용할 수 있습니다.

패널 하단의 기본 버튼은 현재 상태에 따라 바뀌므로 다음 작업을 한 번의 클릭으로 실행할 수 있습니다. 스테이징되지 않은 변경 사항이 있으면 **`Stage Files`(파일 스테이징)**, 그다음에는 **`Commit`(커밋)**이 표시되며, 이후에는 브랜치와 업스트림의 관계에 따라 **`Push`(푸시)** / **`Pull`(풀)** / **`Sync`(동기화)**가 표시됩니다.

병합, 리베이스, 체리픽 또는 되돌리기가 충돌로 중단되면 브랜치 행에 현재 작업과 다음으로 사용할 수 있는 동작이 표시됩니다. AI 작업이 활성화돼 있으면 **`Resolve with AI`(AI로 해결)**(**`Resolve`(해결)**)로 충돌을 에이전트에 맡기거나 **`Review conflicts`(충돌 검토)**로 직접 확인합니다. 준비가 끝나면 **`Continue`(계속)**을 사용합니다. 단계가 실패한 경우 행에 **`Retry`(재시도)**가 표시될 수 있습니다. 더 이상 필요 없는 진행 중 작업을 중지하려면 **`⋯`(더 보기)** 메뉴를 열고 **`Abort`(중단)**(**`Abort merge`(병합 중단)** / **`Abort rebase`(리베이스 중단)**)를 선택한 뒤 한 번 더 선택해 확인합니다.

## [다음 단계](/orca-docs-ko/docs/review/commit-push/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

- [호스팅된 리뷰, 문제 및 작업](/orca-docs-ko/docs/review/github/) — 리뷰를 소유한 공급자를 연결합니다.
- [AI Diff에 주석 달기](/orca-docs-ko/docs/review/annotate-ai-diff/) — 커밋하기 전에 라인 메모를 남겨주세요.
