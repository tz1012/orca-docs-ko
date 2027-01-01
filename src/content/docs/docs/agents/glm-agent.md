---
title: "Orca에서 GLM-5.4 사용하기"
sourceUrl: https://orca.dev/docs/agents/glm-agent
checkedAt: "2027-01-01T00:56:57.817Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Claude Code 및 기타 CLI 에이전트 하네스를 구성하여 Orca 작업 트리에서 GLM-5.4를 실행합니다.

GLM-5.4는 이미 사용 중인 에이전트 하네스를 통해 Orca에서 실행할 수 있습니다. Claude Code, OpenCode, Cline, Kilo Code, Roo Code, Droid, OpenClaw 또는 다른 CLI 에이전트에서 GLM-5.4를 구성한 다음 Orca의 에이전트 선택기에서 해당 에이전트를 실행합니다.

Orca는 격리된 작업 트리, 터미널 창, 브라우저 탭, 검토 워크플로 및 세션 관리를 제공합니다. 모델 액세스는 [Z.ai CodePlan 구독](https://z.ai/subscribe) 및 에이전트 설정을 통해 제공됩니다.

사전 요구 사항

에이전트 하네스에서 GLM-5.4를 구성하려면 먼저 GLM Coding Plan을 이용할 수 있는 활성 [Z.ai CodePlan 구독](https://z.ai/subscribe)이 필요합니다. OpenAI 호환 하네스에는 Z.ai API 키도 필요합니다. Orca는 GLM 이용 권한을 포함하거나 재판매하지 않습니다.

출처

이 페이지는 GLM-5.4 구성 방법을 설명합니다. Z.ai의 [모델 가이드](https://docs.z.ai/devpack/latest-model)에 더 새로운 모델이 나와 있을 수 있습니다. 다른 모델을 사용하기 전에 해당 가이드에서 모델 이름, 컨텍스트 한도 및 하네스 호환성을 확인합니다.

## [Claude Code](/orca-docs-ko/docs/agents/glm-agent/#claude-code)`Copy Anchor Link`(앵커 링크 복사)

Claude Code는 `~/.claude/settings.json`에서 모델 재정의 설정을 읽습니다. Orca에서 GLM-5.4를 사용하려면 다음 단계를 따릅니다.

1. `~/.claude/settings.json`을 엽니다.
2. 아래 `env` 블록을 추가하거나 업데이트하세요.
3. Orca에서 Claude Code 세션을 다시 시작하여 새 환경이 로드되도록 합니다.
4. Claude Code 내에서 `/status`를 실행하여 활성 모델을 확인합니다.

`Copy Text`(텍스트 복사)

```
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.z.ai/api/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "your_zai_api_key",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "1000000",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "glm-5.4[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "glm-5.4[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "glm-5.4[1m]"
  }
}
```

GLM-5.4의 1M 컨텍스트 모델을 사용하려면 `[1m]` 접미사를 붙입니다. `CLAUDE_CODE_AUTO_COMPACT_WINDOW`는 `1000000`으로 유지하여 Claude Code의 컨텍스트 압축 창이 해당 컨텍스트 크기와 일치하도록 합니다. Claude Code에서 `[1m]` 모델이 존재하지 않는다는 메시지가 표시되면 Claude Code를 업데이트하고 다시 시도합니다.

코딩 작업의 경우 Z.ai는 Claude Code의 추론 수준을 `max`로 설정할 때 `/effort`을 사용할 것을 권장합니다. Claude Code의 낮은 추론 수준은 GLM-5.4의 낮음 또는 높음 수준에 매핑되며, `xhigh`, `max`, `ultracode`은 GLM-5.4의 최대 추론 수준에 매핑됩니다.

## [OpenCode, Cline, Kilo Code, Roo Code 및 Droid](/orca-docs-ko/docs/agents/glm-agent/#opencode-cline-kilo-code-roo-code-and-droid)`Copy Anchor Link`(앵커 링크 복사)

OpenAI 호환 공급자를 노출하는 에이전트 하네스의 경우:

1.  Orca 내부 또는 외부에서 하네스 설정을 엽니다.
2.  OpenAI 호환 공급자 옵션을 선택하거나 하네스에 Z.ai 공급자 옵션이 있으면 이를 선택합니다.
3.  기본 URL을 `https://api.z.ai/api/coding/paas/v4`으로 설정합니다.
4.  Z.ai API 키를 추가합니다.
5.  사용자 지정 모델 이름을 `glm-5.4`로 설정합니다.
6.  하네스에서 해당 필드를 제공하면 컨텍스트 창 크기를 `1000000`로 설정합니다.
7.  하네스 문서에 이 공급자 경로의 이미지 지원이 명시되어 있지 않으면 이미지 지원을 비활성화합니다.

저장한 후 Orca의 에이전트 선택기에서 하네스를 실행합니다. Orca는 선택한 작업 트리에서 동일하게 구성된 CLI를 실행합니다.

## [OpenClaw](/orca-docs-ko/docs/agents/glm-agent/#openclaw)`Copy Anchor Link`(앵커 링크 복사)

OpenClaw에서 공급자의 모델 목록을 통해 GLM-5.4를 직접 선택할 수 없다면 `~/.openclaw/openclaw.json`에 모델을 수동으로 추가합니다.

`glm-5.4`을 `models.providers.zai.models`에 추가합니다.

`Copy Text`(텍스트 복사)

```
{
  "id": "glm-5.4",
  "name": "GLM-5.4",
  "reasoning": true,
  "input": ["text"],
  "cost": {
    "input": 0,
    "output": 0,
    "cacheRead": 0,
    "cacheWrite": 0
  },
  "contextWindow": 1000000,
  "maxTokens": 131072
}
```

그런 다음 기본 기본 모델을 설정합니다.

`Copy Text`(텍스트 복사)

```
{
  "model": {
    "primary": "zai/glm-5.4",
    "fallbacks": ["zai/glm-4.7"]
  }
}
```

그리고 `agents.defaults.models` 아래에 모델을 추가합니다.

`Copy Text`(텍스트 복사)

```
{
  "models": {
    "zai/glm-5.4": { "alias": "GLM" },
    "zai/glm-4.7": {}
  }
}
```

OpenClaw 게이트웨이를 다시 시작합니다.

`Copy Text`(텍스트 복사)

```
openclaw gateway restart
```

그런 다음 OpenClaw를 Orca에서 실행하거나 `openclaw tui`을 Orca 터미널에서 실행해 GLM-5.4가 활성화되어 있는지 확인합니다.

하네스에서 provider/model 설정을 저장하는 위치에 GLM-5.4를 구성한 다음 Orca에서 해당 하네스를 올바른 작업 트리에서 실행하도록 합니다.

## [다음 단계](/orca-docs-ko/docs/agents/glm-agent/#next-steps) `Copy Anchor Link`(앵커 링크 복사)

-   [지원 에이전트](/orca-docs-ko/docs/agents/supported/) — 미리 구성된 모든 CLI 에이전트와 통합 수준을 확인합니다.
-   [사용량 및 속도 제한 추적](/orca-docs-ko/docs/agents/usage-tracking/) — 상태 표시줄에서 GLM Coding Plan 할당량을 모니터링합니다.
