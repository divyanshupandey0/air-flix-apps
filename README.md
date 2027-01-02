<div align="center">

<img src="docs/images/airflix-logo.webp" alt="AirFlix Logo" width="160">

# AIRFLIX

### *"Your Entertainment, Your Way."*

**A Modern, Dark-Themed Android Media Discovery, Live TV & Playback Application**

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/divyanshupandey0/air-flix-apps/releases/latest)
[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Latest Release](https://img.shields.io/github/v/release/divyanshupandey0/air-flix-apps?style=for-the-badge&logo=github&color=E50914)](https://github.com/divyanshupandey0/air-flix-apps/releases/latest)
[![GitHub Downloads](https://img.shields.io/github/downloads/divyanshupandey0/air-flix-apps/total?style=for-the-badge&logo=github&color=2EA44F)](https://github.com/divyanshupandey0/air-flix-apps/releases)
[![GitHub Stars](https://img.shields.io/github/stars/divyanshupandey0/air-flix-apps?style=for-the-badge&logo=github&color=F59E0B)](https://github.com/divyanshupandey0/air-flix-apps/stargazers)

[Download Latest APK](https://github.com/divyanshupandey0/air-flix-apps/releases/download/v1.0.8/AirFlix.apk) •
[All Releases](https://github.com/divyanshupandey0/air-flix-apps/releases) •
[Report an Issue](https://github.com/divyanshupandey0/air-flix-apps/issues) •
[Support Development](https://buymeacoffee.com/divyanshu007)

</div>

---

## 📑 Table of Contents

- [About AirFlix](#-about-airflix)
- [App Screenshots](#-app-screenshots)
- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [Download AirFlix](#-download-airflix)
- [Installation Guide](#-installation-guide)
- [Download Statistics](#-download-statistics)
- [App Architecture](#-app-architecture)
- [Android Permissions](#-android-permissions)
- [Project Folder Structure](#-project-folder-structure)
- [API & Data Source Credits](#-api--data-source-credits)
- [Founder & Developer](#-founder--developer)
- [About AYUSH TECH](#-about-ayush-tech)
- [Support the Project](#-support-the-project)
- [Privacy Policy](#-privacy-policy)
- [Disclaimer](#-disclaimer)
- [License](#-license)
- [Contact & Links](#-contact--links)

---

## 🎬 About AirFlix

**AirFlix** (`com.airflix.app`) is a modern Android entertainment application built with **Kotlin** and **Jetpack Compose**, designed to bring movie and TV show discovery, anime browsing, Live TV, personal watchlist management, and playback together in one cohesive interface.

With a sleek dark-themed design, smooth hero banner transitions, and a modular provider architecture, AirFlix delivers a fast, distraction-free viewing experience tailored for Android devices.

---

## 📱 App Screenshots

<div align="center">

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/images/home-screen.jpg" alt="AirFlix Home Screen" width="230"><br>
      <sub><b>🏠 Home Screen</b><br>Featured hero banners, IMDb ratings, Top 10 today & category tabs</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/search-screen.jpg" alt="AirFlix Search Screen" width="230"><br>
      <sub><b>🔍 Search Screen</b><br>Search movies, series & anime with type, genre & year filters</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/live-tv-screen.jpg" alt="AirFlix Live TV Screen" width="230"><br>
      <sub><b>📺 Live TV Screen</b><br>Live TV & IPTV channels with category pills & channel search</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/library-screen.jpg" alt="AirFlix Library Screen" width="230"><br>
      <sub><b>📚 Library Screen</b><br>Personal watchlist & quick access to Downloads</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/settings-screen.jpg" alt="AirFlix Settings Screen" width="230"><br>
      <sub><b>⚙️ Settings Screen</b><br>Appearance, Provider Manager, Player, Subtitles & Updates</sub>
    </td>
  </tr>
</table>

</div>

---

## ✨ Features

- **Modern Dark-Themed Interface** — Clean, cinema-inspired Material 3 UI built with Jetpack Compose for comfortable viewing.
- **Movie, TV Show & Anime Discovery** — Browse curated **Top 10 today** lists, trending titles, and category tabs (`Anime`, `All`, `Movies`, `TV Shows`) with smooth hero banner transitions.
- **Smart Search & Filtering** — Search across movies, series, and anime with filters for content type, genre, and release year, plus trending rankings.
- **Live TV & IPTV Section** — Dedicated **TV** hub featuring `Channels`, `Sports`, `Shows`, `Movies`, and `Series` tabs, category chips (`News`, `Entertainment`, `Religious`, and more), and instant channel search.
- **Personal Library & Downloads** — Save movies and shows to your personal watchlist and access offline downloads directly from the Library screen.
- **Smooth Floating Navigation** — Responsive bottom navigation bar across Home, Search, Live TV, Library, and brand/profile access.
- **Appearance & Profile Customization** — Customize theme, display preferences, navigation behavior, and toggle **Show Continue watching on Home**.
- **Provider Manager** — Built-in JavaScript provider runtime with support for installing, testing, and managing content providers.
- **Player & Subtitle Customization** — Configure playback speed, video layout, and subtitle styling (caption size, opacity, and position).
- **Google Cast Support** — Cast supported media streams to compatible devices.
- **In-App Update Checker** — Check for the latest AirFlix releases directly from Settings.

> *Feature availability may vary depending on configured providers and network conditions.*

---

## 🛠️ Technology Stack

Verified from the packaged `AirFlix.apk` (`v1.0.8`) and project metadata:

| Technology | Role in AirFlix |
|---|---|
| **Kotlin** | Primary application programming language |
| **Kotlin Coroutines** | Asynchronous operations and background concurrency |
| **Jetpack Compose & Material 3** | Declarative UI, animations, and dark-themed components |
| **Android SDK** | Core Android platform (`com.airflix.app`) |
| **Java** | Android/JVM platform interoperability |
| **Gradle** | Android build automation |
| **OkHttp** | HTTP networking and API requests |
| **Room & DataStore Preferences** | Local database persistence and user preferences |
| **WorkManager** | Background data sync and update tasks |
| **Google Cast Framework** | Media casting support (`play-services-cast`) |
| **JavaScript Provider Runtime** | Modular provider execution (`provider-runtime.js`) |

---

## 📦 Download AirFlix

<div align="center">

[![Download Latest APK](https://img.shields.io/badge/DOWNLOAD%20APK-v1.0.8%20(Latest)-2EA44F?style=for-the-badge&logo=android&logoColor=white)](https://github.com/divyanshupandey0/air-flix-apps/releases/download/v1.0.8/AirFlix.apk)

**Latest Release:** `v1.0.8` • **File:** `AirFlix.apk` (~42.5 MB) • **Published:** January 1, 2027

[View Release Notes](https://github.com/divyanshupandey0/air-flix-apps/releases/tag/v1.0.8) • [Browse All Releases](https://github.com/divyanshupandey0/air-flix-apps/releases)

</div>

---

## 📥 Installation Guide

Follow these steps to install AirFlix on your Android device:

1. **Download the APK**
   - Tap **[Download Latest APK](https://github.com/divyanshupandey0/air-flix-apps/releases/download/v1.0.8/AirFlix.apk)** (or visit the [Releases](https://github.com/divyanshupandey0/air-flix-apps/releases/latest) page) to download `AirFlix.apk`.
2. **Allow Installation from Unknown Sources** *(if prompted)*
   - Open the downloaded `AirFlix.apk` file from your notifications or file manager.
   - If Android prompts you, tap **Settings** and enable **Allow from this source** (Install unknown apps) for your browser or file manager.
3. **Install & Launch**
   - Tap **Install**, wait for installation to complete, and open **AirFlix** from your app drawer.

---

## 📊 Download Statistics

The table below reflects **actual GitHub release APK download counts** recorded on [GitHub Releases](https://github.com/divyanshupandey0/air-flix-apps/releases) (as of January 2, 2027).

> **Note:** These numbers represent **APK file downloads** from GitHub Releases, **not** active app installs. Verified active installation counts are not tracked.

| Release Tag | APK File | GitHub Downloads |
|---|---|---|
| [`v1.0.8`](https://github.com/divyanshupandey0/air-flix-apps/releases/tag/v1.0.8) | `AirFlix.apk` | 2 |
| [`1.07`](https://github.com/divyanshupandey0/air-flix-apps/releases/tag/1.07) | `AirFlix.1.0.7.apk` | 2 |
| [`1.06`](https://github.com/divyanshupandey0/air-flix-apps/releases/tag/1.06) | `AirFlix.1.0.6.apk` | 2 |
| [`1.0.5`](https://github.com/divyanshupandey0/air-flix-apps/releases/tag/1.0.5) | `AirFlix.1.0.5.apk` | 0 |
| [`1.0.4`](https://github.com/divyanshupandey0/air-flix-apps/releases/tag/1.0.4) | `AirFlix-v1.0.4.apk` | 2 |
| [`1.0.3`](https://github.com/divyanshupandey0/air-flix-apps/releases/tag/1.0.3) | `AirFlix-v1.0.3.apk` | 1 |
| [`1.0.2`](https://github.com/divyanshupandey0/air-flix-apps/releases/tag/1.0.2) | `AirFlix-v1.0.2.apk` | 3 |
| [`1.0.1`](https://github.com/divyanshupandey0/air-flix-apps/releases/tag/1.0.1) | `AirFlix-v1.0.1.apk` | 3 |
| **Total** | **All Releases** | **15 downloads** |

---

## 🏗️ App Architecture

AirFlix follows a layered Android architecture separating Jetpack Compose screens, media/provider services, and local persistence:

```text
AirFlix (com.airflix.app)
│
├── UI Layer (Jetpack Compose + Material 3)
│   ├── Home Screen (Hero Banner, Top 10, Categories)
│   ├── Search Screen (Query, Type/Genre/Year Filters, Trending)
│   ├── Live TV Screen (Channels, Sports, Shows, Movies, Series)
│   ├── Library Screen (Watchlist & Downloads)
│   ├── Player Screen (Playback, Subtitles, Cast)
│   └── Settings Screen (Appearance, Preferences, Provider Manager, Updates)
│
├── Domain & Provider Layer
│   ├── Provider Manager & JavaScript Runtime (builtin-airflix / custom providers)
│   ├── Networking (OkHttp)
│   ├── Background Sync & Updates (WorkManager)
│   └── Media Playback & Casting (Foreground Service + Google Cast)
│
└── Local Data Layer
    ├── Room Database (Watchlist, History, Metadata Cache)
    └── DataStore Preferences (Theme, Player, Subtitle & App Settings)
```

---

## 🔐 Android Permissions

The following permissions are declared in the `AirFlix.apk` (`v1.0.8`) `AndroidManifest.xml`:

| Permission | Purpose |
|---|---|
| `INTERNET` | Fetch metadata, catalogs, streams, and app update info |
| `ACCESS_NETWORK_STATE` | Check network connectivity status before loading content |
| `POST_NOTIFICATIONS` | Display playback, download, and update notifications |
| `FOREGROUND_SERVICE` | Run ongoing playback and download services reliably |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Support background and notification-controlled media playback |
| `FOREGROUND_SERVICE_DATA_SYNC` | Support background data and download synchronization |
| `REQUEST_INSTALL_PACKAGES` | Prompt installation when updating AirFlix via in-app updater |
| `WAKE_LOCK` | Prevent device sleep during active media playback or downloads |
| `RECEIVE_BOOT_COMPLETED` | Reschedule background WorkManager tasks after device reboot |

---

## 📂 Project Folder Structure

```text
air-flix-apps/
│
├── docs/
│   └── images/
│       ├── airflix-logo.webp
│       ├── home-screen.jpg
│       ├── search-screen.jpg
│       ├── live-tv-screen.jpg
│       ├── library-screen.jpg
│       ├── settings-screen.jpg
│       └── buymeacoffee-qr.png
│
├── PRIVACY_POLICY.md
└── README.md
```

---

## 🌐 API & Data Source Credits

AirFlix integrates or references metadata and discovery services from the following sources:

- **[TMDB](https://www.themoviedb.org/)** — Movie and TV show metadata, descriptions, and artwork. *(This product uses the TMDB API but is not endorsed or certified by TMDB.)*
- **[IMDb](https://www.imdb.com/)** — Ratings and title identifiers.
- **[Cinemeta](https://github.com/stremio/stremio-cinemeta)** — Catalog and media metadata.
- **[TVmaze](https://www.tvmaze.com/)** — Television show information.
- **[Simkl](https://simkl.com/)** — Watchlist and tracking-related metadata.
- **Custom Providers & IPTV Sources** — User-configured content providers and publicly available channel playlists.

All third-party trademarks, APIs, and services belong to their respective owners.

---

## 👨‍💻 Founder & Developer

<div align="center">

### **Ayush**
**Founder of AYUSH TECH • Creator of MAX AI • Developer of AIRFLIX**

Independent developer passionate about building **Android applications**, **Windows software**, and **AI tools** that deliver practical, modern digital experiences.

</div>

---

## 🚀 About AYUSH TECH

**AYUSH TECH** is an independent technology initiative focused on building useful technology, innovative applications, and accessible digital tools. From mobile entertainment experiences like **AirFlix** to intelligent assistants like **MAX AI** and desktop utilities for Windows, AYUSH TECH aims to craft software that is clean, reliable, and approachable for everyday users.

---

## ☕ Support the Project

If you enjoy using AirFlix and want to support ongoing development, bug fixes, and future features, consider buying a coffee:

<div align="center">

<a href="https://buymeacoffee.com/divyanshu007">
  <img src="https://img.shields.io/badge/☕%20Support%20AirFlix%20Development-Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="☕ Support AirFlix Development">
</a>

<br>

**[☕ Support AirFlix Development](https://buymeacoffee.com/divyanshu007)**

<br>

<img src="docs/images/buymeacoffee-qr.png" alt="Buy Me a Coffee QR Code" width="180">

<sub>Scan the QR code or visit <a href="https://buymeacoffee.com/divyanshu007">buymeacoffee.com/divyanshu007</a></sub>

</div>

---

## 🔒 Privacy Policy

AirFlix stores app preferences and watch progress locally on your device and communicates with external metadata/provider services when you browse or stream content.

- Read the full **[Privacy Policy](PRIVACY_POLICY.md)** for details on local storage, network requests, third-party services, and user choices.

---

## ⚠️ Disclaimer

AirFlix is a media discovery and playback application. AirFlix does not host, upload, or claim ownership of third-party media, metadata, streams, IPTV playlists, or external provider services. Users are solely responsible for ensuring that their use of third-party sources complies with applicable local laws and service terms.

---

## 📜 License

No `LICENSE` file is currently included in the root of this repository (`divyanshupandey0/air-flix-apps`). The packaged `AirFlix.apk` includes third-party open-source license notices under `assets/licenses/`. Please contact the repository maintainer before redistributing or modifying the project.

---

## 📞 Contact & Links

- **GitHub Repository:** [github.com/divyanshupandey0/air-flix-apps](https://github.com/divyanshupandey0/air-flix-apps)
- **Latest Releases:** [github.com/divyanshupandey0/air-flix-apps/releases](https://github.com/divyanshupandey0/air-flix-apps/releases)
- **Issue Tracker:** [github.com/divyanshupandey0/air-flix-apps/issues](https://github.com/divyanshupandey0/air-flix-apps/issues)
- **Support Page:** [buymeacoffee.com/divyanshu007](https://buymeacoffee.com/divyanshu007)

---

<div align="center">

**AIRFLIX** — *"Your Entertainment, Your Way."*

Built by **Ayush** • **AYUSH TECH**

[⬆ Back to Top](#airflix)

</div>
