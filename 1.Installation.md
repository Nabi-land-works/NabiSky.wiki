# 🟢 Installation Guide | 설치 가이드

This page will guide you through the process of installing **NabiSky**.
**NabiSky**를 서버에 설치하는 방법을 안내합니다.

---

## 📋 Requirements | 요구 사항

*   **Server Version**: Minecraft 1.20.1 - 1.21.x (Paper/Spigot)
*   **Java Version**: Java 21 or higher
*   **No Dependencies**: Works out of the box!
    *   추가적인 플러그인 설치가 필요하지 않습니다.

---

## 🚀 Installation Steps | 설치 단계

### 1. Plugin Setup (플러그인 설치)
1.  Download the `NabiSky.jar` file.
    *   `NabiSky.jar` 파일을 다운로드합니다.
2.  Place the file into your server's `/plugins/` folder.
    *   파일을 서버의 `/plugins/` 폴더에 넣습니다.
3.  Restart your server.
    *   서버를 재시작합니다.
4.  **NabiSky is enabled by default!** Once you join, you will see the stars immediately.
    *   **나비 스카이는 기본적으로 활성화되어 있습니다!** 서버 접속 즉시 아름다운 별들을 볼 수 있습니다.

### 2. Resource Pack (Optional but Recommended | 선택 사항)
While NabiSky works without a resource pack, using our **Core Shader Resource Pack** will significantly improve the visual experience.
나비 스카이는 리소스팩 없이도 작동하지만, 제공되는 **코어 셰이더 리소스팩**을 사용하면 훨씬 더 자연스러운 밤하늘을 즐길 수 있습니다.

*   **Without Resource Pack**: Stars may appear in front of clouds, mountains, or buildings.
    *   **리소스팩 미적용 시**: 별들이 구름, 지형, 건물 앞에 겹쳐서 보일 수 있습니다.
*   **With Resource Pack**: Stars are rendered at "infinity" depth, placed naturally behind clouds and distant terrain.
    *   **리소스팩 적용 시**: 셰이더가 별들을 무한한 거리로 밀어내어, 구름이나 지형 뒤에 자연스럽게 배치됩니다.

> 📥 **[Download NabiSky Resource Pack]** (Optional)

---

## 🎮 Basic Usage | 기본 사용법

NabiSky starts automatically, but you can control it with these commands:
나비 스카이는 자동으로 시작되지만, 다음 명령어로 제어할 수 있습니다:

*   `/sky off` - Disable the night sky for yourself. (밤하늘 끄기)
*   `/sky on` - Enable the night sky again. (밤하늘 켜기)
*   `/sky toggle <type>` - Toggle specific elements like stars or the moon. (특정 요소 토글)

---

## ⚙️ Configuration | 설정 확인

Check your `/plugins/NabiSky/` folder for customization:
설정을 변경하려면 다음 파일들을 확인하세요:

*   `config.yml`: Global settings and engine tuning.
*   `biome.yml`: Custom star colors for each biome.
*   `languages/`: Translation files for your locale.

---

## 🆘 Troubleshooting | 문제 해결

*   **I can't see any stars?**
    *   Make sure you are standing under an open sky (not indoors).
    *   Ensure you have the `sky.use` permission (granted by default).
*   **Stars are overlapping with my buildings?**
    *   This is a vanilla Minecraft depth limitation. Please apply the recommended **Core Shader Resource Pack** to fix this.

---

[**Back to Home**](Home) | [**Go to Configuration**](Configuration)