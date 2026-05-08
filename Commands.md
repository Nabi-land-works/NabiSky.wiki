# 🎮 Commands & Permissions | 명령어와 권한

NabiSky uses an advanced command system that supports **target players**, **global actions (all)**, and **relative coordinates (~)**.
나비 스카이는 **대상 지정**, **전체 적용(all)**, **상대 좌표(~)**를 지원하는 고도화된 명령어 시스템을 사용합니다.

---

## 👤 User Commands | 일반 유저용

These commands are for personal sky settings.
개인별 밤하늘 설정을 관리하는 명령어입니다.

| Command | Arguments | Permission | Description |
| :--- | :--- | :--- | :--- |
| `/sky on` | `[player]` | `sky.use` | Enables your night sky. (밤하늘 활성화) |
| `/sky off` | `[player]` | `sky.use` | Disables your night sky. (밤하늘 비활성화) |
| `/sky toggle` | `<type> [player]` | `sky.use` | Toggles specific elements (Stars, Moon, etc). (특정 요소 토글) |
| `/sky target set` | `<x> <z> [player]` | `sky.target` | Sets the compass star destination. (나침반 별 목적지 설정) |

*   **Tip**: In `target set`, you can use `~` for relative coordinates. 
    *   Example: `/sky target set ~100 ~-50` (Moves target 100 blocks X and -50 blocks Z from your current position).

---

## 👑 Admin Commands | 관리자용

Advanced commands for server management and customization.
서버 관리 및 커스터마이징을 위한 관리자 전용 명령어입니다.

### 🌙 Moon Customization (달 커스텀)
Change the moon's appearance in real-time for players.
플레이어의 달 외형을 실시간으로 변경합니다.

*   **`/sky moon color <target|all> <#hex>`**: Sets moon color. (색상 변경)
*   **`/sky moon scale <target|all> <value>`**: Sets moon size. (크기 변경)
*   **`/sky moon opacity <target|all> <0-255>`**: Sets moon transparency. (투명도 변경)

### ⚙️ System Management (시스템 관리)
*   **`/sky reload all`**: Reloads all config/lang files and refreshes everyone's sky. (전체 리로드)
*   **`/sky reload <player>`**: Refreshes the sky for a specific player. (특정 유저 리로드)
*   **`/sky addconst <player> <id>`**: Forces a constellation to appear for a player. (별자리 강제 적용)

### 📊 Benchmark & Debug (성능 측정)
*   **`/sky benchmark stats`**: Displays real-time packet counts in the action bar. (실시간 패킷 통계)
*   **`/sky benchmark stress`**: Starts a 5-minute heavy-load stress test. (5분 극한 스트레스 테스트)
*   **`/sky benchmark findbiomes`**: Automatically finds biome pairs for testing. (벤치마크용 바이옴 탐색)

---

## 🛡️ Permission Nodes | 권한 노드

| Node | Default | Description |
| :--- | :--- | :--- |
| `sky.use` | `true` | Basic access to `/sky on/off/toggle`. (기본 사용 권한) |
| `sky.home` | `true` | Allows seeing the Home-star (spawn point). (집 방향 별 노출 권한) |
| `sky.target` | `op` | Allows using the Compass-star (GPS). (나침반 별 사용 권한) |
| `sky.moon.custom` | `op` | Allows changing moon properties. (달 커스텀 권한) |
| `sky.admin` | `op` | Full access to reload and benchmark tools. (시스템 관리 권한) |
| `sky.constellation.*` | `op` | Permission to see all custom constellations. (모든 별자리 노출 권한) |

---

## 💡 Examples | 사용 예시

*   **Toggle background stars for yourself**:
    `/sky toggle stars`
*   **Change the moon to gold for everyone**:
    `/sky moon color all #FFD700`
*   **Set a goal 500 blocks away for a friend**:
    `/sky target set ~500 ~0 FriendName`

---

[**Back to Home**](Home) | [**Go to Configuration**](Configuration)