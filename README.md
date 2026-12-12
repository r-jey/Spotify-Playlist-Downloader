# 🎧 Spotify Playlist Downloader (Janix)

### 📊 Project Overview
**Janix** is a personal app that turns a **Spotify playlist link** into a folder of **tagged MP3s**. It reads the playlist from Spotify, finds every song on YouTube, and scores each result on how well it matches the original. It then shows you which matches are safe and which need a second look.

You can play the full YouTube track or the Spotify original, compare versions side by side, and pick the one you want. Then download everything as MP3s with the cover art, artist, album and lyrics filled in. It runs on **Windows** in the browser and as an **Android app**, and needs no Spotify Premium.

> 🔒 **Source code is private, available on request.**

### 🆕 What's New in 1.0.16 (December 2026)
* **Favorites:** tap the heart on any song to save it to Favorites, a playlist that always sits first, with the newest likes on top. The heart is in the player bar, the full player, the lyrics panel and the phone's lock screen.
* **Add to any playlist:** on a laptop, the **+** on each song (and in the player bar) opens a list of your playlists with a search box. Tick or untick to add or remove, and it saves right away. The **+** turns into an orange tick when the song is already saved somewhere.
* **Song menus:** right-click a song or the player bar on a laptop, or press and hold on a phone (or tap **⋯**), for Play next, Add to queue, Favorites, Add to playlist, Change version, Song details and more.
* **Drag and select:** drag songs onto a playlist in the sidebar. Use **Select** (or Ctrl/Shift-click) to pick several songs, then favorite, add, queue or remove them together.
* **Player bar:** a soft tint of the song's colour along the top edge instead of a glow.
* **Shorter match words:** *Good*, *Check*, *Different*, and *Review* for songs to look at.
* **Fixes:** switching light/dark in Settings no longer jumps the page, lyrics always follow the theme, and the song table fits smaller laptop windows.

### 🕘 1.0.15
A new background in dark and light mode, a playlists list on the left, and lyrics and the queue in a side panel on laptops.

### 📷 App Preview

**Laptop (Windows)**

![Import a playlist, with your playlists and Favorites on the left](screenshots/laptop-01-import.jpg)
![Playlist: every song matched, with a verdict](screenshots/laptop-02-playlist.jpg)
![Pick a version while it plays](screenshots/laptop-03-pick-a-version.jpg)
![Synced lyrics in a side panel](screenshots/laptop-04-lyrics.jpg)
![The queue, in light mode](screenshots/laptop-05-queue-light-mode.jpg)
![Add a song to any playlist with +](screenshots/laptop-06-add-to-playlist.jpg)
![Right-click a song for its menu](screenshots/laptop-07-right-click-menu.jpg)
![Select several songs at once](screenshots/laptop-08-select-songs.jpg)
![Favorites: your liked songs](screenshots/laptop-09-favorites.jpg)
![Wrapped: your listening recap](screenshots/laptop-10-wrapped.jpg)

**Phone (Android app)**

<p>
  <img src="screenshots/phone-01-import.jpg" width="23%" alt="Import a playlist">
  <img src="screenshots/phone-02-playlist.jpg" width="23%" alt="Playlist">
  <img src="screenshots/phone-03-pick-a-version.jpg" width="23%" alt="Pick a version">
  <img src="screenshots/phone-04-lyrics.jpg" width="23%" alt="Synced lyrics">
</p>
<p>
  <img src="screenshots/phone-05-song-menu.jpg" width="23%" alt="Song menu">
  <img src="screenshots/phone-06-select.jpg" width="23%" alt="Select several songs">
  <img src="screenshots/phone-07-your-playlists.jpg" width="23%" alt="Your playlists">
  <img src="screenshots/phone-08-wrapped.jpg" width="23%" alt="Wrapped">
</p>

### 🛠️ Tech Stack
* **Engine:** Python 3.12 with FastAPI / Starlette and Uvicorn, and SQLite for playlists, picks and downloads
* **Spotify & YouTube:** SpotifyScraper (reads public playlists without an account), yt-dlp
* **Audio:** FFmpeg (MP3 at 128–320 kbps), Mutagen (ID3 tags, cover art, lyrics from LRCLIB)
* **Screens:** plain HTML, CSS and JavaScript, with one layout for laptops and one for phones
* **Android:** Kotlin app that runs the same Python engine through Chaquopy, with FFmpeg and QuickJS built for Android
* **Build & test:** GitHub Actions builds the signed APK and the Windows package and tests the APK on an Android emulator on every change

### 🔍 Key Features
* **Match scoring:** every YouTube result is scored against the Spotify song: length, official audio, artist, and versions you didn't ask for (live, slowed, sped up, remix). Each song gets a verdict: *Good*, *Check* or *Different*.
* **Listen before you download:** play the full YouTube track or the Spotify original from a player bar, then switch between them to compare.
* **Pick, add or remove:** change the main version, keep extra versions of the same song (e.g. a soundtrack version), or remove songs you already have so *Download all* skips them.
* **Find a song fast:** search inside a 100+ song playlist to fix one track without scrolling.
* **Stays in sync with Spotify:** checks your playlists for songs added on Spotify, so you download only the new ones. Songs taken off Spotify are flagged, and your MP3s are kept.
* **A full music player:** play a whole playlist with shuffle and repeat, a queue you can add to and reorder, and synced lyrics that follow the song. On a laptop, Lyrics and the Queue open in a side panel next to the playlist.
* **Favorites and your own playlists:** heart a song to save it to Favorites, add songs to any playlist from a menu or by dragging, select several songs at once, make playlists in Janix, rename them, drag songs into order, move or copy songs between playlists, and add songs that aren't on Spotify.
* **Wrapped:** a monthly and yearly recap of what you played (top songs, artists, minutes, streaks) as an animated recap or shareable cards, counted on your own device. Combine your listening with a friend's by scanning a QR code.
* **A look that follows the music:** the background and the top edge of the player bar take the colour of the song's cover art, in light and dark mode.
* **Ready-to-use MP3s:** one folder per playlist, with cover art, artist, album, year and lyrics inside each file.
* **Phone access:** scan a QR code to use the laptop version from a phone on the same Wi-Fi, or install the Android app, with a now-playing notification and media controls.

### ⚙️ How It Works
1. Paste a public Spotify playlist, album or song link.
2. Janix reads the songs and searches YouTube for each one, ranking the results.
3. Look over the songs marked *Check*, then click **Download all**.
4. MP3s are saved to `Music/Janix/<playlist name>` on the laptop or phone.

### 📝 Note
A personal project built for my own use, to keep offline copies of music I listen to. Please respect artists' rights and YouTube's and Spotify's terms in your country.
