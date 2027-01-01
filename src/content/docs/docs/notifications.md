---
title: "알림 및 받은 편지함"
sourceUrl: https://orca.dev/docs/notifications
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca의 에이전트 완료 알림, macOS Dock 배지, 사용자 지정 사운드, 작업공간별 음소거, 컴퓨터별 필터, 호스트의 모바일 푸시 제어를 구성합니다.

Orca은 터미널만 실행하는 것이 아니라 에이전트도 실행하므로, 에이전트가 실제로 작업을 마친 경우와 단순히 일시 중지된 경우를 구분합니다. 알림은 이 신호를 사용합니다. 에이전트 세 개를 대기열에 넣고 자리를 비운 뒤 첫 번째 에이전트가 완료되면 돌아올 수 있습니다.

## [에이전트 완료 알림](/orca-docs-ko/docs/notifications/#agent-finished-pings)`Copy Anchor Link`(앵커 링크 복사)

에이전트가 작업 중에서 유휴 상태로 전환되면 Orca는 시스템 알림, 사운드 및 작업 트리의 칩으로 알립니다. 한 에이전트가 다른 에이전트 직후에 완료되더라도 완료 사운드가 누락되지 않고 계속 재생됩니다.

[구조화된 채팅](/orca-docs-ko/docs/agents/native-chat/)에서는 턴이 성공하면 시스템 알림이나 사운드 대신 해당 탭과 작업공간을 읽지 않음으로 표시합니다. 실패하거나 취소된 턴에는 읽지 않음 표시를 추가하지 않습니다.

## [계속 표시되는 벨](/orca-docs-ko/docs/notifications/#persistent-bell)`Copy Anchor Link`(앵커 링크 복사)

헤더 벨은 모든 작업 트리에서 읽지 않은 알림을 표시합니다. 알림을 클릭하면 일치하는 작업 트리 및 창으로 이동합니다.

macOS에서는 동일한 읽지 않은 항목 수가 Dock 아이콘의 배지에도 표시되므로 Orca를 전면으로 가져오지 않고 대기 중인 에이전트 알림을 확인할 수 있습니다. 작업공간에 방문하면 배지가 지워집니다. 숨겨진 프로젝트의 작업공간은 표시되는 폴더 아래에 나열된 경우에만 집계됩니다.

## [읽지 않음으로 표시](/orca-docs-ko/docs/notifications/#mark-unread)`Copy Anchor Link`(앵커 링크 복사)

읽지 않은 것으로 표시하려면 알림을 마우스 오른쪽 버튼으로 클릭하세요. 항목을 분류했지만 나중에 다시 확인하고 싶을 때 유용합니다.

## [알림 조정](/orca-docs-ko/docs/notifications/#tuning)`Copy Anchor Link`(앵커 링크 복사)

[`Settings → Notifications`(설정 → 알림)](/orca-docs-ko/docs/settings/)에서 시스템, 사운드, 칩 전용 등 특정 알림 카테고리를 끌 수 있습니다.

## [작업공간별 음소거](/orca-docs-ko/docs/notifications/#per-workspace-mute)`Copy Anchor Link`(앵커 링크 복사)

알림으로 인한 방해를 줄이려면 작업공간을 마우스 오른쪽 버튼으로 클릭해 알림을 음소거합니다. 음소거해도 작업공간에는 읽지 않음 점이 계속 표시됩니다.

## [컴퓨터별 설정](/orca-docs-ko/docs/notifications/#per-machine)`Copy Anchor Link`(앵커 링크 복사)

**`Settings → Notifications → Machines`(설정 → 알림 → 컴퓨터)**에서 이 컴퓨터, SSH 대상 및 페어링된 Orca 서버 중 이 컴퓨터에 알림을 표시할 수 있는 컴퓨터를 선택합니다. 페어링된 서버의 스위치는 해당 서버를 통해 접근하는 작업에도 적용됩니다. 음소거된 컴퓨터는 제외 목록으로 저장되므로 나중에 추가한 컴퓨터는 계속 알림을 보냅니다. 이 스위치는 이 컴퓨터의 데스크톱 알림에만 영향을 주며 휴대전화 푸시 알림은 변경되지 않습니다.

전화 푸시를 포함해 페어링된 서버 자체가 보내는 알림을 변경하려면 `Settings`(설정)의 호스트 선택기에서 해당 서버를 선택하고 **`Notifications`(알림)**를 엽니다. 전체 알림, 에이전트 완료, 에이전트 입력, 터미널 벨 스위치를 변경할 수 있습니다. 이러한 컨트롤이 없다면 이전 버전의 서버를 업데이트합니다. 서버 설정은 데스크톱의 컴퓨터별 스위치와 별개입니다.

## [사용자 지정 사운드](/orca-docs-ko/docs/notifications/#custom-sounds)`Copy Anchor Link`(앵커 링크 복사)

[`Settings → Notifications`(설정 → 알림)](/orca-docs-ko/docs/settings/)에서 카테고리별 데스크톱 알림 사운드를 선택합니다. 디스크의 오디오 파일을 지정하거나 Orca에 내장된 사운드 중에서 선택할 수 있습니다. 에이전트 완료 알림을 시스템 메일 및 Slack 알림과 쉽게 구분하고 싶을 때 유용합니다.

지원되는 형식: MP3, WAV, OGG, M4A, AAC, FLAC. 전달된 모든 데스크톱 알림에 하나의 파일이 적용됩니다.

사용자 정의 사운드를 사용하는 경우 동일한 설정 창에서 재생 볼륨을 설정하세요.

## [호스트의 모바일 푸시 비활성화](/orca-docs-ko/docs/notifications/#disable-mobile-push-from-a-host)`Copy Anchor Link`(앵커 링크 복사)

모바일 푸시를 보내는 각 데스크톱 또는 원격 런타임의 환경에서 `ORCA_MOBILE_PUSH_MODE`을 설정한 뒤 해당 호스트를 다시 시작합니다.

-   `full`(기본값): 기존 알림 제목, 본문, 탐색 식별자를 사용합니다.
-   `disabled`: 해당 호스트에서 알림이나 테스트를 보내지 않고 새 푸시 등록도 만들지 않습니다. 기존 등록 삭제와 대기 중인 정리 작업은 계속 실행됩니다. 이 설정 자체로 과거 gateway/provider 기록을 지우거나 실시간 인앱 이벤트를 비활성화하지는 않습니다.

인식되지 않는 비어 있지 않은 값을 설정해도 푸시 전송이 비활성화됩니다. 이는 중앙에서 강제하는 조직 정책이 아니라 호스트 구성입니다. 호스트 환경을 제어할 수 있는 사용자는 값을 변경할 수 있습니다. 이 설정은 로컬 데스크톱 알림이나 direct/Relay 애플리케이션 콘텐츠가 아니라 해당 호스트의 푸시 게이트웨이 트래픽에 적용됩니다. 푸시를 보내는 모든 호스트에 설정해야 하며 이전 Orca 버전은 이 기능을 지원하지 않습니다. 운영 체제의 알림 권한과 잠금 화면 미리보기 설정은 별도의 제어 항목입니다.

일반화된 콘텐츠만 보내는 모드는 없습니다. 푸시를 활성화하면 project/agent 텍스트와 식별자가 포함될 수 있습니다. 휴대전화의 잠금 화면 미리보기를 꺼도 해당 콘텐츠가 푸시 게이트웨이와 APNs/FCM에 도달하는 것은 막지 못합니다.
