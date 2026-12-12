# NasPilot setup guide

Back to the [README](../README.md).

## Services

Open the drawer, choose **Settings**, set up each service, tap **Test connection**, then **Save**.

| Service | URL example | Credentials |
|---|---|---|
| Sonarr | `http://192.168.1.10:8989` | API key (Settings → General) |
| Radarr | `http://192.168.1.10:7878` | API key |
| Prowlarr | `http://192.168.1.10:9696` | API key |
| qBittorrent | `http://192.168.1.10:8080` | Web UI username/password, **or** an API key (5.2+, `qbt_…`) |
| Transmission | `http://192.168.1.10:9091` | RPC username/password if authentication is on |
| Deluge | `http://192.168.1.10:8112` | Web UI password (the app connects the Web UI to its daemon) |
| µTorrent | `http://192.168.1.10:8080` (with or without `/gui`) | Web UI username/password |
| rTorrent | `http://192.168.1.10/RPC2`, or ruTorrent's `http://192.168.1.10/rutorrent/plugins/rpc/rpc.php` | HTTP basic auth if your web server / ruTorrent asks for it |
| Synology | `https://192.168.1.10:5001` | DSM **administrator** account; enable "Trust self-signed certificate" for the default DSM cert |
| Portainer | `https://192.168.1.10:9443` | access token (recommended) or Portainer username/password |
| Docker Engine | `http://192.168.1.10:2375` | optional bearer token |
| TMDb | – | v3 API key or v4 read access token (free at themoviedb.org) |
| OMDb | – | optional free key (omdbapi.com) for IMDb ratings |
| Plex | `http://192.168.1.10:32400` | tap **Sign in with Plex**, or paste an X-Plex-Token |
| Tautulli | `http://192.168.1.10:8181` | API key (Settings → Web Interface → API) |
| Tracearr | `http://192.168.1.10:3000` | public API key `trr_pub_…` (Settings → General) |
| Jellystat | `http://192.168.1.10:3000` | API key (Settings → API Keys) |

* If a service runs behind a reverse proxy sub-path, include it in the URL
  (`https://home.example.com/sonarr`). The **Fallback URL** is tried when the main one is unreachable,
  e.g. LAN address first and then a Tailscale/VPN address.
* Download clients and Docker backends each have **one page**: **Settings → Download client** and
  **Settings → Docker**. Pick the one you use, fill in its connection and tap **Save & use**. Each
  client keeps its own settings, so you can switch back later; **Turn off** disables one. If the
  chosen client isn't set up, any other one that is gets used.

## Deluge, µTorrent and rTorrent notes

* **Deluge**: labels need Deluge's *Label* plugin, and the plugin only allows lower-case labels.
  Deluge has no force start, so the app resumes the torrent and moves it to the top of the queue.
* **µTorrent**: the Web UI can't set a label or add paused, so the app does it right after adding a
  magnet link. That isn't possible for a `.torrent` URL.
* **rTorrent**: a bare address means `/RPC2`. Labels are ruTorrent's (`custom1`). **Delete with
  files** relies on ruTorrent's *erasedata* plugin; plain rTorrent only removes the torrent.
* Deluge, µTorrent and rTorrent have no global alternative-speed mode, so that button is hidden.

## qBittorrent behind a VPN container (pia, gluetun, …)

When qBittorrent uses another container's network (`network_mode: container:pia` or
`service:vpn`), its Web UI port is published **by the VPN container**. Use the NAS IP and that
port. If the login works but every request afterwards is refused, turn off
*Options → Web UI → Enable Host header validation*, or use an API key.

qBittorrent 5.2+ answers a successful login with `204 No Content` instead of `Ok.`; NasPilot 1.1.0
and later handle both. An API key (*Options → Web UI → API key*) skips the cookie login entirely
and is the most reliable option.

## Choosing a Docker backend

**Synology Container Manager (recommended on a Synology).** The app signs in to DSM the way the
web UI does and uses Container Manager's own API, so projects get **Build** and **Clean** exactly
like in DSM. Use a dedicated admin account if you can. If the account has 2-factor authentication,
the app asks for the code once and then remembers the device.

> Synology doesn't document this API. It was tested against the calls DSM 7.2's UI makes;
> a future DSM update could change it. If something breaks, switch to the Docker Engine backend.

**Portainer.** If you already run Portainer, this is the easiest choice: it talks to Docker for
you, so there is no Docker port to expose. Everything on the Containers screen goes through
Portainer's Docker proxy.

* **Auth:** create an access token in Portainer (*My account → Access tokens*) and paste it into
  NasPilot. A Portainer username and password also work; the login session is renewed
  automatically.
* **Environments:** if Portainer manages several Docker hosts, chips at the top of the Containers
  screen switch between them. Kubernetes environments are not shown.
* **Projects:** your Portainer **stacks** can be started, stopped, restarted, and **pulled & redeployed**.
  Git stacks re-pull the repository; editor/upload stacks are redeployed from their stored compose
  file with the same environment variables. Compose projects Portainer didn't create (for example
  Synology Container Manager projects) also appear, with start/stop/restart only.
* Portainer's default HTTPS port 9443 uses a self-signed certificate: turn on *Trust self-signed
  certificate*, or use the HTTP port 9000 on your LAN.

**Docker Engine API (any Docker host).** Expose the API safely with a socket proxy instead of
opening the Docker socket. Create this as a Container Manager project:

```yaml
services:
  docker-proxy:
    image: tecnativa/docker-socket-proxy
    container_name: docker-proxy
    restart: unless-stopped
    environment:
      CONTAINERS: 1
      IMAGES: 1
      INFO: 1
      POST: 1            # needed for start/stop/restart
      ALLOW_START: 1
      ALLOW_STOP: 1
      ALLOW_RESTARTS: 1
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    ports:
      - "2375:2375"
```

Projects are grouped by the `com.docker.compose.project` label. Start/stop/restart act on every
container in the group. Build/redeploy needs the Synology or Portainer backend, and Clean needs Synology.

**Security:** only expose port 2375 on your LAN or VPN, never through your router.

## Notifications

**Settings → Notifications** has three switches:

* **New episodes downloaded**: Sonarr imports, grouped per show ("Severance: 2 new episodes (S02E03–S02E04)").
* **New movies downloaded**: Radarr imports.
* **Container stopped**: a container that was running has stopped or crashed. Stopping a container
  or project from NasPilot doesn't trigger an alert.

Android grants permission to post notifications on first use (Android 13+). Checks run in the
background through WorkManager every 15 min to 3 h (your choice). 15 minutes is Android's
minimum, and battery saver can delay checks further. Tapping a notification opens the show, the
movie or the Containers screen. **Send test** and **Check now** confirm the setup.

The first check after a switch is turned on only records what already exists, so you aren't
flooded with old downloads.

## Plex suggestions

Discover adds **Top picks from your Plex history** and **Because you watched …** shelves on the
Movies and TV tabs. NasPilot reads your recent plays (most recent movies, and the shows you've
watched the most episodes of), matches them to TMDb through Plex's IMDb/TMDb/TVDB ids, and ranks
TMDb's recommendations. Titles recommended for several things you watched rank first. Anything
already in Sonarr/Radarr or already watched is left out. By default only the server owner's
history is used; turn off **Only my watch history** in Plex settings to include family and friends.

