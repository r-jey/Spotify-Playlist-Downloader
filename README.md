# 🎧 Spotify Playlist Downloader (Janix)

### 📊 Project Overview
**Janix** is a personal app that turns a **Spotify playlist link** into a folder of **tagged MP3s**. It reads the playlist from Spotify, finds every song on YouTube, and scores each result on how well it matches the original. It then shows you which matches are safe and which need a second look.

You can play the full YouTube track or the Spotify original, compare versions side by side, and pick the one you want. Then download everything as MP3s with the cover art, artist, album and lyrics filled in. It runs on **Windows** in the browser and as an **Android app**, and needs no Spotify Premium.

> 🔒 **Source code is private, available on request.**

### 🆕 What's New in 1.0.19 (December 2026)
* **One search for everything:** a search box in the top bar finds your songs, your playlists, and songs that aren't in Janix yet, straight from YouTube. Preview, add or download a new song without leaving the page. Paste a Spotify or YouTube link and it shows the best match. On the phone, Search has its own tab.
* **Song page:** open any result to see the song with every YouTube version, closest to the Spotify length first. Pick one, play it, add it to a playlist or download it.
* **Playlist menus:** right-click a playlist (or press and hold on a phone) to play, shuffle, queue, download, pin, rename, change the cover, copy or delete it.
* **Your own order and folders:** drag playlists in the sidebar to reorder them, and group them in folders. A folder plays as one big shuffled mix.
* **Playlist covers:** keep Spotify's cover, use a 2×2 mix of the first songs, pick a song's cover, or upload a picture.
* **Sorting:** sort a playlist's songs by title, artist, album, date added, length or what needs review, without changing the playlist itself.
* **Wider lyrics panel:** drag the panel's edge to make it wider. The lyrics keep their size and use the extra room to wrap less.
* **Downloads list:** a download button in the top bar shows what's saving, waiting, failed or done today, with pause, cancel and retry.
* **Jump back in:** the start page greets you and shows your recent playlists and recently played songs.
* **Profile:** a name and photo, kept on your own device (no account, no email). They also show up in Wrapped.
* **Artist pages:** click an artist's name to see all their songs in your library, plus more by them on YouTube.
* **Mini player:** a small window that stays on top, with the cover, lyrics or the queue and all the controls (Chrome and Edge on Windows).
* **Crossfade:** blend songs into each other, from 1 to 10 seconds, without crossfading songs from the same album.
* **Library backup:** back up playlists, picks, Favorites, covers, settings and Wrapped plays to one file (weekly or monthly if you like), and restore it on another laptop.
* **Fix lyrics:** pick other lyrics, paste your own and time them by tapping along, or turn lyrics off for a song.
* **Undo:** removing a song shows an Undo button.

### 🕘 1.0.17
Favorites, Add to any playlist, song menus, and selecting or dragging several songs at once.

### 📷 App Preview

**Laptop (Windows)**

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
