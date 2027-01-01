---
title: "Orca의 Cursor CLI"
sourceUrl: https://orca.dev/docs/agents/cursor-cli
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

자동 감지, 실시간 에이전트 상태 추적, `Chat UI`(채팅 UI) 모델 선택, 요금제 사용량 모니터링 기능을 활용해 Orca 작업 트리에서 Cursor CLI을 실행합니다.

Cursor CLI는 Cursor의 명령줄 에이전트입니다. Orca는 이를 [채팅 UI](/orca-docs-ko/docs/agents/native-chat/) 또는 터미널 탭에서 실행하며, 자동 검색, 실시간 상태 표시, 요금제 사용량 추적, 종료 시 한 번의 클릭으로 재시작을 지원합니다.

## [설정](/orca-docs-ko/docs/agents/cursor-cli/#setup)`Copy Anchor Link`(앵커 링크 복사)

1.  Cursor CLI를 설치합니다([Cursor 문서](https://cursor.com/cli) 참조).
2.  터미널에서 `cursor-agent login`을 실행하여 한 번 로그인합니다.
3.  `Settings → Agents`(설정 → 에이전트)를 연 뒤 Cursor가 아직 표시되지 않으면 `Refresh`(새로 고침)를 클릭합니다. 실행 파일이 `PATH`에 없는 경우 `Cursor` 행을 펼치고 `Command`(명령)에 전체 경로를 설정합니다.

## [실행](/orca-docs-ko/docs/agents/cursor-cli/#launching)`Copy Anchor Link`(앵커 링크 복사)

워크스페이스 실행기에서 **`Cursor`(에이전트)**를 선택하거나 터미널 탭 표시줄의 **`New tab`(새 탭)** 메뉴를 열고 **`Cursor`(에이전트)**를 선택하거나 검색합니다. Orca는 작업 트리 범위에서 에이전트를 시작하고 사이드바에서 작업 중, 대기 중, 완료 상태를 추적합니다. Cursor 행(**`Settings → Agents`(설정 → 에이전트)**)에서 **`Chat`(채팅)** 또는 **`CLI`(명령줄)**를 선택하여 새 세션의 기본 실행 화면을 정합니다.

## [모델 선택](/orca-docs-ko/docs/agents/cursor-cli/#model-selection)`Copy Anchor Link`(앵커 링크 복사)

터미널에서는 Cursor CLI 안에서 모델 선택을 구성합니다. [`Chat UI`(채팅 UI)](/orca-docs-ko/docs/agents/native-chat/)에서는 작성기에서 모델과 사용 가능한 추론 강도 및 `Fast`(빠른 실행) 옵션을 선택합니다. Cursor Chat은 기존 Cursor 로그인을 사용하며, 로그아웃 상태라면 **`Sign in`(로그인)**을 선택해 로그인 절차를 실행합니다.

Orca는 Cursor 요금제의 사용량도 기존 Cursor 로그인을 통해 가져와 상태 표시줄과 `Settings → AI Provider Accounts → Cursor`(설정 → AI 제공자 계정 → 해당 제공자)에 표시합니다. [사용량 및 속도 제한 추적](/orca-docs-ko/docs/agents/usage-tracking/)을 참조합니다.

## [다음 단계](/orca-docs-ko/docs/agents/cursor-cli/#next-steps) `Copy Anchor Link`(앵커 링크 복사)

-   [채팅 UI](/orca-docs-ko/docs/agents/native-chat/) — 구조화된 채팅, 인라인 시각 자료, 후속 메시지 대기열을 Cursor와 함께 사용합니다.
-   [사용량 및 속도 제한 추적](/orca-docs-ko/docs/agents/usage-tracking/) — 상태 표시줄에서 월간 요금제 사용량을 모니터링합니다.
