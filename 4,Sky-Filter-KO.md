---

# 🌫️ 하늘 필터 시스템 (Celestial Filter)

**"별빛은 선명하게, 하늘 색은 웅장하게. 서버의 하늘 색깔마저 디자인하세요."**

하늘 필터 시스템은 서버의 특정 상황(보스전, 이벤트, 바이옴 진입 등)에 맞춰 밤하늘 전체의 색감과 밀도를 실시간으로 조절하는 기능입니다. 나비 스카이만의 전용 셰이더를 통해 별들이 필터 위에서 더욱 초롱초롱하게 빛나는 분위기를 선사합니다.

<img width="854" height="480" alt="2026-07-20_18 43 48" src="https://github.com/user-attachments/assets/3018ad13-821c-48e1-be2a-e4c5f122725c" />

커스텀 달과 별자리, 그리고 보라색 하늘 아래에서. 

---

### ⚠️ 사용 전 주의사항 (중요!)
나비 스카이의 필터는 마인크래프트의 기본 하늘 위에 **반투명한 색상을 덧칠하는 '오버레이(Overlay)' 방식**입니다.
*   **색상 혼합**: 필터 색상은 현재 시간대의 마인크래프트 기본 하늘색과 섞여서 보입니다. (예: 파란 낮 하늘 + 빨간 필터 = 보라색 느낌)
*   **의도한 색상 얻기**: 완벽하게 의도한 색상을 내고 싶다면, 필터의 **밀도(Density)**를 높게 설정하거나 밤 시간대를 활용하는 것이 좋습니다. 하지만 진한 색상으로 밀도를 높게 설정하면 유저의 눈이 아플 수 있으니 주의 하세요.

---

## ✨ 주요 특징

1.  **하늘의 색상 만들기**: 하늘에 색상을 부여할 수 있습니다. 원한다면 반투명하게, 혹은 진하게 설정할 수 있습니다.
2.  **부드러운 화면 전환 (Fade In/Out)**: 필터가 적용되거나 해제될 때 화면이 툭 끊기지 않습니다. 설정된 속도에 따라 색상이 서서히 차오르거나 빠져나갑니다.
3.  **실시간 수치 조절**: 미리 정해진 프리셋 외에도, 명령어를 통해 현재 적용된 필터의 색상과 진하기를 즉석에서 수정할 수 있습니다.

---

## 사용 예시

https://github.com/user-attachments/assets/057337ef-0e24-4171-a025-66dc0b1edcd5

---

## ⚙️ 설정 가이드 (Configuration)

필터 설정은 `filter.yml`의 **프리셋(Presets)** 섹션에서 관리합니다.

```yaml
# 대기 필터 설정 예시
# Global fade speed for filter transitions.
fadeSpeed: 2.0
colorStep: 2.0

# Filter Presets
presets:
  pitch_black:
    color: '#050505'
    density: 240
  blood_red:
    color: '#660000'
    density: 220
  abyss_blue:
    color: '#001133'
    density: 220
  sunset_glow:
    color: '#FF4500'
    density: 80
  void_purple:
    color: '#1A0033'
    density: 250
  golden_divine:
    color: '#FFD700'
    density: 60
  toxic_gas:
    color: '#224400'
    density: 140

```

---

## 🎮 필터 제어 명령어 (Commands)

관리자는 명령어를 통해 모든 유저의 대기 상태를 실시간으로 바꿀 수 있습니다.

*   **`/sky filter apply <프리셋ID> <target|all>`**
    *   특정 프리셋 필터를 즉시 적용합니다.
    *   *예시*: `/sky filter apply blood_red all`
*   **`/sky filter clear <target|all>`**
    *   적용된 필터를 제거하고 원래의 맑은 하늘로 되돌립니다. (서서히 사라지는 연출 적용)
*   **`/sky filter edit <color|density/reset> <값> [target|all]`**
    *   프리셋을 수정하지 않고 현재 화면의 필터 수치를 실시간으로 미세 조정합니다.

---

### 📸 연출 예시 (Atmospheric Effects)

*   **블러드 문 하이라이트**: 핏빛 안개가 하늘을 뒤덮지만, 그 사이로 나비 스카이의 별들은 여전히 밝게 빛납니다.

*   **심해/공허의 안개**: 짙은 보라색 혹은 검은색 필터를 사용하여 유저에게 압박감을 주는 연출이 가능합니다.

*   **시네마틱 페이드**: 필터가 적용될 때 갑자기 바뀌지 않고, 안개가 피어오르듯 서서히 농도가 짙어지는 부드러운 전환을 지원합니다.

[**위키 홈으로**](Home) | [**천체 시스템 가이드**](Celestial) | [**명령어 가이드**](Commands)

---