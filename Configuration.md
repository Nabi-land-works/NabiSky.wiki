# ⚙️ Configuration | 설정 가이드

### 1. Main Config (`config.yml`)
Configure the core engine and celestial elements.
엔진의 핵심 성능과 천체 요소들을 설정합니다.

*   **settings**: Overall engine type (HYBRID recommended).
*   **stars**: Adjust star count (default 600), icon, and twinkle effects.
*   **moon**: Settings for moon scale, default color, and orbital radius.
*   **shooting-star**: Adjust the spawn chance and tail length.
*   **special-stars**: Settings for North Star, Home Star, and Compass Star.

### 2. Biome Star Colors (`biome.yml`)
NabiSky allows stars to change colors based on the biome.
바이옴별로 별의 색상을 커스텀할 수 있습니다.

```yaml
# biome.yml example
colors:
  PLAINS: "#FFF0E0"
  DESERT: "#FFFACD"
  DEEP_DARK: "#2C2C54"
  DEFAULT: "#FFD580" # Used for unlisted biomes
Colors use HEX codes (#RRGGBB).
Changes are applied smoothly via real-time interpolation. (실시간 보간을 통해 부드럽게 변합니다.)
[Back to Home](https://www.google.com/url?sa=E&q=Home)