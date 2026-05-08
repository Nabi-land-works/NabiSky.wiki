# 🌙 Custom Moon | 커스텀 달 설정 가이드

NabiSky goes beyond the default Minecraft moon. You can use **Resource Packs** to display high-quality custom moon textures with full control over scale, color, and opacity.
나비 스카이는 기본 달을 넘어, **리소스팩**을 연동하여 고화질 커스텀 달을 구현할 수 있게 해줍니다. 크기, 색상, 투명도를 자유롭게 조절하세요.

---

## 🎨 Resource Pack Integration | 리소스팩 연동

To use a custom moon, you need to map images to font characters in your resource pack.
커스텀 달을 사용하려면 리소스팩의 폰트 설정을 통해 특정 문자에 이미지를 매핑해야 합니다.

1.  Add your moon textures to the resource pack as font icons.
    *   달 이미지를 리소스팩의 폰트 아이콘으로 추가하세요.
2.  Assign unicode values (e.g., `\ue001` to `\ue008` for 8 phases).
    *   8단계 위상에 맞춰 유니코드 값을 할당하세요.

---

## ⚙️ Configuration | 설정법

Update the `moon:` section in your `config.yml`.
`config.yml`의 `moon:` 섹션을 수정하여 적용합니다.

```yaml
moon:
  enabled: true
  color: "#FFFFFF"          # 기본 색상
  scale: 100.0              # 달의 크기
  radius-multiplier: 2.0    # 궤도 거리 배율 (멀어질수록 작게 보임)
  phases:                   # 8단계 위상 문자 (리소스팩 유니코드)
    - "\ue001" # Full Moon (보름달)
    - "\ue002"
    - "\ue003"
    - "\ue004" # New Moon (그믐달)
    - "\ue005"
    - "\ue006"
    - "\ue007"
    - "\ue008"
```

---

## 🎮 Real-time Control | 실시간 제어

You can change the moon's appearance for specific players or everyone instantly via commands or API.
명령어나 API를 통해 특정 유저나 전체 유저의 달 외형을 즉시 바꿀 수 있습니다.

*   **Commands**:
    *   `/sky moon color all #FFD700` (Make the moon golden for everyone)
    *   `/sky moon opacity <player> 128` (Make the moon semi-transparent)
    *   `/sky moon scale <player> 150` (Make the moon giant)

*   **Visual Benefits**:
    *   **Transparency**: Lowering the opacity makes the moon look like a ghostly, mystical celestial body.
        *   투명도를 낮추면 신비롭고 몽환적인 달을 연출할 수 있습니다.
    *   **Perfect Sync**: The custom moon rotates and changes phases exactly in sync with Minecraft's world time.
        *   커스텀 달은 마인크래프트 월드 시간과 완벽하게 동기화되어 회전하고 위상이 변합니다.

---

[**Back to Home**](Home) | [**View Commands**](Commands)