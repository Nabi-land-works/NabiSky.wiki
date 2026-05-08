# ⚙️ Configuration | 설정 가이드

This page explains all the options available in **NabiSky**.
**NabiSky**의 모든 설정 옵션에 대해 설명합니다.

---

## 📂 File Locations | 파일 위치
All configuration files are located in `/plugins/NabiSky/`.
모든 설정 파일은 `/plugins/NabiSky/` 폴더에 생성됩니다.

*   `config.yml`: Main engine and celestial settings. (메인 엔진 및 천체 설정)
*   `biome.yml`: Biome-specific star colors. (바이옴별 별 색상)
*   `languages/`: Translation files. (번역 파일)
*   `images/`: Put your constellation PNGs here. (별자리용 PNG 폴더)

---

## 🛠️ Main Config (config.yml)

### 1. General & Storage (일반 및 저장소)
*   **`settings.sky-type`**: The shape of the star distribution. (별의 배치 형태)
    *   `SPHERE`: Full sphere (전체 구형)
    *   `HALF_DOME`: Upper hemisphere (반구형)
    *   `PLANE`: Flat ceiling (평면형)
    *   `HYBRID`: Natural mix (하이브리드)
*   **`storage.type`**: Data save method. Use `MYSQL` for networks. (저장 방식. 대형 서버는 MYSQL 권장)

### 2. Background Stars (배경 별)
Controls the density and movement of the stars.
별의 밀도와 움직임을 조절합니다.

*   **`count`**: Number of stars (e.g., 600). Too high may affect network. (별의 개수)
*   **`use-biome-color`**: Whether stars follow `biome.yml`. (바이옴 색상 연동 여부)
*   **`min/max-scale`**: Random size range of stars. (별 크기 범위)
*   **`twinkle`**: Enable shimmering effect. (반짝임 효과)

### 3. Custom Moon (달 설정)
Customize the moon's appearance using resource pack characters.
리소스팩 문자를 활용해 달의 외형을 커스텀합니다.

*   **`phases`**: List of 8 unicode characters for moon phases. (8단계 달 위상 문자)
    *   *Tip*: Use `\ue001` format for custom icons from your resource pack.
*   **`radius-multiplier`**: How far the moon is from the player. (달의 궤도 반경 배율)

### 4. Shooting Stars & Special Stars (별똥별 및 특수 별)
*   **`shooting-star.chance`**: Spawn probability per second. (초당 발생 확률)
*   **`special-stars`**: Features like the North Star or Navigation stars.
    *   `home-star`: Tracks player's spawn point. (집 위치 추적)
    *   `compass-star`: Tracks custom destinations. (나침반 목적지 추적)

### 5. Constellations (별자리)
Project PNG images onto the sky!
PNG 이미지를 밤하늘에 투영합니다.

| Option | Description |
| :--- | :--- |
| `file` | PNG filename in `/images/` (without .png). |
| `yaw / pitch / roll` | Position and rotation in the sky. (하늘에서의 위치와 회전) |
| `scale` | Size of the constellation. (별자리 크기) |
| `jitter` | Randomness of star placement. (무작위 흐트러짐) |
| `radius` | Projection distance. (투영 거리) |

---

## 🎨 Biome Colors (biome.yml)

This file defines the base color of stars for each biome when `use-biome-color` is enabled.
`use-biome-color`가 켜져 있을 때 각 바이옴에서 별이 가질 색상을 정의합니다.

```yaml
# Example biome.yml
colors:
  DEFAULT: "#FFD580"      # Base color (기본 색상)
  minecraft:plains: "#FFF0E0"
  minecraft:desert: "#FFFACD" # Desert sky feels warmer (따뜻한 느낌)
  minecraft:ice_spikes: "#E0FFFF" # Cold blue for icy biomes (시원한 느낌)
```

*   **Colors**: Use HEX format (e.g., `#RRGGBB`).
*   **Interpolation**: NabiSky automatically smooths the color transition as you move between biomes.
    *   나비 스카이는 바이옴 이동 시 색상을 실시간으로 부드럽게 보간(Lerp)합니다.

---

## 🔄 Applying Changes | 설정 적용

To apply changes without restarting the server:
서버 재시작 없이 설정을 적용하려면 다음 명령어를 사용하세요:

1.  Save the file. (파일을 저장합니다.)
2.  Type `/sky reload all`. (`/sky reload all`을 입력합니다.)
3.  The sky will refresh for all online players. (모든 유저의 밤하늘이 즉시 갱신됩니다.)

---

[**Back to Home**](Home) | [**Go to Commands**](Commands)
```