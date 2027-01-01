---
title: "지원되는 에이전트"
sourceUrl: https://orca.dev/docs/agents/supported
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Claude Code, Codex, Antigravity, Gemini, Grok, DeepSeek Harness, Qoder, ZCode를 포함해 Orca에 사전 구성된 모든 코딩 CLI 에이전트를 살펴봅니다.

Orca는 **모든 CLI 에이전트**와 함께 작동합니다. 터미널 탭 표시줄의 **`New tab`(새 탭)** 메뉴에 있는 에이전트 선택기는 터미널에서 프로세스를 실행합니다. 다음 에이전트는 원클릭 launch/setup 기능과 함께 기본 제공 에이전트 선택기에 사전 구성되어 있습니다. 지원되는 경우 추가적인 훅, 상태, 사용량 추적, 구조화 채팅 및 계정 전환 기능을 함께 표시합니다.

권한 설정 시 주의 사항

아래 기본값은 새 실행에 각 에이전트의 권한 우회 플래그를 전달합니다. 작업 트리는 격리된 체크아웃이며, 에이전트는 프로세스에서 사용 가능한 파일과 네트워크 리소스에 계속 액세스할 수 있습니다. 에이전트와 작업을 신뢰하는 경우가 아니라면 **`Settings → Agents → Permissions`(설정 → 에이전트 → 권한)**에서 **`Ask for approval`(승인 요청)**을 선택합니다.

## [사용자 지정 에이전트 추가](/orca-docs-ko/docs/agents/supported/#add-custom-agents)`Copy Anchor Link`(앵커 링크 복사)

**`Settings → Agents`(설정 → 에이전트)**에서 **`Add agent`(에이전트 추가)**를 선택하여 Official ACP Registry를 찾아보거나 사용자 지정 에이전트를 추가합니다. stdio ACP 서버에는 **`Chat UI (ACP)`(채팅 UI)**를, 터미널 에이전트나 다른 프로필에는 **`Terminal (CLI)`(터미널)**를 선택합니다. 사용자 지정 CLI 에이전트는 선택적 훅을 통해 상태를 보고할 수 있습니다. 채팅에서 작업하는 방법은 [채팅 UI](/orca-docs-ko/docs/agents/native-chat/)를 참조합니다.

## [권한 기본값](/orca-docs-ko/docs/agents/supported/#permissions-default)`Copy Anchor Link`(앵커 링크 복사)

새로 실행할 때 Orca은 지원되는 각 CLI의 권한 우회 플래그를 미리 채웁니다. Claude에는 `--dangerously-skip-permissions`, Codex에는 `--dangerously-bypass-approvals-and-sandbox`, Gemini / Cursor / Crush / Kimi / Muse / Rovo Dev / Hermes / GitHub Copilot / Command Code에는 `--yolo`, ZCode에는 `--mode yolo`를 사용하며, 플래그를 제공하는 다른 에이전트에도 해당 플래그를 사용합니다. 이러한 플래그를 사용하면 에이전트가 모든 셸 명령을 일일이 확인하지 않고 작업할 수 있으므로, 사용하기 전에 신뢰 경계를 검토합니다.

사용자 지정하지 않은 모든 터미널 에이전트의 실행 권한을 전환하려면 **`Settings → Agents → Permissions`(설정 → 에이전트 → 권한)**에서 **`Ask for approval`(승인 요청)**, **`Approve for me`(대신 승인)**, **`Full access`(전체 액세스)** 또는 **`Each agent's own settings`(각 에이전트 자체 설정)**을 선택합니다. 새 Claude 및 Codex 터미널과 구조화 채팅 세션의 기본값도 여기에서 설정합니다. 기존 채팅은 자체 모드를 유지합니다. 특정 에이전트의 실행 인수 또는 환경을 이미 재정의했다면 Orca는 해당 에이전트의 설정을 유지하여 전역 전환으로 사용자 지정 명령이 사라지지 않도록 합니다.

한 에이전트에 대한 프롬프트만 복원하려면 설정에서 해당 에이전트의 기본 인수 또는 환경을 편집하세요. Orca은 비어 있지 않은 사용자 정의 값을 명시적 재정의로 처리하고 해당 에이전트를 향후 권한 모드 마이그레이션에서 제외합니다.

에이전트 CLI가 `PATH` 외부에 설치되어 있다면 **`Settings → Agents`(설정 → 에이전트)**에서 해당 행을 펼치고 **`Command`(명령)**에 실행 파일의 전체 경로를 입력합니다. 작업 공간을 실행하는 호스트에 그 경로가 존재하면 Orca은 에이전트를 설치된 것으로 표시합니다.

| 에이전트 | 참고 | 문서 |
| --- | --- | --- |
| Claude Code | 긴밀한 통합: 사용량, 핫 스왑, 후크, 계정별 폴더, 구조화 채팅 | [Anthropic](https://docs.anthropic.com/claude/docs/claude-code) |
| Claude Agent Teams | 기본적으로 비활성화됩니다. `Settings → Agents`(설정 → 에이전트)에서 활성화하면 `orca claude-teams`로 실행하고 각 팀원에게 네이티브 창을 제공합니다. | [Anthropic](https://code.claude.com/docs/en/agent-teams) |
| Codex | 긴밀한 통합: 사용량, 핫 스왑, 구조화 채팅 | [OpenAI](https://github.com/openai/codex) |
| Muse Code | 긴밀한 통합: `Chat UI`(채팅 UI), 봇, 후크, 상태, 사용량, 세션 기록, macOS/Linux, 실행 시 작업공간 신뢰 | [Meta](https://dev.meta.ai/docs/muse-code) |
| Grok | 자동 설정, 구조화 채팅, 사용량 | [xAI](https://x.ai/cli) |
| GitHub Copilot CLI | 자동 설정, 구조화 채팅, 사용량 | [GitHub](https://docs.github.com/en/copilot/how-tos/set-up/install-copilot-cli) |
| OpenCode | 자동 설정, 상태, 계정 프로필, 구조화 채팅(OpenCode 2 지원) | [OpenCode](https://opencode.ai/docs/cli/) |
| Pi | 자동 설정, 후크, 상태, 구조화 채팅, 백그라운드 도우미를 행으로 표시 | [Pi](https://pi.dev/) |
| OMP | 자동 설정, 후크, 상태, 구조화 채팅, 백그라운드 도우미를 행으로 표시 | [OMP](https://omp.sh/) |
| Prime Agent | 자동 설정, 후크, 상태, 세션 기록 | [Prime Intellect](https://github.com/PrimeIntellect-ai/prime-agent) |
| Antigravity | [설정](/orca-docs-ko/docs/agents/antigravity/), 후크, 상태, 사용량, 구조화 채팅, [계정 전환](/orca-docs-ko/docs/agents/antigravity-accounts/), 로컬 [감독 워커](/orca-docs-ko/docs/cli/orchestration/). IDE 및 2.0 대화를 새 CLI 대화에서 계속할 수 있습니다. | [Google](https://antigravity.google/docs/getting-started?tab=cli) |
| Gemini | 자동 설정, 후크, 상태, 사용량, 구조화 채팅 | [Google](https://github.com/google-gemini/gemini-cli) |
| Ante | 자동 설정, 상태 | [Ante](https://github.com/AntigmaLabs/ante-preview) |
| Aider | 자동 설정 | [Aider](https://aider.chat/docs/) |
| Goose | 자동 설정, 구조화 채팅 | [Block](https://goose-docs.ai/docs/quickstart/) |
| Amp | 자동 설정 | [Amp](https://ampcode.com/manual#install) |
| Kilocode | 자동 설정, 구조화 채팅 | [Kilo](https://kilo.ai/docs/cli) |
| Kiro | 자동 설정, 상태, 세션 기록, 구조화 채팅 | [Kiro](https://kiro.dev/docs/cli/) |
| Charm Crush | 자동 설정, 상태 | [Charm](https://github.com/charmbracelet/crush) |
| Auggie | 자동 설정, 구조화 채팅 | [Augment](https://docs.augmentcode.com/cli/overview) |
| Autohand | 자동 설정 | [Autohand](https://github.com/autohandai/code-cli) |
| Cline | 자동 설정 | [Cline](https://docs.cline.bot/cline-cli/overview) |
| CodeBuddy | 자동 설정, 후크, 상태, 세션 기록, `npm install -g @tencent-ai/codebuddy-code` | [CodeBuddy](https://www.codebuddy.ai/cli) |
| Codebuff | 자동 설정 | [Codebuff](https://www.codebuff.com/docs/help/quick-start) |
| Freebuff | 자동 설정, 상태 | [Freebuff](https://freebuff.com/cli) |
| Command Code | 자동 설정, 상태 | [Command Code](https://commandcode.ai/docs/quickstart) |
| DeepSeek Harness | 공식 `@deepseek-ai/dsh`(`dsh --profile acp`)을 통한 네이티브 Chat UI와 Bots, `@deepseek-harness-tui/dsh-tui`을 통한 선택적 터미널 모드(후크, 상태, 질문, 재개) | [DeepSeek Harness](https://deepseek-harness.github.io/deepseek-harness/) |
| Reasonix | 설치된 `reasonix` 실행 파일을 통한 자동 설정(npm `reasonix`, Node 22+), DeepSeek 네이티브 에이전트 | [Reasonix](https://github.com/esengine/DeepSeek-Reasonix) |
| ZCode | 긴밀한 통합: 후크, 상태, 세션 재개, 사용량, 감독 워커. TUI를 제공하는 `zcode` CLI가 필요합니다(아래 참고 사항 참조). | [Z.ai](https://zcode.z.ai/en/docs) |
| Continue | 자동 설정 | [Continue](https://docs.continue.dev/cli/quickstart) |
| Cursor CLI | 긴밀한 통합, 구조화 채팅, 사용량 | [Cursor](https://cursor.com/cli) |
| Devin | 자동 설정, 계정 프로필 | [Devin](https://devin.ai/cli) |
| Droid (Factory) | 자동 설정, 후크, 상태, 구조화 채팅 | [Factory](https://docs.factory.ai/cli/getting-started/quickstart) |
| Kimi | 자동 설정, 구조화 채팅, 사용량 | [Moonshot](https://www.kimi.com/code/docs/en/kimi-code-cli/getting-started.html) |
| Mistral Vibe | 자동 설정 | [Mistral](https://github.com/mistralai/mistral-vibe) |
| MiniMax | 자동 설정, 사용량 추적, 사용 한도 추적 | [MiniMax](https://agent.minimax.io/download) |
| MiniMax Code | `mcode acp`을 통한 자동 설정, 구조화 채팅 | [MiniMax Code](https://www.npmjs.com/package/@minimax-ai/code) |
| Qoder CLI | 자동 설정, 후크, 상태, 작업 공간 신뢰, 세션 재개, 감독 워커, Qoder CLI CN 포함 | [Qoder](https://docs.qoder.com/cli/overview) |
| Qwen Code | 설치된 `qwen` 실행 파일을 통한 자동 설정, 구조화 채팅, 봇, 감독 워커 | [Qwen](https://github.com/QwenLM/qwen-code) |
| Rovo Dev | 자동 설정, `acli`를 통해 감지 | [Atlassian](https://support.atlassian.com/rovo/docs/install-and-run-rovo-dev-cli-on-your-device/) |
| Hermes | 자동 설정, 구조화 채팅 | [Nous](https://hermes-agent.nousresearch.com/docs/) |
| OpenClaw | 자동 설정 | [OpenClaw](https://github.com/openclaw/openclaw) |
| Trae | `traecli`(TRAE CN CLI)를 통한 자동 설정 | [Trae](https://www.trae.ai/) |

## [ZCode: TUI를 제공하는 CLI 선택](/orca-docs-ko/docs/agents/supported/#zcode-pick-a-cli-that-ships-the-tui)`Copy Anchor Link`(앵커 링크 복사)

Orca은 `zcode` 터미널 CLI를 통해 ZCode를 구동하므로, `PATH`에 있는 `zcode`은 ZCode TUI가 포함된 빌드여야 합니다.

ZCode **`desktop app`(데스크톱 앱)**은 TUI 없이 에이전트 런타임을 번들로 제공합니다. `zcode`이 `/Applications/ZCode.app/Contents/Resources/glm/zcode.cjs`을 가리키면 실행은 시작되지만 다음 오류와 함께 세션을 열지 못합니다.

`Copy Text`(텍스트 복사)

```
Cannot find package '@zcode/tui' imported from .../zcode.cjs
```

이 상태에서도 Orca의 후크는 올바르게 설치되므로, 실제 원인은 세션을 렌더링할 수 없는 CLI인데 통합이 고장 난 것처럼 보입니다. TUI가 포함된 `zcode`를 사용합니다. [`zai-org/ZCode`](https://github.com/zai-org/ZCode)(`apps/zcode-cli`)에서 CLI를 빌드하거나 런타임과 TUI를 함께 패키징한 배포판을 설치합니다.

하네스 문제를 신고하기 전에 `zcode --version`로 설치 상태를 확인하고 `zcode`이 Orca 외부에서 세션을 여는지 확인합니다.
