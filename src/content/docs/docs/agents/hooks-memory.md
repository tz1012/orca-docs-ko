---
title: "에이전트 후크 및 메모리"
sourceUrl: https://orca.dev/docs/agents/hooks-memory
checkedAt: "2026-12-29T01:04:14.988Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Orca이 Claude Code 및 Codex 훅, 워크트리 설정 훅, CLAUDE.md 및 AGENTS.md 메모리 파일, 재시작 후에도 안전하게 유지되는 상태 훅과 통합되는 방식을 설명합니다.

Orca는 Claude Code 및 Codex에서 이미 사용하는 훅과 메모리 규약을 유지합니다. 저장소의 `.claude/` 및 `.codex/` 구성을 읽고 `CLAUDE.md`와 `AGENTS.md`는 수정하지 않으며, 앱을 재시작해도 작동하는 상태 훅을 추가하여 사이드바에서 에이전트 상태를 실시간으로 추적할 수 있게 합니다.

## [리포지토리별 훅](/orca-docs-ko/docs/agents/hooks-memory/#per-repo-hooks) `Copy Anchor Link`(앵커 링크 복사)

Orca는 각 저장소의 `.claude/` 및 `.codex/` 구성을 읽습니다. Orca가 해당 저장소의 워크트리에서 에이전트를 실행하면 기존 훅도 실행됩니다.

## [워크트리 설정 훅](/orca-docs-ko/docs/agents/hooks-memory/#worktree-setup-hooks) `Copy Anchor Link`(앵커 링크 복사)

워크트리를 생성한 후 자동으로 명령을 실행합니다. 예로 `pnpm install`, `direnv allow` 또는 로컬 구성 복사가 있습니다. 사용자별로 [`Project Settings → Hooks & cleanup`](/orca-docs-ko/docs/settings/#repository)(프로젝트 설정 → 후크 및 정리)에서 구성하거나, [`orca.yaml`](/orca-docs-ko/docs/model/orca-yaml/)로 저장소에 커밋하여 팀 전체가 동일한 설정을 공유할 수 있습니다.

## [메모리 파일](/orca-docs-ko/docs/agents/hooks-memory/#memory-files) `Copy Anchor Link`(앵커 링크 복사)

Claude의 `CLAUDE.md` 및 Codex의 `AGENTS.md`(저장소 루트 또는 하위 디렉터리)는 에이전트 소유이므로 수정하지 않습니다. Orca는 파일 탐색기에 이러한 파일을 표시하여 앱 내에서 열고 편집할 수 있게 합니다.

## [에이전트 상태 훅](/orca-docs-ko/docs/agents/hooks-memory/#agent-status-hooks) `Copy Anchor Link`(앵커 링크 복사)

`Settings → Agents → Agent status hooks`(설정 → 에이전트 → 에이전트 상태 훅)는 작업 중, 대기 중, 완료 상태를 UI에 전달하는 Orca 관리 훅을 제어합니다. 이 설정을 끄면 관리 훅을 제거하고 재설치를 중단하며, 다시 켜면 **Orca를 재시작하지 않고** 복원합니다(Windows의 WSL 훅 릴레이에도 동일한 설정이 즉시 적용됩니다). 이에 해당하는 CLI 명령은 `orca agent hooks status|on|off --json`입니다. Orca는 실행할 때마다 훅을 쓰는 대신 변경 사항이 있는 경우에만 Codex 훅을 `~/.codex`에 기록하므로, Codex가 매번 승인을 다시 요청하지 않습니다.

## [재시작 후에도 상태 유지](/orca-docs-ko/docs/agents/hooks-memory/#surviving-a-restart) `Copy Anchor Link`(앵커 링크 복사)

훅 엔드포인트는 디스크에 기록되고(POSIX에서는 `{userData}/agent-hooks/endpoint.env`, Windows에서는 `endpoint.cmd`) 훅이 호출될 때마다 다시 불러옵니다. 따라서 오래 실행되는 에이전트 세션은 앱을 재시작한 뒤에도 현재 실행 중인 Orca 서버에 계속 연결되며, 이전 세션보다 오래 유지된 PTY에서 사용 불가능한 포트로 POST 요청을 보내는 일을 방지합니다.

Orca CLI는 에이전트가 직접 업데이트할 수 있는 주석형 워크트리 상태 필드를 제공합니다. [워크트리 체크포인트](/orca-docs-ko/docs/cli/worktree-checkpoints/)를 참조합니다.

## [다음 단계](/orca-docs-ko/docs/agents/hooks-memory/#next-steps) `Copy Anchor Link`(앵커 링크 복사)

-   [`orca.yaml` 및 `.worktreeinclude`](/orca-docs-ko/docs/model/orca-yaml/) — 공유 setup/archive 훅과 기본 탭을 저장소에 커밋합니다.
-   [에이전트 및 세션](/orca-docs-ko/docs/model/agents-sessions/) — 상태 훅이 사이드바 및 대시보드의 상태 표시기를 어떤 방식으로 제어하는지 확인합니다.
