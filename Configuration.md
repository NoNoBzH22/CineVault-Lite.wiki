
# Environment Variables

Configure these variables in your `docker-compose.yml` or `.env` file to enable all features.

### 🔐 Security & Access

| Variable | Description | Required |
| :--- | :--- | :--- |
| `API_PASSWORD` | The password to access the CineVault Lite dashboard. | **Yes** |
| `LOGIN_EMAIL` | (Optional) Used for internal Puppeteer logic if needed. | No |
| `SECRET` | Session secret key (random string). | **Yes** |

### 📽️ JDownloader & Plex

| Variable | Description | Example |
| :--- | :--- | :--- |
| `JD_HOST` | IP address of your JDownloader instance. | `192.168.1.50` |
| `JD_API_PORT` | Port for MyJDownloader API (usually 3128). | `3128` |
| `PLEX_IP` | IP address of your Plex Server. | `192.168.1.50` |
| `PLEX_TOKEN` | Your Plex X-Plex-Token. | `kjsd78...` |

### 🎵 Spotify (Music Hub)

Required for `SpotDL` and Playlist Sync. You can get these from the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard).

| Variable | Description |
| :--- | :--- |
| `SPOTIFY_CLIENT_ID` | Your Spotify Client ID. |
| `SPOTIFY_CLIENT_SECRET` | Your Spotify Client Secret. |

### 📂 Paths (Docker Volumes)

Ensure these match your container volume mappings.

| Variable | Description | Default |
| :--- | :--- | :--- |
| `JD_WATCH` | Path where `.crawljob` files are sent for JD to pick up. | `/downloads` |
| `MUSIC_PATH` | Path where music is downloaded. | `/musik` |