
# CineVault Lite

**CineVault Lite** is a lightweight, responsive web dashboard designed to bridge the gap between your media sources and your home server. It acts as a central hub to manage **JDownloader**, **Plex**, and **Music** downloads without the clutter.

### Key Features

* **Direct Download Manager:** Manually send links (1fichier, etc.) directly to your JDownloader instance with custom package names.
* **Music Hub:**
    * **Download:** Grab tracks from Spotify or YouTube via `SpotDL`.
    * **Sync:** Synchronize Spotify playlists directly to your Plex library using `Spotipy`.
* **Real-time Monitoring:** View active JDownloader downloads and progress bars in real-time.
* **Plex Integration:** Trigger library scans remotely and manage playlists.
* **Mobile First:** A clean, dark-themed UI that works perfectly on mobile devices.

---

### Architecture

CineVault Lite is built with:
* **Frontend:** HTML5, CSS3, Vanilla JS (No heavy frameworks).
* **Backend:** Node.js (Express).
* **Core Tools:** Puppeteer, SpotDL, PlexAPI (Python).