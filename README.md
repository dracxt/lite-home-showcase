<h1 align="center">Lite Home</h1>
<p align="center"><b>A fast, calm home screen for Android TV and Google TV</b></p>

Lite Home is a lightweight launcher for Android TV and Google TV. It replaces the stock home screen with something quicker and cleaner that is fully usable with a TV remote, and the whole app is a 1.3 MB download. This page covers its features, architecture and engineering decisions.

---

## Download

**[Download the latest version](https://github.com/dracxt/lite-home-showcase/releases/latest)** (APK, Android 8.0 or newer)

**On your TV:** open the **Downloader** app and enter code **`6881848`**. It always downloads the latest Lite Home.

1. Download the `LiteHome-x.y.z.apk` file from the latest release, or use the Downloader code above.
2. Allow installs from that app when Android asks.
3. On Google TV, turn on *Lite Home* in Settings › Accessibility so the Home button opens Lite Home.

Lite Home then keeps itself up to date from these releases (Settings › About › Updates). Every update is checked before it installs: it must be Lite Home, newer, and signed with the same key.

Works on Android TV and Google TV. On Fire TV it runs as an app, but Fire OS doesn't let it replace the home screen, and Fire TV devices running Vega OS can't install it.

---

## Screenshots

| Default home | Spotlight | Glass |
|:---:|:---:|:---:|
| <img src="images/home_default.png" width="320" alt="Default home layout" /> | <img src="images/home_spotlight.png" width="320" alt="Spotlight layout" /> | <img src="images/home_glass.png" width="320" alt="Glass layout" /> |

| Calm | Inputs panel | Settings |
|:---:|:---:|:---:|
| <img src="images/home_calm.png" width="320" alt="Calm layout" /> | <img src="images/inputs.png" width="320" alt="Inputs panel" /> | <img src="images/settings.png" width="320" alt="Settings" /> |

| Home rows settings |
|:---:|
| <img src="images/settings_home_rows.png" width="320" alt="Home rows settings" /> |

---

## Features

- **Five home layouts:** Default, Spotlight, Glass, Calm and Cinema, each designed for viewing from the sofa.
- **Cinema:** full-screen backdrops of films and shows from TMDB, with title logos, ratings, genres and picks based on what you watch. More info shows the plot, cast and where the title streams in your country, with buttons to open Netflix or Prime Video (or get them from the Play Store) and watch the trailer on YouTube. Needs a free TMDB API key from themoviedb.org.
- **Continue Watching:** a row built from the Android TV Watch Next system, app channels, and recently played media from apps that report what is playing.
- **Favourites and app groups:** pin favourite apps, create your own groups, reorder or hide rows, and sort the app list.
- **Tile menu:** hold OK on any app to move it, add it to favourites or a group, hide it, lock it, open its info or uninstall it.
- **TV inputs panel:** switch between HDMI and other inputs in one step, with connected inputs shown first.
- **Parental lock:** a PIN, stored salted and hashed, protects chosen apps.
- **Wallpapers:** built-in wallpapers, your own image, a photo slideshow from a chosen folder, or film and show backdrops from TMDB.
- **At a glance:** the clock, Wi-Fi and Bluetooth status, and optional local weather.
- **Personalisation:** light or dark theme, focus colour, and when app names are shown.
- **Backup and restore:** save the whole setup to a file in Downloads and restore it after a reset or on another TV.
- **Updates:** checks for new releases once a day and installs them after verifying them.

---

## Architecture

**Presentation**
- Jetpack Compose for TV with focus-driven layouts made for D-pad navigation
- Shared components and motion tokens behind five interchangeable home layouts

**Data**
- Repositories for installed apps, groups, TV inputs, Watch Next, wallpapers, weather, TMDB and settings
- Local settings persistence and JSON backup and restore

**System integration**
- Registered as a HOME and LEANBACK launcher
- Android TV Provider for Watch Next and TV input listings
- An optional media-session listener remembers what is playing (with the user's permission)
- An accessibility service that lets the remote's Home button open Lite Home

| Area | Choice |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose for TV |
| Platform APIs | TvContract (Watch Next, TV inputs), MediaSessionManager, PackageManager |
| Storage | Local preferences, JSON backup saved to Downloads (Google TV has no file picker) |
| Performance | Baseline profiles, R8 minification and resource shrinking |
| Size | 1.3 MB release APK |

---

## Engineering highlights

**Built for low-memory TVs.** Budget TVs have little RAM, so Lite Home keeps its dependencies minimal, loads artwork lazily at the size it is drawn, and ships baseline profiles so the home screen is quick from a cold start.

**Remote-first interaction.** Every action is reachable with the D-pad and OK button. Moving a tile, opening its menu and entering a PIN were all designed as remote-control interactions, not adapted from touch.

**Uses the platform's own signals.** Continue Watching combines the system Watch Next channel with active media sessions, so it works with streaming apps that publish to Android TV without depending on any one of them.

**Privacy by design.** No account, no analytics and no server of its own. It only connects to GitHub to check for updates, to Open-Meteo for the forecast if weather is on, and to TMDB with your own key if Cinema or the TMDB wallpaper is on. The parental PIN is never stored in plain text, and the media listener reads only what apps announce as playing, never notification content.

**Designed before it was built.** The design system, every home layout, the settings, the tile menu and the empty and error states were mocked up and refined first, then built to match.

---

## About

Designed and built by **Matt**.

[Profile](https://github.com/dracxt)

This product uses the TMDB API but is not endorsed or certified by TMDB.
