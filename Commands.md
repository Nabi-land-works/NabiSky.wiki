# 🎮 Commands & Permissions | 명령어와 권한

NabiSky uses an advanced command system that supports **target players**, **global actions (all)**, and **relative coordinates (~)**.
나비 스카이는 **대상 지정**, **전체 적용(all)**, **상대 좌표(~)**를 지원하는 고도화된 명령어 시스템을 사용합니다.

---

## 👤 User Commands | 일반 유저용

These commands are for personal sky settings.
개인별 밤하늘 설정을 관리하는 명령어입니다.

| Command | Arguments | Permission | Description |
| :--- | :--- | :--- | :--- |
| `/sky menu` | - | `nabi.sky.menu` | Opens the settings GUI. (설정 GUI 열기) |
| `/sky on` | `[player]` | `nabi.sky.use` | Enables the night sky. (밤하늘 활성화) |
| `/sky off` | `[player]` | `nabi.sky.use` | Disables the night sky. (밤하늘 비활성화) |
| `/sky toggle` | `<type> [player]` | `nabi.sky.use` | Toggles specific elements. (특정 요소 토글) |
| `/sky target set` | `<x> <z> [player]` | `nabi.sky.target` | Sets the compass destination. (나침반 별 목적지 설정) |

*   **Tip**: Admins can use `[player]` to change settings for others. Regular users can only use these for themselves.
    *   관리자는 `[player]` 인자를 넣어 타인의 설정을 바꿀 수 있으며, 일반 유저는 본인에게만 적용됩니다.
*   **Relative Coords**: Use `~` for relative positions (e.g., `/sky target set ~100 ~-50`).

---

## 👑 Admin Commands | 관리자용

Advanced commands for server management.
서버 관리 및 커스터마이징을 위한 관리자 전용 명령어입니다.

### 🌙 Moon Customization (달 커스텀)
Change the moon's appearance for specific players or the entire server.
플레이어의 달 외형을 실시간으로 변경합니다.

*   **`/sky moon color <target|all> <#hex>`**: Sets moon color. (색상 변경)
*   **`/sky moon scale <target|all> <value>`**: Sets moon size. (크기 변경)
*   **`/sky moon opacity <target|all> <0-255>`**: Sets moon transparency. (투명도 변경)

### ⚙️ System Management (시스템 관리)
*   **`/sky reload all`**: Reloads all config/lang files and refreshes everyone's sky. (전체 리로드)
*   **`/sky reload <player>`**: Refreshes the sky for a specific player. (특정 유저 리로드)
*   **`/sky addconst <player> <id>`**: Forces a constellation to appear for a player. (별자리 강제 적용)

### 📊 Benchmark & Debug (성능 측정)
*   **`/sky benchmark <stats|stress|findbiomes>`**: Advanced tools for performance monitoring.
    *   시스템 부하 측정 및 실시간 패킷 통계 확인을 위한 도구입니다.

---

## 🛡️ Permission Nodes | 권한 노드

| Node | Default | Description |
| :--- | :--- | :--- |
| `nabi.sky.use` | `true` | Access to `/sky on/off/toggle`. (기본 사용 권한) |
| `nabi.sky.menu` | `true` | Access to the GUI menu. (설정 메뉴 사용 권한) |
| `nabi.sky.home` | `true` | Allows seeing the Home-star. (집 방향 별 노출 권한) |
| `nabi.sky.shootingstar` | `true` | Allows seeing shooting stars. (별똥별 노출 권한) |
| `nabi.sky.target` | `op` | Allows using the Compass-star. (나침반 별 사용 권한) |
| `nabi.sky.moon.custom` | `op` | Allows changing moon properties. (달 커스텀 권한) |
| `nabi.sky.admin` | `op` | Full access to reload and admin tools. (시스템 관리 권한) |
| `nabi.sky.constellation.*` | `op` | Permission to see all constellations. (모든 별자리 노출 권한) |

---

## 💡 Examples | 사용 예시

*   **Open the settings menu**:
    `/sky menu`
*   **Change the moon to gold for everyone**:
    `/sky moon color all #FFD700`
*   **Toggle stars for a specific player (Admin)**:
    `/sky toggle stars PlayerName`

---

[**Back to Home**](Home) | [**Go to Configuration**](Configuration)