# Commands & Permissions | 명령어와 권한

나비 스카이는 직관적인 명령어 체계를 제공합니다. 모든 명령어는 **대상 지정(Targeting)**과 **자동 완성**을 지원합니다.

---

## 일반 유저 명령어 (User Commands)

자신의 밤하늘을 개인화하고 관리하는 데 사용되는 명령어입니다.

| 명령어 | 인자(Arguments) | 권한 노드 | 설명 |
| :--- | :--- | :--- | :--- |
| `/sky on` | `[player]` | `nabi.sky.use` | 밤하늘 엔진을 활성화합니다. |
| `/sky off` | `[player]` | `nabi.sky.use` | 밤하늘 엔진을 비활성화합니다. |
| `/sky menu` | - | `nabi.sky.use` | 설정 GUI를 열어 별/달/별똥별 등을 토글합니다. |
| `/sky catalog` | - | `nabi.sky.menu` | 소유한 별자리 도감을 열어 장착 및 편집합니다. |
| `/sky toggle` | `<feature> [player]` | `nabi.sky.use` | 특정 요소(stars, moon 등)를 직접 끄고 켭니다. |
| `/sky target set` | `<x> <z> [player]` | `nabi.sky.target` | 나침반 별의 목적지를 설정합니다. (`~` 지원) |

> **💡 Tip**: `target set` 명령어에서 `~`를 사용하면 현재 위치 기준 상대 좌표를 입력할 수 있습니다. (예: `/sky target set ~100 ~-50`)

---

## 관리자 명령어 (Admin Commands)

서버 전체 설정을 변경하거나 관리자에게만 권장 되는 강력한 명령어들입니다.

### 달 커스터마이징 (Moon Custom)
특정 플레이어나 전원의 달 외형을 실시간으로 조작합니다.
*   **`/sky moon color <target|all> <#hex>`**: 달의 색상을 변경합니다.
*   **`/sky moon scale <target|all> <value>`**: 달의 크기를 조절합니다.
*   **`/sky moon opacity <target|all> <0-255>`**: 달의 투명도를 조절합니다.


### 리로드 (Management)
*   **`/sky reload all`**: 모든 설정과 언어 파일을 다시 불러오고 하늘을 갱신합니다.
*   **`/sky reload <player>`**: 특정 플레이어의 밤하늘만 강제로 재소환합니다.

### 성능 측정 (Benchmark)
*   **`/sky benchmark <stats|stress|findbiomes>`**: 실시간 패킷 전송량 확인 및 5분 스트레스 테스트를 실행합니다.

---

## 🛡️ 권한 시스템 (Permission Nodes)

나비 스카이의 권한은 계층 구조로 설계되어 있어 `nabi.sky.admin` 권한 하나만으로 모든 기능을 제어할 수 있습니다.

| 권한 노드 | 기본값 | 설명 |
| :--- | :--- | :--- |
| **`nabi.sky.use`** | `true` | 기본 명령어(on, off, toggle, menu) 사용 권한. |
| **`nabi.sky.menu`** | `true` | 별 토글 메뉴(/sky menu) 이용 권한. |
| **`nabi.sky.home`** | `true` | 자신의 리스폰 지점을 가리키는 '집 별' 노출 권한. |
| **`nabi.sky.shootingstar`** | `true` | 밤하늘에서 별똥별을 볼 수 있는 권한. |
| **`nabi.sky.target`** | `op` | 나침반 별(GPS) 기능 이용 및 설정 권한. |
| **`nabi.sky.moon.custom`** | `op` | 다른 플레이어의 달 설정을 변경할 수 있는 권한. |
| **`nabi.sky.admin`** | `op` | 리로드, 앵커 제어, 벤치마크 등 모든 권한 포함. |

---

### 🎮 Commands & Permissions (Pro 전용 섹션)

이 내용은 명령어 위키 페이지 하단에 **"✨ Pro Edition Exclusive"**라는 이름으로 추가하시면 됩니다.

---

## ✨ Pro 에디션 전용 명령어 (Pro Exclusive)

Pro 에디션에서만 사용할 수 있는 별자리 수집, 관리 및 랜드마크 관련 명령어입니다.

### 🖼️ 성좌 도감 및 보상 (Collection)
유저가 획득한 별자리를 관리하거나 어드민이 소환권을 지급할 때 사용합니다.

| 명령어 | 인자(Arguments) | 권한 노드 | 설명 |
| :--- | :--- | :--- | :--- |
| `/sky catalog` | - | `nabi.sky.menu` | 자신의 별자리 도감을 엽니다. (장착 및 실시간 편집) |
| `/sky give` | `<player> constellation <id>` | `nabi.sky.admin` | 특정 플레이어에게 별자리 소환권 아이템을 지급합니다. |

### ⚓ 성좌 앵커/비콘 관리 (Anchor System)
특정 좌표에 별자리를 고정하는 '랜드마크' 기능을 제어합니다.

| 명령어 | 인자(Arguments) | 권한 노드 | 설명 |
| :--- | :--- | :--- | :--- |
| `/sky anchor create` | `<constId>` | `nabi.sky.admin` | 현재 위치에 해당 별자리를 고정하는 비콘을 생성합니다. |
| `/sky anchor edit` | - | `nabi.sky.admin` | 가장 가까운 앵커의 범위와 위치를 수정하는 GUI를 엽니다. |
| `/sky anchor remove` | - | `nabi.sky.admin` | 주변의 앵커를 영구 삭제합니다. |

---

## 🛡️ Pro 전용 권한 노드 (Pro Permissions)

| 권한 노드 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `nabi.sky.menu` | `true` | `/sky catalog` 메뉴 접근 및 개인 성좌 장착 권한. |
| `nabi.sky.admin` | `op` | 앵커 생성, 편집, 삭제 및 소환권 지급 등 모든 관리 권한. |
| `nabi.sky.constellation.*` | `op` | 서버에 등록된 모든 별자리를 도감에서 볼 수 있는 마스터 권한. |

---

## 💡 타겟팅 규칙 (Targeting Logic)

1.  **일반 유저**: 인자에 플레이어 이름을 넣어도 무시되며, 오직 **본인**의 설정만 변경할 수 있습니다.
2.  **관리자 (sky.admin)**: 인자에 플레이어 이름을 넣으면 해당 유저의 설정이 즉시 변경되며, `all`을 입력하여 서버 전체에 변화를 줄 수 있습니다.

---

[**홈으로 돌아가기**](Home) | [**설정 가이드 보기**](Configuration)