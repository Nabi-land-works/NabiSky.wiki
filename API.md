# 💻 Developer API & Placeholders | 개발자 API 및 플레이스홀더

NabiSky provides a powerful API for other plugins to interact with the night sky engine and a variety of Placeholders for your scoreboards and menus.
나비 스카이는 다른 플러그인이 엔진과 상호작용할 수 있는 강력한 API와 스코어보드/메뉴에서 사용할 수 있는 다양한 플레이스홀더를 제공합니다.

---

## 🛠️ PlaceholderAPI (PAPI)

Use these placeholders in any plugin that supports PlaceholderAPI (Scoreboards, Chat, Menus).
PlaceholderAPI를 지원하는 모든 플러그인에서 다음 변수들을 사용할 수 있습니다.

| Placeholder (변수) | Description (설명) | Return Value (반환값) |
| :--- | :--- | :--- |
| `%nabisky_enabled%` | Sky engine active status. (엔진 활성화 여부) | `true` / `false` |
| `%nabisky_status%` | Current engine status string. (현재 엔진 상태) | `Active` / `Disabled` |
| `%nabisky_moon_color%` | Current hex color of the moon. (현재 달 색상) | `#FFD700` |
| `%nabisky_moon_scale%` | Current scale of the moon. (현재 달 크기) | `120.0` / `Default` |
| `%nabisky_moon_opacity%` | Current alpha of the moon. (현재 달 투명도) | `0 ~ 255` |
| `%nabisky_stars_enabled%` | Background stars toggle status. (배경 별 활성화 여부) | `true` / `false` |
| `%nabisky_is_<feature>%` | Check specific feature status. (특정 기능 활성 확인) | `true` / `false` |

*   **Example**: `%nabisky_is_north_star%` checks if the North Star is visible for the player.

---

## 🏗️ Java API

To use the API, add the NabiSky.jar as a dependency in your project.
API를 사용하려면 `NabiSky.jar` 파일을 프로젝트의 의존성(Dependency)으로 추가하세요.

### Gradle Setup
```gradle
dependencies {
    compileOnly files('libs/NabiSky.jar')
}
```

### Accessing the API
All major features can be accessed via the static `NabiSkyAPI` class.
모든 주요 기능은 `NabiSkyAPI` 클래스를 통해 정적(Static)으로 접근할 수 있습니다.

```java
import org.land.eidos.celestial.api.NabiSkyAPI;

// 1. Change moon color for a player (달 색상 변경)
NabiSkyAPI.setMoonColor(player, TextColor.color(0xFFD700));

// 2. Trigger a shooting star for a specific player (별똥별 트리거)
NabiSkyAPI.triggerShootingStar(player);

// 3. Set a custom destination for the compass star (나침반 별 목적지 설정)
NabiSkyAPI.setCompassLocation(player, targetLocation);

// 4. Toggle specific features (특정 기능 토글)
NabiSkyAPI.setFeatureEnabled(player, CelestialFeature.STARS, false);

// 5. Global control (전체 엔진 제어)
NabiSkyAPI.setSkyEnabled(player, true);
```

---

## 🌟 API Method Overview | 주요 메서드 요약

| Method | Description |
| :--- | :--- |
| `setSkyEnabled(Player, boolean)` | Globally enables or disables the engine for a player. |
| `setMoonColor(Player, TextColor)` | Changes the moon color in real-time. |
| `setMoonScale(Player, float)` | Resizes the moon for the player. |
| `setMoonOpacity(Player, int)` | Sets the moon's transparency (0-255). |
| `setHomeLocation(Player, Location)` | Updates the tracking point for the Home Star. |
| `setCompassLocation(Player, Location)` | Updates the destination for the Compass Star. |
| `triggerShootingStar(Player)` | Immediately spawns a cinematic shooting star for the player. |
| `reloadSky(Player)` | Forces a full refresh and re-spawn of all sky elements. |

---

## 💡 Developer Use Cases | 활용 사례

*   **VIP Rewards**: Grant special moon colors or unique constellations as a donator perk.
    *   후원자 혜택으로 특별한 달 색상이나 고유한 별자리를 제공할 수 있습니다.
*   **Quest Tracking**: Use the Compass Star to lead players toward their next quest objective.
    *   나침반 별을 사용하여 플레이어를 퀘스트 목적지로 안내할 수 있습니다.
*   **Events**: Trigger meteor showers (`triggerShootingStar`) during server-wide festivals.
    *   서버 축제 기간 동안 별똥별을 대량으로 떨어뜨리는 연출이 가능합니다.

---

[**Back to Home**](Home) | [**View Commands**](Commands)
