# 🎧 Spotify Playlist Downloader (Janix)

### 📊 Project Overview
**Janix** is a personal app that turns a **Spotify playlist link** into a folder of **tagged MP3s**. It reads the playlist from Spotify, finds every song on YouTube, and scores each result on how well it matches the original. It then shows you which matches are safe and which need a second look.

You can play the full YouTube track or the Spotify original, compare versions side by side, and pick the one you want. Then download everything as MP3s with the cover art, artist, album and lyrics filled in. It runs on **Windows** in the browser and as an **Android app**, and needs no Spotify Premium.

> 🔒 **Source code is private, available on request.**

### 🆕 What's New in 1.0.20 (December 2026)
* **Your photo, your way:** a small camera button on your picture opens Change photo or Remove photo. Before a new photo is saved you can drag it and zoom in or out, so it sits right in the circle. Playlist covers you upload get the same square cropper.
* **A default picture in Janix orange** when you have no photo, on your profile, in the top bar and in Wrapped.
* **Play starts over:** the play buttons in search and on a song page start the song again from the top. The player bar's button still pauses.
* **You can feel the clicks:** every button gives a tiny press when you click it, and the light/dark button spins the sun into a moon.
* **Recently played** also shows songs you played from search that aren't in your library yet, tagged "Not in Janix yet". They don't count in Wrapped.
* **The song that's playing stands out:** an orange edge, a soft tint and moving bars on its row, in playlists, Favorites, Downloaded and artist pages.
* **Lyrics and Queue buttons** open the side panel and close it again, and stay lit while it's open. The lyrics' scrollbar is now thin and dark.
* **Clear removed songs:** a Clear button in a playlist's Removed tab takes them off the list for good, and Spotify won't add them back.
* **Reset all to Spotify's** in Song details puts the original title, artist and cover back; nothing changes until you press Save.
* **Mini player:** the heart works for every song, a + button adds the song to any playlist right inside the window, and right-click gives a quick menu. It follows light/dark mode instantly, and its button closes it.
* **Fixes:** no cover.jpg in the folder when Download cover is off, and a softer highlight in the search list in dark mode.

### 🕘 1.0.19
One search for everything, song pages, playlist menus, folders and your own order, playlist covers, sorting, a wider lyrics panel, a downloads list, Jump back in, a profile, artist pages, a mini player, crossfade, library backup, fixing lyrics, and Undo.

### 🕘 1.0.17
Favorites, Add to any playlist, song menus, and selecting or dragging several songs at once.

### 📷 App Preview

**Laptop (Windows)**

![Your photo: the camera button's menu](screenshots/laptop-13-photo-menu.jpg)
![Adjust your photo before it's saved](screenshots/laptop-14-adjust-your-photo.jpg)
![The playing song's row, with the Lyrics button lit](screenshots/laptop-15-playing-row-and-lyrics.jpg)
![Mini player: add the song to a playlist](screenshots/laptop-16-mini-player-add-to-playlist.jpg)
![Recently played, including a song not in Janix yet](screenshots/laptop-17-recently-played.jpg)
![Clear the removed songs](screenshots/laptop-18-clear-removed.jpg)
![Jump back in: your recent playlists and songs](screenshots/laptop-01-jump-back-in.jpg)
![One search for your songs, playlists and new songs from YouTube](screenshots/laptop-02-search-everything.jpg)
![Song page with every YouTube version](screenshots/laptop-03-song-page.jpg)
![Right-click a playlist; playlists grouped in a folder](screenshots/laptop-04-playlist-menu-and-folders.jpg)
![Drag the lyrics panel wider](screenshots/laptop-05-wider-lyrics-panel.jpg)
![Downloads list in the top bar](screenshots/laptop-06-downloads-list.jpg)
![Artist page](screenshots/laptop-07-artist-page.jpg)
![Profile, in light mode](screenshots/laptop-08-profile-light-mode.jpg)
![Mini player window](screenshots/laptop-09-mini-player.jpg)
![Crossfade and library backup](screenshots/laptop-10-crossfade-and-backup.jpg)
![A folder plays as one mix](screenshots/laptop-11-folder.jpg)
![Wrapped with your name](screenshots/laptop-12-wrapped-with-your-name.jpg)

**Phone (Android app)**

<p>
  <img src="screenshots/phone-01-home.jpg" width="23%" alt="Home">
  <img src="screenshots/phone-02-search-tab.jpg" width="23%" alt="Search tab">
  <img src="screenshots/phone-03-song-page.jpg" width="23%" alt="Song page">
  <img src="screenshots/phone-04-playlist-menu.jpg" width="23%" alt="Playlist menu">
</p>
<p>
  <img src="screenshots/phone-05-folders.jpg" width="23%" alt="Folders">
  <img src="screenshots/phone-06-downloads.jpg" width="23%" alt="Downloads">
  <img src="screenshots/phone-07-profile.jpg" width="23%" alt="Profile">
  <img src="screenshots/phone-08-artist-light-mode.jpg" width="23%" alt="Artist page, light mode">
</p>
<p>
  <img src="screenshots/phone-09-photo-menu.jpg" width="23%" alt="Your photo menu">
  <img src="screenshots/phone-10-playing-row.jpg" width="23%" alt="The playing song's row">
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
* **Find anything fast:** one search across all your songs and playlists, plus new songs from YouTube, and a search inside each playlist.
* **Stays in sync with Spotify:** checks your playlists for songs added on Spotify, so you download only the new ones. Songs taken off Spotify are flagged, and your MP3s are kept.
* **A full music player:** play a whole playlist with shuffle, repeat and crossfade, a queue you can add to and reorder, and synced lyrics that follow the song (and that you can fix). On a laptop, Lyrics and the Queue open in a side panel you can widen, or in a mini player window that stays on top.
* **Favorites and your own playlists:** heart a song to save it to Favorites, add songs to any playlist from a menu or by dragging, select several songs at once, make playlists in Janix, give them your own covers, group them in folders, drag them into your own order, drag songs into order, move or copy songs between playlists, and add songs that aren't on Spotify.
* **Wrapped:** a monthly and yearly recap of what you played (top songs, artists, minutes, streaks) as an animated recap or shareable cards, counted on your own device. Combine your listening with a friend's by scanning a QR code.
* **A look that follows the music:** the background and the top edge of the player bar take the colour of the song's cover art, in light and dark mode.
* **Ready-to-use MP3s:** one folder per playlist, with cover art, artist, album, year and lyrics inside each file.
* **Your library, backed up:** one file with your playlists, picks, Favorites, covers, settings and Wrapped plays, made by hand or automatically, and restored on another laptop.
* **Phone access:** scan a QR code to use the laptop version from a phone on the same Wi-Fi, or install the Android app, with a now-playing notification and media controls.

### ⚙️ How It Works
1. Paste a public Spotify playlist, album or song link.
2. Janix reads the songs and searches YouTube for each one, ranking the results.
3. Look over the songs marked *Check*, then click **Download all**.
4. MP3s are saved to `Music/Janix/<playlist name>` on the laptop or phone.

### 📝 Note
A personal project built for my own use, to keep offline copies of music I listen to. Please respect artists' rights and YouTube's and Spotify's terms in your country.
