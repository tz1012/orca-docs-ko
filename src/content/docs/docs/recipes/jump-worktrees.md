---
title: "10개의 작업 트리 사이를 이동합니다."
sourceUrl: https://orca.dev/docs/recipes/jump-worktrees
checkedAt: "2026-12-29T01:04:14.988Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Jump Palette 필터, 사이드바 상태 점, 에이전트 `Restart`(다시 시작) 칩 및 알림 종을 사용해 활성 Orca 작업 트리 10개 이상을 오가며 관리합니다.

활성 작업 트리가 10개 이상 열려 있으면 `Jump Palette`(이동 팔레트), 사이드바 상태 표시기, 알림 벨을 사용하여 작업 맥락을 유지하면서 처리할 항목의 우선순위를 정합니다.

## [단계](/orca-docs-ko/docs/recipes/jump-worktrees/#steps) `Copy Anchor Link`(앵커 링크 복사)

1.  [`Jump Palette`(이동 팔레트)](/orca-docs-ko/docs/model/quick-open/)를 엽니다(기본적으로 macOS에서는 `Cmd-K`, Windows / Linux에서는 `Ctrl-K`). 작업, 저장소 또는 PR 번호 일부를 입력하고 `Enter` 키를 눌러 이동합니다. 목록이 길면 **`Tab`(탭)** 키를 눌러 호스트 또는 저장소별로 필터링합니다.
2.  사이드바의 [상태 표시기](/orca-docs-ko/docs/model/agents-sessions/#state-indicators)를 살펴봅니다. 먼저 **황색 물음표**(사용자 응답 대기)가 표시된 에이전트를 처리하고, **회전 표시기**(작업 중)가 있는 에이전트가 계속 실행되는 동안 **에메랄드색 점**(완료)이 표시된 작업 트리를 검토합니다.
3.  노트북 절전 또는 충돌 후 에이전트가 종료된 경우 탭의 **`Restart`(재시작)** 칩을 클릭하여 같은 작업 트리에서 다시 시작합니다.
4.  [헤더의 알림 벨](/orca-docs-ko/docs/notifications/) 또는 [에이전트 피드](/orca-docs-ko/docs/activity/)에서 완료된 턴을 확인합니다. 항목을 클릭하면 해당 작업 트리와 창으로 바로 이동합니다.

## [정리 원칙](/orca-docs-ko/docs/recipes/jump-worktrees/#hygiene) `Copy Anchor Link`(앵커 링크 복사)

병합된 작업 트리를 정기적으로 삭제하여 사이드바와 이동 팔레트의 속도를 유지합니다. 클릭 한 번으로 작업 트리 폴더와 병합된 브랜치를 제거할 수 있습니다. 유휴 세션에 대해 [자동 작업 공간 정리](/orca-docs-ko/docs/model/worktrees/#automatic-workspace-cleanup) 또는 [에이전트 최대 절전 모드](/orca-docs-ko/docs/agents/hibernation/)를 구성할 수도 있습니다.

## [다음 단계](/orca-docs-ko/docs/recipes/jump-worktrees/#next-steps)`Copy Anchor Link`(앵커 링크 복사)

-   [`Quick Open`(빠른 열기) 및 `Jump Palette`(이동 팔레트)](/orca-docs-ko/docs/model/quick-open/) — 최근 세션 단축키(`Cmd-1`–`Cmd-6`) 및 임시 host/project 필터를 사용합니다.
-   [에이전트 최대 절전 모드](/orca-docs-ko/docs/agents/hibernation/) — 유휴 상태의 백그라운드 에이전트 터미널을 자동으로 일시 중지하고 돌아오면 자동으로 재개합니다.
