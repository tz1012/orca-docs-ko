---
title: "디자인 모드의 UI 버그 수정"
sourceUrl: https://orca.dev/docs/recipes/design-mode-fix
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca의 내장 브라우저에서 문제가 있는 UI 요소에 주석을 달고, 에이전트에 구조화된 피드백을 전달한 후 핫 리로드된 수정 사항을 확인하는 단계별 레시피입니다.

Orca의 내장 브라우저에서 문제가 있는 UI 요소에 주석을 달고, 해당 요소의 선택기와 선택적인 DOM/CSS 세부 정보를 작업 공간의 에이전트에 전달한 다음 Orca에서 계속 핫 리로드된 수정 사항을 확인합니다.

## [단계](/orca-docs-ko/docs/recipes/design-mode-fix/#steps)`Copy Anchor Link`(앵커 링크 복사)

1.  작업 트리의 브라우저 창을 열고 UI 버그가 있는 페이지로 이동합니다.
2.  브라우저 도구 모음의 **`Annotate, grab or draw`(주석 달기, 요소 가져오기 또는 그리기)**를 클릭하여 [`Design Mode`(디자인 모드)](/orca-docs-ko/docs/browser/design-mode/)로 들어갑니다.
3.  문제가 있는 요소를 클릭하고 수정할 내용을 메모로 추가합니다. 예를 들어 *"이 패딩이 너무 좁습니다. 위쪽 카드와 같은 간격으로 늘려 주세요."* (시각적인 표시도 추가하려면 메모에 이미지를 붙여 넣거나 **`Draw on screenshot`(스크린샷에 그리기)**를 사용합니다.)
4.  주석 트레이 또는 배너에서 **`Send`(보내기)**를 엽니다. 기본적으로 Orca는 페이지 URL, 요소 레이블, 선택기, 소스 파일(사용 가능한 경우), 텍스트 일부 및 메모를 전송합니다. 전체 HTML, DOM 경로, 계산된 CSS 스타일도 포함하려면 **`Include page details`(페이지 세부 정보 포함)**를 **`Send`(보내기)** 메뉴에서 선택합니다.
5.  대상 에이전트(채팅 또는 터미널)를 선택하거나 **`Send`(보내기)** 메뉴에서 새 에이전트를 시작합니다.
6.  전송을 확인합니다. Orca가 프롬프트를 전달하면 전송된 주석이 페이지에서 사라집니다.
7.  에이전트가 소스를 편집하도록 하고 개발 서버가 브라우저 창을 핫 리로드할 때까지 기다립니다.
8.  업데이트된 요소를 검사하여 수정 사항을 확인하고, `Esc`를 누르거나 **`Done`(완료)**을 클릭하여 디자인 모드를 종료한 다음 [커밋하고 푸시](/orca-docs-ko/docs/review/commit-push/)합니다.

## [빠른 이유](/orca-docs-ko/docs/recipes/design-mode-fix/#why-its-fast)`Copy Anchor Link`(앵커 링크 복사)

DOM을 직접 찾아보거나 선택기를 복사할 필요가 없습니다. 에이전트는 정확한 선택기, 소스 파일(개발 소스 맵이 사용 가능한 경우), 그리고 **`Include page details`(페이지 세부 정보 포함)**가 선택되어 있으면 요소의 HTML 일부, DOM 경로, 계산된 CSS까지 하나의 구조화된 프롬프트로 받습니다.

## [다음 단계](/orca-docs-ko/docs/recipes/design-mode-fix/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [`Design Mode`(디자인 모드)](/orca-docs-ko/docs/browser/design-mode/) — 여러 페이지 주석을 일괄 처리하고 요소를 가져오거나 스크린샷에 그립니다.
-   [작업 트리별 브라우저](/orca-docs-ko/docs/browser/overview/) — 뷰포트 에뮬레이션, 개발자 도구, 격리된 브라우저 프로필을 사용합니다.
