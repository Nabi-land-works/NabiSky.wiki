# 🌌 NabiSky - The Lightest Universe for Your Server

NabiSky is a high-performance celestial plugin that grants your Minecraft server a beautiful, extraordinary cosmos rather than a plain background. Going beyond simple visual effects, it provides an unforgettable night sky experience while keeping the impact on server performance to an absolute minimum.

---

## ✨ Introduction

NabiSky adds special stars to transform the atmosphere of your server. Most elements are highly customizable, and you can choose between two editions depending on your server's needs:

* **Lite Edition**: Provides over 100 additional ambient stars, shooting stars streaking across the night, a North Star for orientation, a resource pack-compatible custom moon, and Compass/Home stars for tracking locations.
* **Pro Edition**: Includes all features from the Lite edition, plus an Image Projection engine that allows you to project your server logo or any custom PNG image as a constellation in the night sky.

### 🎨 Imagine
Imagine a server where the colors of the stars shift in real-time based on the biome a player is standing in, shooting stars with vivid trails cascade across the horizon, and a custom-designed moon bearing your server's emblem rises at night. This level of immersion, rarely seen on typical servers, will leave a lasting impression on your players.

The custom moon system not only supports high-definition textures via resource packs but also features powerful control settings to adjust color, phase timing, and moon texture sets in real-time.

---

## ⚡ Optimization Technology

NabiSky’s core philosophy is visuals without sacrificing performance. A stunning sky is meaningless if it induces server lag. NabiSky achieves its performance through rigorous engineering:

* **Async Rendering Engine**: All matrix calculations and packet generation logic are completely separated from the server's main thread and processed in an **asynchronous loop**, ensuring almost zero impact on server TPS (Ticks Per Second).
* **Lazy Evaluation**: Features a smart culling system that skips calculations for stars outside a player's field of view and avoids updating stars that do not need to change.
* **Proven Benchmarks**: Proven performance that maintains around **0.5% CPU utilization** in an environment with 21 active users (20 bots, 1 player, 1500 stars per player), as verified through actual stress testing.

---

## 📸 Screenshots

<img width="854" height="480" alt="2026-06-06_00 41 43" src="https://github.com/user-attachments/assets/26115282-4783-4e28-97d5-976da3610f28" />

> *Warm green starlight in the forest*

<img width="854" height="480" alt="2026-06-06_00 42 32" src="https://github.com/user-attachments/assets/d417cbe2-0dde-4dcf-bd4f-3d50dbebfc5d" />

> *Cool starlight over the ocean*

<img width="854" height="480" alt="2026-06-06_00 45 13" src="https://github.com/user-attachments/assets/d8683dd6-22a6-4c14-884d-7ba40d074885" />

> *Apple constellation floating in the sky (Pro version exclusive)*

---

## 📖 Documentation

| Category | Documentation Links |
| :--- | :--- |
| **Getting Started** | 🟢 [Installation](1.Installation-EN) | [Permissions](Permissions-EN) |
| **Configuration** | ⚙️ [Main Config](2.Configuration-EN) | [Star Colors](Biomes) |
| **Features** | 🖼️ [Making Constellations](5.Constellations-(Pro)-EN) | 🌙 [Custom Moon](4.Moon-EN) |
| **Commands** | 🎮 [Command List](3.Commands-EN) |

---

## 🆘 Technical Support

*https://github.com/Nabi-land-works/NabiSky/issues*

---

[**Purchase on BuiltByBit**] | [**Official GitHub Repository**]