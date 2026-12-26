# 🎬 ELORA CINEMA

### Your Entertainment. Your Experience.

**ELORA CINEMA** is an Android entertainment application designed to bring movies and TV series together in a clean, modern and cinematic experience.

Built around a premium black interface, intuitive navigation, detailed content information and an integrated playback experience, ELORA aims to make discovering and watching entertainment simple.

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [User Interface](#-user-interface)
- [Content & Metadata Architecture](#-content--metadata-architecture)
- [Playback Architecture](#-playback-architecture)
- [Player Features](#-player-features)
- [Technology Stack](#-technology-stack)
- [Project Configuration](#-project-configuration)
- [Getting Started](#-getting-started)
- [Building the Application](#-building-the-application)
- [Project Structure](#-project-structure)
- [Privacy & Security](#-privacy--security)
- [Known Limitations](#-known-limitations)
- [Contributing](#-contributing)
- [Disclaimer](#-disclaimer)
- [License](#-license)

---

## 🎥 About the Project

ELORA CINEMA is developed with a focus on three major areas:

1. **Content Discovery** – Discover movies and television series with detailed information and artwork.
2. **Cinematic Experience** – Enjoy a minimal, premium and distraction-free interface.
3. **Playback Experience** – Access the application's supported streaming providers through its integrated playback system.

The project aims to keep content discovery, metadata management and playback responsibilities separate, making the application easier to maintain and improve.

## ✨ Features

### 🏠 Home

- Cinematic featured content.
- Continue Watching.
- Trending content.
- Top 10 Today.
- Recent Releases.
- Popular Movies.
- Popular TV Shows.
- Top Rated content.
- Coming Soon.
- Browse by Genre.
- Worldwide content discovery.

### 🔎 Search

- Search for movies and TV series.
- Browse matching titles.
- View content artwork and information.
- Open the corresponding details page.

### 🎞️ Movie Details

- Cinematic backdrop artwork.
- Movie poster.
- Official title logo when available.
- Movie title and description.
- Release year and runtime.
- Genre information.
- Content certification and rating.
- Play and Resume actions.
- Watchlist functionality.
- Download and Share actions.
- Trailer section.
- Expandable descriptions.

### 📺 TV Series Details

- Series artwork and metadata.
- Season selection.
- Individual episode listings.
- Episode thumbnails and descriptions.
- Episode duration information.
- Episode-specific playback.
- Continue watching support.

### ▶️ Video Player

- Fullscreen landscape playback interface.
- Play and Pause.
- 10-second rewind and forward.
- Seekbar and playback progress.
- Audio track selection.
- Subtitle selection.
- Video quality selection.
- Playback speed controls.
- Supported decoder options.
- Source selection.
- Episode navigation.
- Skip Intro/Outro where supported.

*Actual feature availability depends on the current application implementation and supported providers.*

---

## 🖤 User Interface

ELORA CINEMA follows a minimal cinematic design language.

### Design Principles

- Pure black and charcoal surfaces.
- White typography and soft grey secondary text.
- Monochrome Liquid Glass elements.
- Translucent surfaces with subtle blur.
- Minimal icons and clean spacing.
- Smooth transitions and animations.
- Consistent design across application screens.

The goal is to keep the content at the centre of the experience without unnecessary visual distractions.

---

## 🌐 Content & Metadata Architecture

ELORA uses a separated content and playback architecture.

### TMDB – Metadata & Discovery

The Movie Database (TMDB) is used as the metadata and content-discovery source.

Depending on the configured implementation, metadata can include:

- Movie and TV show titles.
- Descriptions and overviews.
- Posters and backdrops.
- Genres.
- Release dates.
- Ratings.
- Season and episode information.
- Official artwork and logos when available.

**Important:** TMDB provides metadata and discovery information. A TMDB listing does not automatically mean that a playable stream exists.

### Provider Integration – Playback

The application's existing provider/backend integration is responsible for supported playback-related operations, such as:

- Provider discovery.
- Content identification and mapping.
- Source resolution.
- Stream URL extraction.
- Playback handoff.
- Provider-specific request handling.

The metadata layer and playback layer must remain separate.

### Identifier Mapping

The application must distinguish between:

| Identifier | Purpose |
|---|---|
| TMDB ID | Identifies a movie or TV series in TMDB |
| Provider Content ID | Identifies content within a playback provider |
| Season Number | Identifies the selected season |
| Episode Number | Identifies the selected episode |
| Provider Episode ID | Identifies the episode within a provider |

TMDB identifiers must not be assumed to be interchangeable with provider-specific identifiers.

---

## 🔌 Playback Architecture

The intended playback workflow is:

```text
User selects a Movie or TV Episode
                 |
                 v
       Content Identification
                 |
                 v
       Provider Discovery
                 |
                 v
       Source Resolution
                 |
                 v
        Stream Validation
                 |
                 v
        Player Initialization
                 |
                 v
          Video Playback
```

### Playback Requirements

- Movie and TV episode requests must remain separate.
- Multiple enabled providers should be handled according to their configured priority.
- Provider failures should not automatically prevent alternative providers from being checked.
- Valid stream responses should be passed to the existing player.
- Expired or invalid sources should be handled appropriately.
- Playback position should be preserved when supported.
- Errors should be handled without freezing the application.

The actual availability of content depends on the configured providers and their services.

---

## 🎮 Player Features

The player is designed around a fullscreen landscape experience.

| Control | Function |
|---|---|
| Play/Pause | Control video playback |
| Rewind | Go back 10 seconds |
| Forward | Skip forward 10 seconds |
| Seekbar | Navigate through the video |
| Audio | Select available audio tracks |
| Subtitles | Select subtitle tracks |
| Quality | Select available video quality |
| Speed | Adjust playback speed |
| Sources | Select an available provider/source |
| Next Episode | Move to the next episode |
| Screen Lock | Prevent unintended touch input |

Controls are intended to remain connected to the existing playback engine rather than acting as decorative UI elements.

---

## 🛠️ Technology Stack

The project uses an Android application architecture.

The exact framework versions and dependencies should be verified from the current source files before building.

| Component | Responsibility |
|---|---|
| Android | Application platform |
| TMDB API | Movie and TV metadata |
| Existing Provider Integration | Playback source discovery |
| Existing Player Engine | Video playback |
| Android Media Components | Device playback integration, where configured |
| Git | Source control |
| GitHub | Repository and project management |

---

## ⚙️ Project Configuration

### TMDB API Configuration

ELORA uses TMDB for metadata-related functionality.

To configure TMDB:

1. Create an account with TMDB.
2. Obtain an API key through its official developer settings.
3. Locate the configuration mechanism used by this repository.
4. Add the API key through the project's supported local configuration method.

**Security requirements:**

- Never commit private API credentials.
- Never hardcode secret keys into public source files.
- Keep local configuration files out of Git when they contain secrets.
- Use a secure backend for credentials that must remain private.

Official TMDB documentation:

https://developer.themoviedb.org/docs

---

## 🚀 Getting Started

### Prerequisites

- Android Studio.
- Android SDK compatible with the project.
- Java/JDK version required by the Gradle configuration.
- Git.
- Access to the required project dependencies and configured services.

### Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd ELORA-CINEMA
```

Open the project in Android Studio.

Allow Gradle to synchronize the project dependencies.

---

## 🏗️ Building the Application

### Windows

If the repository contains the Gradle wrapper:

```bash
gradlew.bat assembleDebug
```

### macOS / Linux

```bash
chmod +x gradlew
./gradlew assembleDebug
```

The generated APK is normally located at:

```text
app/build/outputs/apk/debug/
```

The exact build task and output location depend on the repository's Gradle configuration.

### Release Build

For a release build:

```bash
gradlew.bat assembleRelease
```

A properly configured signing configuration is required for a distributable release APK.

Never commit keystore files or signing passwords to a public repository.

---

## 📁 Project Structure

The following is a conceptual overview. Actual directory and file names may differ depending on the current repository.

```text
ELORA-CINEMA/
│
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── AndroidManifest.xml
│   │       ├── assets/
│   │       ├── java/
│   │       └── res/
│   │
│   └── build.gradle
│
├── gradle/
│
├── gradlew
├── gradlew.bat
├── settings.gradle
├── build.gradle
│
├── README.md
├── LICENSE
└── .gitignore
```

*This diagram is illustrative, not a verified inventory of the repository.*

---

## 🔐 Privacy & Security

ELORA CINEMA aims to follow responsible application security practices.

- Do not expose private API credentials.
- Do not commit access tokens or authentication cookies.
- Use secure network communication.
- Avoid logging sensitive user or provider information.
- Validate externally supplied playback URLs and metadata.
- Keep dependencies updated.
- Review third-party service permissions and privacy policies.

Users should review the privacy practices of any third-party services used by the application.

---

## ⚠️ Known Limitations

- Not every title listed in TMDB necessarily has an available playback source.
- Provider availability can change independently of the application.
- Some providers may require specific network conditions or authentication.
- Metadata and playback availability are separate.
- Quality, audio tracks and subtitles depend on the selected stream.
- Certain features may vary according to device and Android version.

---

## 🤝 Contributing

Contributions, bug reports and technical improvements are welcome, subject to the repository owner's contribution policy.

Before submitting changes:

1. Check existing issues.
2. Describe the problem clearly.
3. Keep changes focused.
4. Avoid unrelated modifications.
5. Test movie and TV episode playback separately.
6. Verify that existing application functionality remains intact.

For major changes, open an issue before submitting a pull request.

---

## 🐛 Reporting Issues

When reporting a bug, include:

- Android version.
- Device model.
- Application version.
- Steps to reproduce the issue.
- Expected behaviour.
- Actual behaviour.
- Relevant error logs with private credentials removed.

Never share API keys, cookies, tokens or personal information in public issue reports.

---

## ⚖️ Disclaimer

ELORA CINEMA is an independent software project.

It is not affiliated with, endorsed by or officially connected to TMDB or any third-party streaming service.

TMDB is a third-party metadata service. Its trademarks, logos and content remain the property of their respective owners.

The application does not guarantee the availability of any particular movie, TV series or streaming source.

Users are responsible for ensuring that their use of third-party services and content complies with applicable laws and service terms.

---

## 📄 License

The project's license must be specified by its repository owner.

Until a `LICENSE` file is added, no open-source reuse permissions should be assumed.

---

## 🎬 ELORA CINEMA

**A cinematic experience. Designed around simplicity.**

Built with a focus on discovery, design and playback.

---
