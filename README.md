# NasPilot

An Android remote control for a home media server running on a Synology NAS. It covers the
*arr stack, the torrent client, Docker containers and Container Manager projects, and movie and TV
discovery, all in one app.

This repository holds NasPilot's releases and its public setup guide. The source code is not
published here.

## Download

Get the latest APK from **[Releases](https://github.com/bwrk85/NasPilot-releases/releases/latest)**
(the file named `NasPilot-X.Y.Z-release.apk`).

1. Open the release page on your phone and download the APK.
2. Open it. The first time, Android asks you to allow your browser (or file manager) to install
   apps: allow it and go back.
3. Tap **Install**.

Requires Android 8.0 or newer.

## Updates

NasPilot updates itself from this repository. Under **Settings → App updates**, leave **Check for
updates** on: the app checks each time you open it and in the background, downloads a new version
(on Wi-Fi), and asks before Android's installer replaces it. No GitHub account or token is needed.
Your settings are kept across updates.

**Won't install?** Android only installs an update signed with the same key as the installed app.
If your copy came from somewhere else (a debug or self-built APK), back up your settings
(**Settings → Backup & restore**), uninstall NasPilot, install the APK from Releases, and restore
the backup. Updates work from then on.

## What it does

| Area | Service | What you can do |
|---|---|---|
| TV Shows | **Sonarr** (v3/v4 API) | Library grid (filter/sort), 30-day calendar, queue (remove/blocklist), history, series detail with per-season monitor toggles, automatic & interactive search per episode/season, add series (monitor options, quality profile, root folder), delete, RSS sync, "search all missing" |
| Movies | **Radarr** (v3+ API) | Library grid with Missing/Downloaded/Unmonitored filters, upcoming (cinema/digital/disc), queue, history, detail with automatic & interactive search, add (minimum availability), delete |
| Indexers | **Prowlarr** (v1 API) | Indexer list with enable switch, per-indexer and "test all" tests, stats (queries/grabs/response time), health warnings, search across all indexers by category, grab via Prowlarr or send magnets straight to qBittorrent |
| Downloads | **qBittorrent** (4.x, 5.x incl. 5.2+ API keys), **Transmission** (2.x–4.x RPC), **Deluge** (1.3/2.x Web UI), **µTorrent** (Web UI) or **rTorrent / ruTorrent** (XML-RPC) | Live speeds (3 s polling), filters, pause/resume/force start/recheck/delete (with files), categories/labels, alt-speed toggle (qBittorrent, Transmission), add magnet/URL, and it opens `magnet:` links from other apps |
| Containers | **Synology Container Manager** (DSM 7.x), **Portainer** (CE/BE 2.x) *or* **Docker Engine API** | Containers grouped by project, start/stop/restart, CPU/RAM per container, published ports, logs (tail 100–5000, filter), Container Manager **projects**: start/stop/restart/build/clean, images list, NAS CPU/RAM; DSM 2FA supported (device remembered) |
| Discover | **TMDb** + **IMDb** (ratings via OMDb) | Trending/now playing/upcoming/popular/top rated, "Because you have *X*" recommendations from your own library, genre browsing, search, detail with IMDb/RT/Metacritic ratings, cast, trailer, streaming providers, recommended/similar, one-tap **Add to Radarr/Sonarr**, "in library" badges |
| Streams | **Tautulli**, **Tracearr** or **Jellystat** (or Plex directly) | Streams screen and the Dashboard "now playing" card: who is watching what, device, progress, direct play/stream or transcode, bandwidth (refreshes every 10 s); play history; plays, watch time and top shows/movies/users/platforms for 7/30/90/365 days. Pick the tool under **Settings → Stream monitoring**; with none set up, Now Playing reads Plex's own sessions |
| Plex | **Plex Media Server** | Watch history feeds Discover, and Now Playing when no monitoring tool is set up. Sign in with Plex (PIN at plex.tv/link) finds the server and token for you |
| Alerts | Sonarr, Radarr, Docker | Notifications when episodes or movies finish importing and when a running container stops; each can be switched on or off in Settings |
| Dashboard | all | Download/upload speed, active torrents, running containers, NAS load, Sonarr/Radarr queue & health, 14-day upcoming strip, trending today |

## Setup

Open the drawer, choose **Settings**, set up each service, tap **Test connection**, then **Save**.
Every settings page has a **?** that opens its guide in the app (also under **Help** in the menu).

The full guide, with the address and credentials each service needs, download client notes and
how to connect Docker safely, is in **[docs/setup.md](docs/setup.md)**.

## Privacy

NasPilot connects only to the services you set up, plus TMDb, OMDb and plex.tv when you use them,
and GitHub to check for app updates. There are no ads, analytics or accounts. Credentials are
stored only on your phone, in app-private storage.

This product uses the TMDb API but is not endorsed or certified by TMDb. IMDb data comes from OMDb.
