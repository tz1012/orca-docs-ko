---
title: "관리형 구성(MDM)"
sourceUrl: https://orca.dev/docs/managed-configuration
checkedAt: "2026-12-29T01:04:14.988Z"
editUrl: false
prev: false
next: false
translationNotice:
  title: "비공식 한국어 번역"
  message: "이 문서는 ORCA 공식 문서의 비공식 한국어 번역입니다. 내용이 다를 경우 원문이 우선합니다."
  rights: "원본 문서와 이미지의 권리는 Lovecast Inc. 및 각 권리자에게 있습니다."
---

macOS, Windows 및 Linux에서 OS 수준 관리형 정책을 통해 Orca 데스크톱, orcad 및 Orca CLI를 구성합니다.

기본적으로 Orca는 로컬 우선이며 로그인은 선택 사항입니다. 관리자는 선택적으로 MDM(Jamf Pro, Kandji, Microsoft Intune, Fleet, 그룹 정책 또는 Linux `/etc`)을 통해 읽기 전용 OS 수준 관리 구성을 배포하여 원격 측정을 비활성화하거나 승인된 조직에 로그인하도록 요구할 수 있습니다.

관리되지 않는 시스템은 영향을 받지 않으며 Orca의 기본 로컬 우선 동작을 유지합니다.

플러그인 소스에 대한 기업 제어는 [중앙에서 관리되는 카탈로그](/orca-docs-ko/docs/plugins/catalogs/#centrally-managed-catalogs)를 참조하세요.

## [정책 위치](/orca-docs-ko/docs/managed-configuration/#policy-locations)`Copy Anchor Link`(앵커 링크 복사)

| 플랫폼 | 위치 |
| --- | --- |
| **macOS** | `/Library/Managed Preferences/com.stablyai.orca.plist`(환경설정 도메인 `com.stablyai.orca`) |
| **Windows** | `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\StablyAI\Orca` |
| **Linux** | `/etc/orca/managed-policy.json`(`root:root` 소유, 모드 `0644`, 심볼릭 링크 금지) |

## [구성 키](/orca-docs-ko/docs/managed-configuration/#configuration-keys)`Copy Anchor Link`(앵커 링크 복사)

| 키 | 유형 | 기본값 | 동작 |
| --- | --- | --- | --- |
| `requireSignIn` | 불리언(또는 DWORD `1`) | `allowedOrgIds`가 설정된 경우 `true` | Orca Desktop, `orcad` 또는 `orca` CLI를 사용하기 전에 승인된 조직으로 로그인하도록 요구합니다. |
| `allowedOrgIds` | `string[]` 또는 쉼표로 구분한 문자열 | *선택 사항* | 로그인과 조직 전환을 특정 조직 ID(`org_...`)로 제한합니다. |
| `ssoDomainHint` | 호스트 이름 문자열 | *선택 사항* | ID 공급자로 바로 라우팅할 수 있도록 로그인할 때 `domain_hint`로 전달합니다. |
| `offlineGraceHours` | 정수(`1`–`720`) | `72` | 로그인한 기기가 온라인 갱신 없이 오프라인에서 계속 작동할 수 있는 시간입니다. |
| `disableTelemetry` | 불리언(또는 DWORD `1`) | `false` | 로컬 설정과 관계없이 데스크톱 텔레메트리를 끕니다. 단독으로 사용하거나 `requireSignIn`와 함께 사용할 수 있습니다. |

키 이름은 대소문자를 구분하지 않고 일치합니다(`RequireSignIn` 및 `requireSignIn`가 모두 허용됨).

## [보안 모델](/orca-docs-ko/docs/managed-configuration/#security-model)`Copy Anchor Link`(앵커 링크 복사)

-   **Fail-closed(장애 시 차단):** OS 관리형 정책이 있지만 형식이 잘못됐거나 심볼릭 링크이거나 읽을 수 없으면 Orca은 비관리형 모드로 돌아가지 않고 정책 오류와 함께 잠깁니다.
-   **Endpoint pinning(엔드포인트 고정):** 관리형 정책이 활성화된 패키지 빌드에서는 `ORCA_CLOUD_*` 환경 재정의를 무시합니다.
-   **Full-surface gating(전체 기능 차단):** 규정을 준수하지 않는 동안 Orca는 작업 공간 셸, 직접 PTY IPC, 인증 이외의 `orcad`/CLI RPC를 차단합니다.

## [Orca Cloud로 배포](/orca-docs-ko/docs/managed-configuration/#deploying-with-orca-cloud)`Copy Anchor Link`(앵커 링크 복사)

Orca Cloud를 사용하는 팀은 **`Orca Cloud Console → Settings → Enterprise → Device management (MDM)`(해당 항목 Cloud Console → 설정 → 엔터프라이즈 → 기기 관리(MDM))**에서 미리 채워진 macOS `.mobileconfig` 프로필, Windows `Orca.admx`/`Orca.adml` 템플릿, `.reg` 파일, Linux `managed-policy.json` 구성을 다운로드할 수 있습니다. Jamf, Kandji, Intune, 그룹 정책의 단계별 배포 및 검증 안내도 함께 제공됩니다.
