---
title: "디자인 모드"
sourceUrl: https://orca.dev/docs/browser/design-mode
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca의 내장 브라우저에서 모든 요소에 주석을 달고 셀렉터, 소스 위치, 선택적으로 DOM과 계산된 CSS 및 메모를 코딩 에이전트에 전송합니다.

Design Mode는 Orca 브라우저를 화면 요소에서 코드로 이어지는 도구로 바꿉니다. 렌더링된 페이지의 UI 요소에 주석을 달고 선택적으로 페이지 세부 정보(HTML, DOM 경로, 계산된 스타일)를 첨부하여 워크스페이스의 에이전트에 피드백을 바로 전송합니다.

![Design Mode: 페이지 요소에 주석을 달고 에이전트에 구조화된 피드백 전송](/orca-docs-ko/assets/mirror/36dcb51e0890d3cb943cac69aa607cb85e131537f862a8e5530c44dd1776e7af.jpg)

Design Mode: 페이지 요소에 주석을 달고 에이전트에 구조화된 피드백 전송

## [켜기](/orca-docs-ko/docs/browser/design-mode/#turn-it-on) `Copy Anchor Link`(앵커 링크 복사)

브라우저 도구 모음에서 **`Annotate, grab or draw`(주석 달기, 요소 가져오기 또는 그리기)**를 클릭합니다. 화살표 메뉴에는 **`Grab page element`(페이지 요소 가져오기)**와 **`Draw on screenshot`(스크린샷에 그리기)**도 있습니다. 플로팅 팔레트는 이 기기에서 렌더링되거나 서버에서 스트리밍되는 원격 브라우저 페이지에서도 작동합니다. `A`, `G` 또는 `D`으로 도구를 전환하고 **`Done`(완료)**을 선택하거나 `Esc`을 눌러 종료합니다. 커서가 요소 선택기로 바뀌고 마우스를 올리면 해당 요소가 강조 표시됩니다. **`Annotate page element`(페이지 요소에 주석 달기)** 동작은 [`Settings → Keyboard shortcuts`(설정 → 단축키)](/orca-docs-ko/docs/settings/#shortcuts)에서 변경할 수 있는 단축키로도 제공됩니다.

## [주석을 달아 에이전트에 전송하기](/orca-docs-ko/docs/browser/design-mode/#annotate-and-send-to-an-agent)`Copy Anchor Link`(앵커 링크 복사)

1.  페이지의 요소를 클릭하고 무엇을 변경할지 설명하는 메모를 추가합니다(메모에 이미지를 붙여넣거나 시각적 표시가 필요하면 **`Draw on screenshot`(스크린샷에 그리기)**을 사용할 수도 있습니다).
2.  주석 트레이에서 함께 전송하려는 추가 요소에도 같은 과정을 반복합니다.
3.  주석 트레이 또는 배너에서 **`Send`(전송)**를 엽니다.
4.  기본적으로 **`Send`(전송)**와 **`Copy`(복사)**는 각 메모의 간단한 요약을 전송합니다. 페이지 URL, 요소 레이블, 의도, CSS 셀렉터, 소스 파일(개발 소스 맵을 사용할 수 있는 경우), 텍스트 스니펫, 피드백 및 붙여넣은 이미지가 포함됩니다. 전체 DOM 경로, HTML 스니펫, 계산된 스타일, 경계 영역, CSS 클래스, React 컴포넌트 이름 및 주변 text/elements도 포함하려면 **`Include page details`(페이지 세부 정보 포함)**를 **`Send`(전송)** 메뉴에서 선택합니다. Orca는 해당 브라우저 창에 대해 이 선택을 기억합니다.
5.  기존 에이전트(채팅 또는 터미널)를 선택하거나 **`Send`(전송)** 메뉴에서 새 에이전트를 시작합니다.
6.  전송 결과를 확인합니다. 프롬프트가 전달되면 Orca이 전송한 주석을 제거합니다. 전송 중에 추가하거나 편집한 메모는 페이지에 남습니다.

## [페이지 주석 검토](/orca-docs-ko/docs/browser/design-mode/#review-page-annotations) `Copy Anchor Link`(앵커 링크 복사)

주석 트레이를 사용해 에이전트에 보내기 전에 메모를 검토하고 편집합니다. 메모에 마우스를 올리고 **`Edit`(편집)**을 선택해 해당 의견이나 의도를 인라인으로 수정합니다. 작업을 마치면 **`Save`(저장)** 또는 **`Cancel`(취소)**을 선택합니다.

전송하지 않은 텍스트 메모는 새로고침이나 재시작 후에 복원됩니다. 전송하지 않은 메모가 있는 탭을 닫으면 폐기하기 전에 확인합니다. 데스크톱 에이전트는 사용자 전송 전에 `orca browser tab annotations`을 통해 해당 메모를 읽을 수 있습니다.

## [결과 활용](/orca-docs-ko/docs/browser/design-mode/#use-the-result) `Copy Anchor Link`(앵커 링크 복사)

에이전트가 소스를 편집하면 개발 서버가 브라우저 창을 핫 리로드하며 업데이트된 요소를 검사해 검증할 수 있습니다. 단계별 안내는 [Design Mode로 UI 버그 수정](/orca-docs-ko/docs/recipes/design-mode-fix/)을 참조합니다.
