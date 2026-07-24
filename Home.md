# 🌌 NabiSky - 당신의 서버에 수놓는 가장 가벼운 우주

NabiSky는 마인크래프트 서버에 평범한 배경이 아닌, 아름답고 특별한 우주를 선사하는 고성능 천체 플러그인입니다. 단순히 시각적 효과를 추가하는 것을 넘어, 서버 성능에 미치는 영향을 최소화하면서도 유저들에게 잊지 못할 밤하늘의 경험을 제공합니다.

---

## ✨ 나비 스카이 소개

나비 스카이는 서버의 분위기를 바꿔줄 특별한 별들을 추가합니다. 대부분의 별들은 커스터마이징이 가능하며, 서버의 운영 방향에 맞춰 두 가지 에디션을 선택할 수 있습니다.

*   **Lite 에디션**: 100개가 넘는 추가적인 기본 배경 별, 밤하늘을 가로지르는 별똥별, 방향의 기준이 되는 북극성, 그리고 리소스팩과 연동되는 커스텀 태양/달, 그리고 길잡이 별(집/목적지 추적), 그리고 하늘의 색상 필터를 제공합니다.
*   **Pro 에디션**: 라이트의 모든 기능을 포함하며, 이미지 투영 기능을 통해 서버 로고나 원하는 PNG 이미지를 밤하늘에 별자리로 띄울 수 있는 기능을 제공합니다.

### 🎨 상상해 보세요
플레이어가 위치한 바이옴에 따라 별들의 색상이 실시간으로 변하고, 잔상이 가득한 별똥별이 떨어지며, 우리 서버만의 문양이 새겨진 날마다 달라지는 태양/달이 떠 있는 서버. 특정 지역에 들어서면 하늘의 색상이 달라지는 서버. 일반적인 서버에서는 결코 볼 수 없는 이 연출은 유저들에게 특별한 몰입감을 선사할 겁니다.

커스텀 달은 리소스팩을 사용하여 고화질 이미지를 띄울 수 있을 뿐만 아니라, 서버 내에서 색상, 시간, 이미지를 다른 달로 변경할 수 있는 강력한 제어 기능을 갖추고 있습니다.

---

## ⚡최적화 기술

나비 스카이의 핵심 철학은 성능과의 타협 없는 비주얼입니다. 아무리 화려한 하늘이라도 서버에 렉을 유발한다면 의미가 없습니다. 나비 스카이는 이를 위해 많은 최적화에 도전했습니다.

*   **비동기 렌더링 엔진 (Async Engine)**: 모든 행렬 연산과 패킷 생성 로직을 서버 메인 스레드에서 완전히 분리하여 **비동기(Async) 루프**에서 처리합니다. 서버의 TPS(틱 속도)에 영향이 거의 없습니다.
*   **지연 연산 (Lazy Evaluation)**: 플레이어의 시야 밖에 있는 별들은 계산조차 수행하지 않는, 변하지 않아야 할 별은 업데이트 하지 않는 스마트 컬링 시스템을 갖추고 있습니다.
*   **증명된 수치**: 21명의 유저(봇 20명, 플레이어 1명, 별 1인당 1500개 기준)가 격렬하게 활동하는 환경에서 **점유율 0.5% 내외**를 유지하는 압도적인 퍼포먼스를 5분 스파 벤치마크로 증명했습니다.

---

## 📸 스크린샷 (Screenshots)

<img width="854" height="480" alt="2026-06-06_00 41 43" src="https://github.com/user-attachments/assets/26115282-4783-4e28-97d5-976da3610f28" />

>*숲 속의 따뜻한 녹색 별빛*


<img width="854" height="480" alt="2026-06-06_00 42 32" src="https://github.com/user-attachments/assets/d417cbe2-0dde-4dcf-bd4f-3d50dbebfc5d" />

>*차가운 바다의 별빛*


<img width="854" height="480" alt="2026-06-06_00 45 13" src="https://github.com/user-attachments/assets/d8683dd6-22a6-4c14-884d-7ba40d074885" />

> *하늘의 별자리 (Pro 버전에서만 지원)*

<img width="854" height="480" alt="2026-07-20_18 43 48" src="https://github.com/user-attachments/assets/229b7d69-6b86-4d39-b2c7-de03dca78261" />

>*보라색 하늘과 커스텀 달*

https://github.com/user-attachments/assets/44703bee-e3a9-4d4e-9011-416c8ec4067a

> *마우스로 배치가 가능한 사과 별자리 (Pro 버전에서만 지원)*


---

## 📖 Documentation | 문서 목차

| Category (분류) | Documentation Links (문서 링크) |
| :--- | :--- |
| **Getting Started** | 🟢 [Installation (설치)](1.Installation) \| [Permissions (권한)](Permissions) |
| **Configuration** | ⚙️ [Main Config (기본 설정)](Configuration) \| [Star Colors (바이옴 색상)](Biomes) |
| **Features** | 🖼️ [Making Constellations (별자리 제작)](Constellations) \| 🌙 [Custom Moon (커스텀 달)](Moon) |
| **Commands** | 🎮 [Command List (명령어)](Commands) |

---

## 🆘 기술 지원 (Support)

*https://github.com/Nabi-land-works/NabiSky/issues*

---

[**BuiltByBit에서 구매하기**] | [**공식 GitHub 저장소**]