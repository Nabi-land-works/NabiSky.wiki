---

# ⚙️ Configuration | 설정 완벽 가이드

이 페이지는 **NabiSky**의 모든 설정 옵션에 대해 상세히 설명합니다. 나비 스카이는 고성능 엔진을 사용하므로, 설정을 높게 잡아도 서버 성능에 미치는 영향이 매우 적습니다.

---

## 1. 엔진 및 저장소 설정 (Global & Storage)

플러그인의 근간이 되는 시스템 설정입니다.

| 옵션 키 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `settings.sky-type` | `HYBRID` | 별이 배치되는 형태. `SPHERE`(구형), `HALF_DOME`(반구), `PLANE`(평면), `HYBRID`(권장) 중 선택. |
| `storage.type` | `YAML` | 데이터 저장 방식. 소규모는 `YAML`, 대형 서버/네트워크는 `MYSQL` 권장. |
| `storage.mysql.*` | - | MySQL 선택 시 필요한 호스트, 포트, DB이름, 계정 정보. |

> **💡 Tip**: `HYBRID` 타입은 지평선은 둥글게, 머리 위는 평평하게 배치하여 가장 자연스러운 밤하늘 연출을 제공합니다.

---

## 2. 배경 별 설정 (Background Stars)

밤하늘을 가득 채우는 기본 별들의 입자와 반짝임 효과를 제어합니다.

| 옵션 키 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `stars.enabled` | `true` | 배경 별 활성화 여부. (끄면 달과 특수 별만 보임) |
| `stars.count` | `120` | 생성할 별의 총 개수. (NMS 번들링 기술 덕분에 1,000개 이상도 가볍습니다.) |
| `stars.icon` | `✦` | 별 입자로 사용할 문자. (텍스트 엔티티 기반) |
| `stars.use-biome-color` | `true` | `true`일 경우 `biome.yml`에 설정된 색상을 실시간으로 따라갑니다. |
| `stars.min-scale` | `1.2` | 별의 최소 크기 배율. |
| `stars.max-scale` | `2.2` | 별의 최대 크기 배율. (이 사이에서 무작위 결정) |
| `stars.twinkle` | `true` | 별이 스스로 커졌다 작아졌다 하며 반짝이는 효과 활성화. |

---

## 3. 커스텀 달 설정 (Custom Moon)

리소스팩과 연동하여 서버만의 유니크한 달을 만듭니다.

| 옵션 키 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `moon.enabled` | `true` | 커스텀 달 활성화 여부. |
| `moon.color` | `#FFFFFF` | 달의 기본 색상. (HEX 코드) |
| `moon.scale` | `100.0` | 달의 전체 크기 배율. |
| `moon.radius-multiplier` | `2.0` | 플레이어로부터의 거리 배율. 높을수록 달이 멀어지고 작아 보입니다. |
| `moon.phases` | (8단계 문자) | 달의 8단계 위상에 매칭될 유니코드 문자 리스트. (리소스팩 연동 필수) |

> **💡 Tip**: `phases`에 `\ue001` 같은 유니코드를 넣고 리소스팩에서 폰트 이미지를 할당하면 고화질 커스텀 달을 띄울 수 있습니다.

---

## 4. 별똥별 및 특수 별 (Special Elements)

낭만적인 연출과 기능성 별들을 설정합니다. 관련 권한(Permission)이 있어야 유저에게 보입니다.

| 기능명 | 관련 옵션 | 관련 권한 | 설명 |
| :--- | :--- | :--- | :--- |
| **별똥별** | `shooting-star.*` | `nabi.sky.shootingstar` | 확률적으로 떨어지는 별똥별의 확률, 속도, 꼬리 개수 설정. |
| **북극성** | `north-star.*` | - (기본 노출) | 항상 북쪽 상공에 고정되어 뜨는 밝은 별. |
| **집 별** | `home-star.*` | `nabi.sky.home` | 플레이어의 리스폰 지점(집) 방향을 실시간 추적. |
| **나침반 별** | `compass-star.*` | `nabi.sky.target` | `/sky target set`으로 설정한 목적지 좌표를 실시간 추적. |

---

## 🎨 바이옴 별 색상 설정 (biome.yml)

`stars.use-biome-color`가 켜져 있을 때 작동하며, **HEX 코드(#RRGGBB)**를 사용하여 바이옴별 분위기를 극대화합니다.

*   **동작 방식**: 플레이어가 바이옴을 이동하면 NabiSky 엔진이 현재 색상에서 다음 바이옴 색상으로 **부드럽게 보간(Lerp)**하여 변화시킵니다.
*   **설정 예시**:
    *   `DEFAULT`: `#FFD580` (설정되지 않은 모든 바이옴의 기본값)
    *   `PLAINS`: `#FFF0E0` (포근한 느낌)
    *   `FOREST`: `#E0FFE0` (신비로운 숲 느낌)
    *   `DESERT`: `#FFFACD` (따뜻한 사막 느낌)

---

## 🛡️ 권한 요약 (Permissions)

관리자는 이 권한들을 통해 유저가 볼 수 있는 하늘의 요소를 제어하거나 판매할 수 있습니다.

| 권한 노드 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `nabi.sky.use` | `true` | `/sky on/off/toggle` 명령어 사용 및 시스템 이용 권한. |
| `nabi.sky.menu` | `true` | 설정 GUI(`/sky menu`)를 열 수 있는 권한. |
| `nabi.sky.home` | `true` | 밤하늘에서 자신의 집(리스폰지점) 별을 볼 수 있는 권한. |
| `nabi.sky.target` | `op` | 나침반 별(GPS) 기능을 사용할 수 있는 권한. |
| `nabi.sky.moon.custom` | `op` | `/sky moon` 명령어로 달의 외형을 바꿀 수 있는 관리자 권한. |
| `nabi.sky.admin` | `op` | `/sky reload` 등 모든 관리 기능을 사용할 수 있는 마스터 권한. |

---

[**홈으로 돌아가기**](Home) | [**명령어 가이드 보기**](Commands)
