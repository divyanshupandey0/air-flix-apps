
<div align="center">

<img src="docs/images/airflix-logo.webp" alt="AirFlix Logo" width="180">

# AIRFLIX

### Your Entertainment. Your Experience.

**A Modern Android Media Discovery & Playback Application**

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin)
![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose)
![Latest Release](https://img.shields.io/github/v/release/d0x-dev/AirFlix?style=for-the-badge&logo=github)
![GitHub Stars](https://img.shields.io/github/stars/d0x-dev/AirFlix?style=for-the-badge&logo=github)

[Download APK](https://github.com/d0x-dev/AirFlix/releases/latest) •
[Source Code](https://github.com/d0x-dev/AirFlix) •
[Report Issue](https://github.com/d0x-dev/AirFlix/issues)

</div>

---

## 🎬 About AirFlix

AirFlix is a modern Android application developed with Kotlin and Jetpack Compose.

It brings media discovery, movies, TV shows, IPTV, playback and library management together in one application.

AirFlix focuses on delivering a smooth, modern and user-friendly entertainment experience.

## 📱 App Screenshots

<div align="center">

### 🏠 Home Screen

<img src="docs/images/home-screen.jpg" alt="AirFlix Home Screen" width="280">

### 🔍 Search Screen

<img src="docs/images/search-screen.jpg" alt="AirFlix Search Screen" width="280">

### 📺 Live TV

<img src="docs/images/live-tv-screen.jpg" alt="AirFlix Live TV" width="280">

### 📚 Library

<img src="docs/images/library-screen.jpg" alt="AirFlix Library" width="280">

### ⚙️ Settings

<img src="docs/images/settings-screen.jpg" alt="AirFlix Settings" width="280">

</div>

## ✨ Features

- Modern Android interface.
- Movie and TV show discovery.
- Search functionality.
- Media catalog browsing.
- IPTV and Live TV support.
- Native video playback.
- HLS and DASH playback support.
- Download management.
- Watchlist and playback progress.
- Provider management.
- External playback and subtitles.
- Google Cast integration.
- App update functionality.
- Settings and personalization.

*Feature availability depends on configured providers and supported services.*

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Kotlin | Main programming language |
| Jetpack Compose | Modern UI |
| Material 3 | UI components |
| Android SDK | Android platform |
| Gradle Kotlin DSL | Build system |
| AndroidX Media3 | Video playback |
| Coil Compose | Image loading |
| OkHttp | Networking |
| WorkManager | Background tasks |
| Google Cast | Casting support |
| JavaScript | Provider runtime |

### Development Requirements

- Android Studio
- JDK 17
- Android SDK 35
- Git
- Compatible Gradle environment

## 📥 Installation

### Option 1: Download APK

1. Visit the AirFlix Releases page.
2. Download the latest APK.
3. Open the downloaded APK.
4. Allow installation from unknown sources if Android requests it.
5. Install and enjoy AirFlix!

### Option 2: Build From Source

Clone the repository:

```bash
git clone https://github.com/d0x-dev/AirFlix.git
cd AirFlix
```

Build the application:

```bash
./gradlew :app:assembleDebug
```

For Windows:

```bat
gradlew.bat :app:assembleDebug
```

APK output:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## 📦 Download AirFlix

<div align="center">

<a href="https://github.com/d0x-dev/AirFlix/releases/latest">

<img src="https://img.shields.io/badge/DOWNLOAD-LATEST%20APK-2ea44f?style=for-the-badge&logo=android" alt="Download AirFlix APK">

</a>

**Version in inspected source snapshot: 1.2.0**

</div>

Get the latest available version from GitHub Releases.

## 📊 Community & Downloads

AirFlix is growing with the support of its users.

You can help the project grow by:

- Using AirFlix.
- Sharing the application.
- Reporting bugs.
- Suggesting improvements.
- Supporting development.

[GitHub Stars](https://github.com/d0x-dev/AirFlix/stargazers) •
[GitHub Releases](https://github.com/d0x-dev/AirFlix/releases)

*Verified installation statistics are not currently available. Actual figures will be added when a reliable source is available.*

## 🏗️ Project Architecture

```text
AirFlix
│
├── UI Layer
│   ├── Home Screen
│   ├── Search Screen
│   ├── IPTV Screen
│   ├── Library Screen
│   ├── Player Screen
│   └── Settings
│
├── Backend / Data Layer
│   ├── API
│   ├── Providers
│   ├── Downloads
│   ├── Player
│   ├── Repository
│   └── Updates
│
└── Assets
    ├── Built-in Providers
    └── Legacy Providers
```

## 📂 Project Folder Structure

```text
AirFlix/
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── workflows/
│
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── assets/
│   │   │   ├── java/
│   │   │   │   └── dev/airflix/nativeapp/
│   │   │   │       ├── backend/
│   │   │   │       ├── ui/
│   │   │   │       ├── MainActivity.kt
│   │   │   │       └── NativePlaybackService.kt
│   │   │   └── res/
│   │   └── androidTest/
│   ├── build.gradle.kts
│   └── proguard-rules.pro
│
├── scripts/
├── build.gradle.kts
├── settings.gradle.kts
├── gradlew
├── gradlew.bat
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── LICENSE
└── README.md
```

## 🔐 Permissions

| Permission | Purpose |
|---|---|
| INTERNET | Network connectivity |
| POST_NOTIFICATIONS | Notifications |
| FOREGROUND_SERVICE | Foreground services |
| FOREGROUND_SERVICE_DATA_SYNC | Data synchronization |
| FOREGROUND_SERVICE_MEDIA_PLAYBACK | Media playback |
| REQUEST_INSTALL_PACKAGES | App update installation |

Actual permission behavior depends on Android version and user settings.

## 🌐 API & Data Source Credits

AirFlix references or integrates with the following services:

- [TMDB](https://www.themoviedb.org/) – Movie and TV metadata.
- [Cinemeta](https://github.com/stremio/stremio-cinemeta) – Catalog and metadata.
- [TVmaze](https://www.tvmaze.com/) – TV information.
- [Simkl](https://simkl.com/) – Tracking-related information.
- [IMDb](https://www.imdb.com/) – IMDb identifiers and references.

AirFlix may also support custom providers and IPTV playlists.

All third-party services belong to their respective owners. Their inclusion does not imply endorsement or affiliation.

## 🔒 Privacy Policy

AirFlix may communicate with external services and user-configured providers to provide application functionality.

The application includes network-related functionality and locally stored settings.

Users should review the privacy practices of third-party providers they configure.

A complete privacy policy should be published separately after verifying all data collection, analytics and third-party integrations.

For privacy-related questions, contact the project maintainer through GitHub Issues.

## ⚠️ Disclaimer

AirFlix is a media discovery and playback application.

AirFlix does not claim ownership of third-party content, media, metadata, streams, playlists or provider services.

Users are responsible for ensuring that their use of third-party sources complies with applicable laws and service terms.

AirFlix is not affiliated with or endorsed by third-party services unless explicitly stated.

## 📜 License & Copyright

Please read the existing [LICENSE](LICENSE) file before using, modifying or distributing this project.

The supplied repository license identifies **d0x-dev** as the primary copyright holder and reserves rights.

Existing copyright notices and third-party attributions must remain intact.

Ayush / AYUSH TECH is presented as an additional developer and documentation identity. This does not replace the original copyright ownership.

## 👨‍💻 Founder & Developer

<div align="center">

# AYUSH TECH

### Ayush

**Founder & Developer | Independent Developer | Digital Creator**

Passionate about Android development, Artificial Intelligence, automation and innovative digital experiences.

Creator of MAX AI and developer of AirFlix.

Building useful digital products and supporting free applications.

</div>

## ☕ Support the Developer

Love AirFlix? Help support the development and maintenance of free applications.

Your support motivates us to improve existing projects, explore new technologies and build better digital experiences.

<div align="center">

<a href="https://buymeacoffee.com/divyanshu007">

<img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20the%20Developer-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee">

</a>

<br><br>

### ❤️ Scan to Support

<img src="docs/images/buymeacoffee-qr.png" alt="Buy Me a Coffee QR Code" width="200">

[buymeacoffee.com/divyanshu007](https://buymeacoffee.com/divyanshu007)

**Every coffee makes a difference. Thank you for your support!**

</div>

## 📞 Contact & Community

- **GitHub Repository:** https://github.com/d0x-dev/AirFlix
- **GitHub Issues:** https://github.com/d0x-dev/AirFlix/issues
- **Latest Releases:** https://github.com/d0x-dev/AirFlix/releases
- **Developer:** Ayush | AYUSH TECH
- **Support:** https://buymeacoffee.com/divyanshu007

Official social media and direct contact links can be added when available.

---

<div align="center">

### ❤️ Thank You for Supporting AirFlix!

Made with passion for technology and innovation.

**AIRFLIX | AYUSH TECH**

[⬆ Back to Top](#airflix)

</div>
