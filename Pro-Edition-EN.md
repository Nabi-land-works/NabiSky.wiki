# ✨ NabiSky Pro Edition Features

The **NabiSky Pro Edition** provides powerful tools that go beyond a simple night sky, allowing you to weave your server's brand and unique identity directly into the heavens.

---

## 🖼️ Image-to-Constellation Engine

An innovative feature that projects your custom PNG images into actual constellations in the night sky.

### 1. Zero-Config System
Administrators no longer need to manually construct configuration files.
* **How it works**: Simply drop a PNG file into the `/plugins/NabiSky/images/` folder and reload the server. The engine identifies the image and **automatically generates a corresponding configuration (.yml) file** in the `/constellations/` folder.
* **Instant Projection**: The constellation is projected into the night sky with default values the moment the config file is created.

### 2. Detailed Customization
In the auto-generated `.yml` file for each constellation, you can adjust the following in real-time:
* **Coordinates & Rotation**: Fine-tune Yaw, Pitch, and Roll to position the constellation exactly where you want it in the sky.
* **Pattern Scaling**: Adjust the overall size of the constellation or the spacing between individual star pixels.
* **Per-Permission Visibility**: Set specific constellations to be visible only to users with certain permissions.

---

## ⚓ Landmark System (Astral Anchors)

This feature allows you to **permanently fix a constellation to specific coordinates** in your world, rather than having it follow the player.

### 1. Physical Beacons
* Install an anchor at a specific coordinate to lock a constellation to that location.
* **Visibility Range**: As players approach the area, the constellation provides a cinematic experience by **fading in** and expanding from a single point.

### 2. Social Sharing
* **Automatic Exposure**: All players entering the vicinity of an anchor will see the constellation without needing any extra configuration.
* **Landmarks**: Serves as a visual beacon (e.g., "The constellation marks our town"), significantly increasing immersion for Skyblock or RPG servers.

---

## 🛠️ Live Interactive Editor

Design the night sky using only your **mouse and scroll wheel** instead of typing commands or editing numeric values.

* **View Sync**: The constellation follows your mouse crosshair in real-time, making it easy to lock in the perfect position.
* **Intuitive Controls**:
    * **Scroll Wheel**: Adjust the overall size of the constellation pattern.
    * **F Key + Scroll**: Adjust the thickness (glow) of individual star particles.
    * **Shift + Scroll**: Rotate the constellation in place.
* **Concurrent Visuals**: Admins can edit constellations, and the changes are animated in real-time for nearby players to see.

---

## 🎁 Collection & Catalog System

Provides new incentives for players to engage with your content.

* **Constellation Unlockers**: Reward players with items that unlock specific constellations.
* **My Catalog (`/sky catalog`)**: Allows players to view their unlocked list, select their favorite design, and position it above them for the night.

---

### 🛡️ Pro-Exclusive Permission Nodes

| Permission | Description |
| :--- | :--- |
| `nabi.sky.admin` | Access to anchor creation/deletion and all editor features. |
| `nabi.sky.menu` | Access to open the Constellation Catalog and equip designs. |
| `nabi.sky.constellation.*` | Master permission to view all custom images registered on the server. |

---

[**Back to Home**](Home) | [**Configuration Guide**](2.Configuration-EN) | [**Commands List**](3.Commands-EN)