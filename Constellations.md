# 🖼️ Making Constellations | 별자리 제작 가이드

NabiSky allows you to project any PNG image into the night sky as a cluster of stars. 
나비 스카이는 PNG 이미지를 분석하여 밤하늘에 별자리 형태로 투영할 수 있는 혁신적인 기능을 제공합니다.

---

## 🚀 How to Create | 제작 방법

### 1. Prepare your Image (이미지 준비)
*   Create a PNG image with a **transparent background**.
    *   **투명 배경**을 가진 PNG 이미지를 준비하세요.
*   The star color in the sky will perfectly match the pixel colors in your image.
    *   밤하늘에 나타나는 별의 색상은 이미지의 픽셀 색상과 완벽하게 일치합니다.
*   Place the file in `/plugins/NabiSky/images/`. (e.g., `logo.png`)
    *   파일을 `/plugins/NabiSky/images/` 폴더에 넣으세요.

### 2. Register in config.yml (설정 등록)
Add your constellation settings under the `constellations:` section.
`config.yml`의 `constellations:` 섹션에 아래와 같이 설정을 추가하세요.

```yaml
constellations:
  server_logo:        # 고유 ID
    file: "logo"      # 파일명 (확장자 제외)
    yaw: 45           # 수평 위치 (0~360)
    pitch: 30         # 수직 높이 (-90~90)
    roll: 0           # 회전 각도
    scale: 3.0        # 크기 배율
    jitter: 0.2       # 무작위 흐트러짐 (자연스러움 추가)
    radius: 160       # 투영 거리
    icon: "✦"         # 별 모양 문자
    permission: ""    # 권한 (비워두면 모두에게 노출)
```

### 3. Reload (적용)
Type `/sky reload all` to see your constellation in the sky!
`/sky reload all`을 입력하면 밤하늘에 당신의 로고가 별자리로 나타납니다!

---

## 💡 Pro Tips | 꿀팁

*   **Resolution**: Small images (16x16에서 32x32) work best. High-resolution images will create too many star entities, which may affect client-side FPS.
    *   이미지 크기는 16x16에서 32x32 정도가 적당합니다. 너무 고해상도 이미지는 너무 많은 별을 생성하여 유저의 프레임(FPS)을 낮출 수 있습니다.
*   **Jitter**: Setting jitter to `0.1~0.3` makes the constellation look more like natural stars rather than a flat image.
    *   Jitter 값을 `0.1~0.3` 정도로 주면 인위적인 이미지 느낌이 아니라 자연스러운 별 무리처럼 보입니다.
*   **Permissions**: Give special constellations to VIPs using the `permission` field!
    *   `permission` 필드를 활용해 후원자나 특정 등급 유저에게만 특별한 성좌를 보여줄 수 있습니다.

---