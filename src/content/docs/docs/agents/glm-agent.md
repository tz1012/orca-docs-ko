---
title: "Orca에서 GLM-5.2 사용하기"
sourceUrl: https://orca.dev/docs/agents/glm-agent
checkedAt: "2026-12-29T01:04:14.988Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

Claude Code와 다른 CLI 에이전트 하네스를 구성하여 Orca 워크트리에서 GLM-5.2를 실행합니다.

GLM-5.2는 Orca에서 이미 사용 중인 에이전트 하네스를 통해 작동합니다. GLM-5.2를 Claude Code, OpenCode, Cline, Kilo Code, Roo Code, Droid, OpenClaw 또는 다른 CLI 에이전트에 구성한 뒤 Orca의 선택기에서 해당 에이전트를 실행합니다.

Orca는 격리된 워크트리, 터미널 창, 브라우저 탭, 리뷰 흐름, 세션 관리 기능을 제공합니다. [Z.ai CodePlan 구독](https://z.ai/subscribe)과 에이전트 구성을 통해 모델에 접근할 수 있습니다.

사전 요구 사항

에이전트 하네스에 GLM-5.2를 구성하기 전에 GLM Coding Plan을 이용할 수 있는 활성 [Z.ai CodePlan 구독](https://z.ai/subscribe)이 필요합니다. OpenAI 호환 하네스에는 Z.ai API 키도 필요합니다. Orca는 GLM 이용 권한을 포함하거나 재판매하지 않습니다.

출처

이 페이지는 Orca에서 테스트한 GLM-5.2 구성을 설명합니다. Z.ai의 [모델 가이드](https://docs.z.ai/devpack/latest-model)에 더 최신 모델이 표시될 수 있습니다. 다른 모델을 사용하기 전에 해당 가이드에서 모델 이름, 컨텍스트 한도 및 하네스 호환성을 확인합니다.

## [Claude Code](/orca-docs-ko/docs/agents/glm-agent/#claude-code)`Copy Anchor Link`(앵커 링크 복사)

Claude Code은 `~/.claude/settings.json`에서 모델 재정의를 읽습니다. Orca에서 GLM-5.2를 사용하려면:

1. `~/.claude/settings.json`을 엽니다.
2. 아래 `env` 블록을 추가하거나 업데이트하세요.
3. Orca에서 Claude Code 세션을 다시 시작하여 새 환경이 로드되도록 합니다.
4. Claude Code 내에서 `/status`를 실행하여 활성 모델을 확인합니다.

`Copy Text`(텍스트 복사)

```
{
  "env": {
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "1000000",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "glm-4.5-air",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "glm-5.2[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "glm-5.2[1m]"
  }
}
```

GLM-5.2의 1M 컨텍스트 변형을 원할 때 `[1m]` 접미사를 사용하고 `CLAUDE_CODE_AUTO_COMPACT_WINDOW`를 `1000000`으로 설정하여 Claude Code의 압축 창이 해당 컨텍스트 크기와 일치하도록 합니다. Claude Code에 `[1m]` 모델이 존재하지 않는다고 표시되면 Claude Code을 업데이트하고 다시 시도하세요.

코딩 작업의 경우 Z.ai는 `/effort`을 사용하여 Claude Code 노력을 `max`로 설정할 것을 권장합니다. Claude Code의 낮은 노력 설정은 GLM-5.2 높은 노력에 매핑되는 반면 `xhigh`, `max` 및 `ultracode`은 GLM-5.2 최대 노력에 매핑됩니다.

## [OpenCode, Cline, Kilo Code, Roo Code 및 Droid](/orca-docs-ko/docs/agents/glm-agent/#opencode-cline-kilo-code-roo-code-and-droid)`Copy Anchor Link`(앵커 링크 복사)

OpenAI 호환 공급자를 노출하는 에이전트 하네스의 경우:

1. Orca 외부 또는 내부에서 하네스 설정을 엽니다.
2. OpenAI 호환 제공자 옵션을 선택하거나 하네스에 Z.ai 제공자 옵션이 있는 경우 이를 선택합니다.
3. 기본 URL을 `https://api.z.ai/api/coding/paas/v4`으로 설정합니다.
4. Z.ai API 키를 추가하세요.
5. 커스텀 모델 이름을 `glm-5.2`로 설정합니다.
6. 하네스가 해당 필드를 노출하는 경우 컨텍스트 창 크기를 `1000000`로 설정합니다.
7. 하네스가 이 공급자 경로에 대한 이미지 지원을 구체적으로 문서화하지 않는 한 이미지 지원을 비활성화합니다.

저장한 후 Orca의 에이전트 선택기에서 하네스를 실행합니다. Orca는 선택한 작업 트리에서 동일하게 구성된 CLI를 실행합니다.

## [OpenClaw](/orca-docs-ko/docs/agents/glm-agent/#openclaw)`Copy Anchor Link`(앵커 링크 복사)

OpenClaw이 공급자 모델 목록에서 직접 GLM-5.2를 선택할 수 없는 경우 `~/.openclaw/openclaw.json`에 모델을 수동으로 추가하세요.

`models.providers.zai.models`에 `glm-5.2`을 추가합니다.

`Copy Text`(텍스트 복사)

```
{
  "id": "glm-5.2",
  "name": "GLM-5.2",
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
    "primary": "zai/glm-5.2",
    "fallbacks": ["zai/glm-4.7"]
  }
}
```

그리고 `agents.defaults.models` 아래에 모델을 추가합니다.

`Copy Text`(텍스트 복사)

```
{
  "models": {
    "zai/glm-5.2": { "alias": "GLM" },
    "zai/glm-4.7": {}
  }
}
```

OpenClaw 게이트웨이를 다시 시작합니다.

`Copy Text`(텍스트 복사)

```
openclaw gateway restart
```

그런 다음 Orca에서 OpenClaw을 실행하거나 Orca 터미널에서 `openclaw tui`을 실행하여 GLM-5.2가 활성화되어 있는지 확인하세요.

핵심 규칙은 간단합니다. 하네스가 provider/model 설정을 저장하는 위치에서 GLM-5.2를 구성한 다음, Orca가 올바른 작업 트리에서 해당 하네스를 실행하도록 합니다.

## [다음 단계](/orca-docs-ko/docs/agents/glm-agent/#next-steps) `Copy Anchor Link`(앵커 링크 복사)

-   [지원 에이전트](/orca-docs-ko/docs/agents/supported/) — 미리 구성된 모든 CLI 에이전트와 통합 수준을 확인합니다.
-   [사용량 및 속도 제한 추적](/orca-docs-ko/docs/agents/usage-tracking/) — 상태 표시줄에서 GLM Coding Plan 할당량을 모니터링합니다.
