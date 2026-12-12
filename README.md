# 🎧 Spotify Playlist Downloader (Janix)

### 📊 Project Overview
**Janix** is a personal app that turns a **Spotify playlist link** into a folder of **tagged MP3s**. It reads the playlist from Spotify, finds every song on YouTube, and scores each result on how well it matches the original. It then shows you which matches are safe and which need a second look.

You can play the full YouTube track or the Spotify original, compare versions side by side, and pick the one you want. Then download everything as MP3s with the cover art, artist, album and lyrics filled in. It runs on **Windows** in the browser and as an **Android app**, and needs no Spotify Premium.

> 🔒 **Source code is private, available on request.**

### 📷 App Preview

**Laptop (Windows)**

![Import a playlist](screenshots/laptop-1-import.jpg)
![Playlist: every song matched, with a verdict](screenshots/laptop-2-playlist.jpg)
![Pick a version while it plays](screenshots/laptop-3-pick-a-version.jpg)
![Downloaded MP3s](screenshots/laptop-4-downloaded.jpg)
![Light mode](screenshots/laptop-5-light-mode.jpg)

**Phone (Android app)**

<p>
  <img src="screenshots/phone-1-import.jpg" width="19%" alt="Import a playlist">
  <img src="screenshots/phone-2-playlist.jpg" width="19%" alt="Playlist">
  <img src="screenshots/phone-3-pick-a-version.jpg" width="19%" alt="Pick a version">
  <img src="screenshots/phone-4-find-a-song.jpg" width="19%" alt="Find a song in a playlist">
  <img src="screenshots/phone-5-downloaded.jpg" width="19%" alt="Downloaded MP3s">
</p>

### 🛠️ Tech Stack
* **Engine:** Python 3.12 with FastAPI / Starlette and Uvicorn, and SQLite for playlists, picks and downloads
* **Spotify & YouTube:** SpotifyScraper (reads public playlists without an account), yt-dlp
* **Audio:** FFmpeg (MP3 at 128–320 kbps), Mutagen (ID3 tags, cover art, lyrics from LRCLIB)
* **Screens:** plain HTML, CSS and JavaScript, with one layout for laptops and one for phones
* **Android:** Kotlin app that runs the same Python engine through Chaquopy, with FFmpeg and QuickJS built for Android
* **Build & test:** GitHub Actions builds the signed APK and the Windows package and tests the APK on an Android emulator on every change

### 🔍 Key Features
* **Match scoring:** every YouTube result is scored against the Spotify song: length, official audio, artist, and versions you didn't ask for (live, slowed, sped up, remix). Each song gets a verdict: *Good match*, *Check it* or *Likely different*.
* **Listen before you download:** play the full YouTube track or the Spotify original from a player bar, then switch between them to compare.
* **Pick, add or remove:** change the main version, keep extra versions of the same song (e.g. a soundtrack version), or remove songs you already have so *Download all* skips them.
* **Find a song fast:** search inside a 100+ song playlist to fix one track without scrolling.
* **Stays in sync with Spotify:** checks your playlists for songs added on Spotify, so you download only the new ones. Songs taken off Spotify are flagged, and your MP3s are kept.
* **Ready-to-use MP3s:** one folder per playlist, with cover art, artist, album, year and lyrics inside each file.
* **Phone access:** scan a QR code to use the laptop version from a phone on the same Wi-Fi, or install the Android app, with a now-playing notification and media controls.
* **Light and dark mode**

### ⚙️ How It Works
1. Paste a public Spotify playlist, album or song link.
2. Janix reads the songs and searches YouTube for each one, ranking the results.
3. Check the songs marked *Check it*, then click **Download all**.
4. MP3s are saved to `Music/Janix/<playlist name>` on the laptop or phone.

### 📝 Note
A personal project built for my own use, to keep offline copies of music I listen to. Please respect artists' rights and YouTube's and Spotify's terms in your country.
