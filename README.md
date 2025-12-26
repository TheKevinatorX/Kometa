<h1 align="center">🎬 Kometa Configuration</h1>
<p align="center"><strong>Clean libraries. Clear information.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Kometa-Metadata%20Manager-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Plex-Compatible-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Docker-Supported-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/YAML-Configuration-CB171E?style=for-the-badge" />
</p>

---

This Kometa configuration enhances **Plex Movie and TV Show** libraries with useful poster overlays and automatic collections.

---

## 📌 Overview

This Kometa setup focuses on:

- Minimal and informative overlays for Movies and TV Shows
- Automatically generating **collections** based on:
  - Streaming services
  - Content ratings
- Clean poster artwork

---

## 🎞 Overlays

### 🎬 Movies

Movies will have the following overlays:

- **Resolution** (4K, 1080p, etc.)
- **IMDb Rating**
- **Runtime** (H:M)

---

### 📺 TV Shows

TV Show libraries will have these overlays:

- **Resolution**
- **IMDb Rating**
- **Show Status**
  - Streaming
  - Returning
  - Finished
  - Canceled

---

## 📸 Screenshots

#### <p align="center"> **Movie Overlays**

![Movie Overlays](/assets/Kometa-Movie-Overlays.png)

#### <p align="center"> **TV Show Overlays**

![TV Show Overlays](/assets/Kometa-Show-Overlays.png)

---

## 📦 Collections

This configuration generates collections for Movies and TV Shows based on:

### 🎥 Streaming Services

Titles released by the same streaming platform are grouped in a single collection.

Examples:

- Netflix
- Amazon Prime Video
- Disney+
- Apple TV+

### 🔞 Content Ratings

Titles are also grouped by content rating.

Examples:

- G
- PG
- PG-13
- R
- TV-MA

---

## 📸 Collection Screenshots

#### <p align="center"> **Movies and TV Show Collections**

![Movies and TV Show Collections](/assets/Kometa-Collections.png)

---

## 📋 Prerequisites

Before using this configuration, you should already have:

- A working **Plex Media Server**.
- Kometa installed (Docker or native).
- Plex libraries already created and all media scanned.

> [!NOTE]
> This repository is intended for users who already have Kometa installed. If you don't, visit the [Kometa Wiki](https://kometa.wiki/).

---

## ⚙️ Setup Instructions

Below are the steps to apply this configuration:

1. **Clone this repository**

   ```bash
   git clone https://github.com/TheKevinatorX/Kometa.git
   ```

2. **Configure your environment**
   - Open the `env.sample` [file](/env.sample).
   - Enter the appropriate values for your setup.

> [!NOTE]
> Only `KOMETA_PLEXTOKEN` and `KOMETA_TMDBAPI` are required.

3. **Rename the file**
   ```bash
   mv env.sample .env
   ```

> [!IMPORTANT]
> ⚠️ **Do not commit this file to GitHub**

4. **Redeploy Kometa**
   - Restart or redeploy your Kometa container.
   - Review the Kometa container logs to confirm overlays and collections are applied correctly.
     - Alternatively, test Kometa against a small library first and verify results before applying it to your main Plex libraries.

---

## 📁 Repository Structure

```text
.
├── assets/
│   ├── Kometa-Movie-Overlays.png
│   ├── Kometa-Collections.png
│   ├── Kometa-Show-Overlays.png
│   └── Kometa-Logo.png
│
├── overlays/
│   ├── fonts/
│   │   └── AvenirNextLTPro-Bold.ttf
│   ├── images/
│   │   ├── audience_score_high.png
│   │   ├── audience_score_low.png
│   │   ├── audience_score_mid.png
│   │   └── gradient.png
│   ├── gradient_code.yml
│   └── rating_code.yml
│
├── config.yml
└── env.sample
```

## 🔗 Useful Resources

- [Kometa Wiki](https://kometa.wiki/)
- [Kometa Github](https://github.com/Kometa-Team/Kometa)
- [Kometa Discord](https://discord.gg/NfH6mGFuAB)
- [Plex Media Server - Discord](https://discord.gg/3gjmQeTh)
- [Plex Media Server - Download](https://www.plex.tv/media-server-downloads/)
- [Plex Media Server - Installation](https://support.plex.tv/articles/200288586-installation/)

---

### 📝 License

This configuration is provided as-is for personal use. Please respect the licenses and terms of Kometa, Plex, and all metadata providers. See [LICENSE](LICENSE) for details.

---
