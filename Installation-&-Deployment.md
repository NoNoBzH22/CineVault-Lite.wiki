
# Installation Guide

The recommended way to deploy CineVault Lite is via **Docker**.

### Prerequisites

* Docker & Docker Compose
* A running instance of **JDownloader 2** (Headless or GUI)
* A **Plex Media Server**
* **Spotify Developer Credentials** (for Music features)

### 🐳 Docker Compose

Create a `docker-compose.yml` file with the following configuration:

```yaml
version: '3.8'

services:
  cinevault-lite:
    image: ghcr.io/ton-user/cinevault-lite:latest # Or build locally
    container_name: cinevault-lite
    restart: unless-stopped
    ports:
      - "3000:3000" # Web Interface
      - "5901:5901" # VNC (Optional debug)
    environment:
      - PLEX_URL=http://YOUR_PLEX_IP:32400
      - PLEX_TOKEN=your_plex_token
      - JD_HOST=YOUR_JD_IP
      - JD_API_PORT=3128
      - SPOTIFY_CLIENT_ID=your_spotify_id
      - SPOTIFY_CLIENT_SECRET=your_spotify_secret
      - API_PASSWORD=secure_password_for_login
      # See Configuration page for full list
    volumes:
      - ./config:/app/config
      - /path/to/downloads:/downloads
      - /path/to/music:/musik

```

### 🔨 Manual Build

If you prefer to build the image yourself:

1. Clone the repository:
```bash
git clone [https://github.com/ton-user/cinevault-lite.git](https://github.com/ton-user/cinevault-lite.git)
cd cinevault-lite

```


2. Build the Docker image:
```bash
docker build -t cinevault-lite .

```


3. Run with Docker Compose (configured with `image: cinevault-lite`).