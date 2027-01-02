
<div align="center">

<img src="docs/images/airflix-logo.webp" alt="AirFlix Logo" width="180"/>

# AIRFLIX

### Your Entertainment. Your Experience.

**A Native Android Media Discovery and Playback Application**

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android)
![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF?style=for-the-badge&logo=kotlin)
![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose)
![GitHub Stars](https://img.shields.io/github/stars/d0x-dev/AirFlix?style=for-the-badge&logo=github)

[Download APK](https://github.com/d0x-dev/AirFlix/releases/latest) ·
[Source Code](https://github.com/d0x-dev/AirFlix) ·
[Report Issue](https://github.com/d0x-dev/AirFlix/issues)

</div>

---

## About AirFlix

AirFlix is a modern Android application built using Kotlin and Jetpack Compose.

It brings media discovery, movies, TV shows, IPTV, playback and library management together in one application.

AirFlix aims to provide a smooth, user-friendly and modern entertainment experience.

## Screenshots

<div align="center">

### Home Screen

<img src="docs/images/home-screen.jpg" width="280" alt="AirFlix Home Screen"/>

### Search Screen

<img src="docs/images/search-screen.jpg" width="280" alt="AirFlix Search Screen"/>

### Live TV

<img src="docs/images/live-tv-screen.jpg" width="280" alt="AirFlix Live TV Screen"/>

### Library

<img src="docs/images/library-screen.jpg" width="280" alt="AirFlix Library Screen"/>

### Settings

<img src="docs/images/settings-screen.jpg" width="280" alt="AirFlix Settings Screen"/>

</div>

## Features

- Modern and clean Android interface.
- Movie and TV show discovery.
- Search functionality.
- Media catalog browsing.
- IPTV and Live TV support.
- Native video playback.
- HLS and DASH playback support.
- Download management.
- Watchlist and playback progress.
- Provider management.
- External playback and subtitle support.
- Google Cast integration.
- App update functionality.
- Personalization and settings.

Feature availability depends on the configured providers and supported services.

## Technology Stack

| Technology | Usage |
|---|---|
| Kotlin | Main programming language |
| Jetpack Compose | Modern UI |
| Material 3 | UI components |
| Android SDK | Android platform |
| Gradle Kotlin DSL | Build system |
| AndroidX Media3 | Video playback |
| Coil | Image loading |
| OkHttp | Networking |
| WorkManager | Background tasks |
| Google Cast | Casting support |
| JavaScript | Provider runtime |

### Development Requirements

- Android Studio
- JDK 17
- Android SDK 35
- Kotlin
- Gradle

## Installation

### Download APK

1. Visit the AirFlix Releases page.
2. Download the latest APK.
3. Open the downloaded APK.
4. Allow installation from unknown sources if Android requests it.
5. Install and enjoy AirFlix.

### Build From Source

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

## Download AirFlix

<div align="center">

<a href="https://github.com/d0x-dev/AirFlix/releases/latest">

<img src="https://img.shields.io/badge/DOWNLOAD-LATEST%20APK-2ea44f?style=for-the-badge&logo=android" alt="Download APK"/>

</a>

**Version:** 1.2.0 (inspected source snapshot)

</div>

Get the latest available release from GitHub.

## Community & Downloads

We appreciate everyone who supports AirFlix.

You can support the project by:

- Using the application.
- Sharing AirFlix with others.
- Reporting bugs.
- Suggesting improvements.
- Supporting development.

[GitHub Releases](https://github.com/d0x-dev/AirFlix/releases)

[GitHub Stars](https://github.com/d0x-dev/AirFlix/stargazers)

*Verified install statistics are not currently available. We will display actual numbers when a reliable source is available.*

## Project Architecture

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

The application uses Jetpack Compose for its interface and Kotlin-based components for backend functionality.

## Project Folder Structure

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

## Permissions

AirFlix declares Android permissions for supported application functionality.

| Permission | Purpose |
|---|---|
| INTERNET | Network connectivity |
| POST_NOTIFICATIONS | Notifications |
| FOREGROUND_SERVICE | Foreground services |
| FOREGROUND_SERVICE_DATA_SYNC | Data synchronization |
| FOREGROUND_SERVICE_MEDIA_PLAYBACK | Media playback |
| REQUEST_INSTALL_PACKAGES | App update installation |

Actual permission availability depends on the Android version and user settings.

## API & Data Source Credits

AirFlix references or integrates with the following services:

- [TMDB](https://www.themoviedb.org/) – Movie and TV metadata.
- [Cinemeta](https://github.com/stremio/stremio-cinemeta) – Catalog and metadata.
- [TVmaze](https://www.tvmaze.com/) – TV information.
- [Simkl](https://simkl.com/) – Tracking-related information.
- [IMDb](https://www.imdb.com/) – IMDb identifiers and references.

AirFlix may also support custom providers and IPTV playlists.

All third-party services belong to their respective owners. Their inclusion does not imply endorsement or affiliation.

## Privacy Policy

AirFlix may communicate with external services and user-configured providers to provide application functionality.

The application source includes network-related functionality and local settings.

Users should review the privacy practices of any third-party providers they configure.

A complete verified privacy policy should be published separately after reviewing all data collection, analytics and third-party integrations.

For privacy-related questions, contact the project maintainer through GitHub Issues.

## Disclaimer

AirFlix is a media discovery and playback application.

AirFlix does not claim ownership of third-party content, media, metadata, streams, playlists or provider services.

Users are responsible for ensuring that their use of third-party sources complies with applicable laws and service terms.

AirFlix is not affiliated with or endorsed by third-party services unless explicitly stated.

## License & Copyright

Please read the existing [LICENSE](LICENSE) file before using, modifying or distributing this project.

The supplied repository license identifies **d0x-dev** as the primary copyright holder and reserves rights.

Existing copyright notices and third-party attributions must remain intact.

The Ayush / AYUSH TECH details below are additional developer and documentation credits and do not replace the original copyright ownership.

## Founder & Developer

<div align="center">

### AYUSH TECH

**Ayush**

Founder & Developer · Independent Developer · Digital Creator

Passionate about Android development, AI-powered applications, automation and innovative digital experiences.

Creator of MAX AI and developer of AirFlix.

Building useful digital products and supporting free applications for everyone.

</div>

## Support the Developer ☕

Love AirFlix? Help support the development and maintenance of free applications.

Your support motivates us to improve existing projects, explore new technologies and build better digital experiences.

<div align="center">

<a href="https://buymeacoffee.com/divyanshu007">

<img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20the%20Developer-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee"/>

</a>

<br/><br/>

### Scan to Support ❤️

<img src="docs/images/buymeacoffee-qr.png" width="190" alt="Buy Me a Coffee QR Code"/>

[buymeacoffee.com/divyanshu007](https://buymeacoffee.com/divyanshu007)

**Every coffee makes a difference. Thank you for your support!**

</div>

## Contact & Community

- **GitHub Repository:** https://github.com/d0x-dev/AirFlix
- **Issues:** https://github.com/d0x-dev/AirFlix/issues
- **Releases:** https://github.com/d0x-dev/AirFlix/releases
- **Developer:** Ayush | AYUSH TECH
- **Support:** https://buymeacoffee.com/divyanshu007

Official social media and direct contact details can be added when available.

---

<div align="center">

### Thank You for Supporting AirFlix! ❤️

Made with passion for technology and innovation.

**AIRFLIX · AYUSH TECH**

[Back to Top](#airflix)

</div>
