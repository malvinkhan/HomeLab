# Changelog

Newest entries first.

- Added: second Samba share `Media` for the media library (`/home/mediaserver/media`: `movies`, `tv`, `downloads`). Read-only by default so Sonarr and Radarr are not disturbed. Movies play directly in VLC or Infuse with no transcoding; Jellyfin stays the main way to watch.
- Lesson: `docker inspect <container> --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'` shows the real host path for a container mount, which is what Samba needs. `testparm -s` hides default settings, so `read only = yes` doesn't show.

## 2026-12-22

- Added: Samba file share on the MediaServer (`KhanShare`, `/srv/share`) for file drop and access from phones and laptops, over LAN or Tailscale.
- Notes: private share (named user only, no guest), not exposed to the internet. Remote access is Tailscale only.
- Lesson: iOS Files shows Read-Only at the server's share list. Connect to the full `smb://<address>/KhanShare` path, and eject and reconnect after any fix.
- Lesson: if the share looks broken, check that the `path =` folder exists (`testparm -s`) and test with `smbclient //localhost/KhanShare -U <user>`.
- Next: DHCP reservation, backups, move the share to the NAS.

## 2026-10-04
- **Changed:** moved n8n from the Nebula PC to the MediaServer, so workflows now run 24/7. Schedules, Telegram triggers and notifications no longer depend on the Nebula PC being on.
- **Changed:** Ollama stays on the Nebula PC because it needs the GPU. n8n on the MediaServer now reaches it over Tailscale, using the Nebula PC's Tailscale address instead of a local address. Ollama is only reachable over Tailscale, not exposed publicly.
- **Changed:** the receipt-to-warranty workflow was moved across as-is, apart from its Ollama request now pointing at the Nebula PC.
- **Known limitation:** AI steps only work while the Nebula PC is on. A receipt sent while it is off fails at the Ollama step. Options are tracked in the roadmap in the [README](README.md).
- **Lesson:** `host.docker.internal` points at the machine running the n8n container. After the move, the Ollama step failed with a connection error until its URL was changed to the Nebula PC's address. Check for hard-coded host addresses whenever a workflow moves between machines.
- **Notes:** new architecture and n8n-to-Ollama diagrams are in the [README](README.md) and on the Notion HomeLab page.

## 2026-09-30
- **Added:** n8n receipt-to-warranty tracker. A photo sent to a Telegram bot is read by a local vision model on Ollama (`qwen2.5vl:7b`), which extracts the item, retailer, price, purchase date and any printed warranty period or return window. A row is logged in the Notion Warranties database with the receipt image attached, and a daily 8am check messages me when coverage ends in the next 30 days. Workflow export and setup notes are in [`n8n/`](n8n/README.md).
- **Rule:** use the warranty printed on the receipt, otherwise the printed return window, otherwise record Coverage Type "None". No default warranty is assumed.
- **Changed:** Notion Warranties database gained Coverage Type and Coverage End columns, so warranties and return windows share one expiry date and one reminder check.
- **Changed:** replaced the Telegram webhook trigger with polling (every minute). n8n runs on localhost and Telegram only delivers webhooks to public HTTPS URLs. Polling needs a dedicated bot, because a bot with a webhook set cannot be polled.
- **Lesson:** Llama 3.1 8B is text-only, so receipt reading needed a vision-capable model. Local models misread receipts more often than hosted ones, so the Telegram confirmation reply shows exactly what was logged.

## 2026-09-28
- Started formal documentation of the homelab (this repo)
- Documented: the Acer laptop is currently serving as the MediaServer
- Planned: NAS server for cloud storage
- Sourced hardware for an extreme-low-budget NAS build: Topton N5105 motherboard, salvaged 2x8GB RAM, Jonsbo N2 case, 500W SilverStone EX500-B PSU, and 4x 6TB used data centre HDDs (Facebook Marketplace)

## 2026-09-25
- **Fixed:** Jellyseerr login failure ("Something went wrong while trying to sign in"). Jellyfin had moved to 12.1.0 (likely via a Watchtower auto-update) while Jellyseerr was on 2.7.3, and the two were incompatible. Logs showed constant 401 errors from Jellyfin, and a freshly generated API key tested directly against Jellyfin still returned 401, which ruled out the key and the network.
- **Changed:** replaced Jellyseerr with Seerr 3.4.1 (`ghcr.io/seerr-team/seerr:latest`), run with `docker run` using the existing config, port 5055 and the `mediaserver_default` network. Settings migrated automatically.
- **Lesson:** auto-updates can break paired apps when one side jumps a major version. Pin or exclude version-sensitive containers from Watchtower.

## 2026-09-08
- **Fixed:** Homepage Jellyfin widget error ("Unexpected end of JSON input"). Homepage was calling Jellyfin's old `/emby/` API endpoints, which Jellyfin 12.0.0 removed, so every widget call returned a 404. Jellyfin itself, the API key and Tailscale connectivity were all confirmed working.
- **Changed:** commented out the Jellyfin widget block in `services.yaml` (app link kept) until Homepage supports Jellyfin 12.
- **Next:** pull the latest Homepage and uncomment the widget once a fix ships.

## Earlier work (mid 2026)
- Built the Nebula PC (Ryzen 7 7800X3D, RTX 5070 Ti) running Ollama and n8n, after selling the previous i5-9400F + RTX 2060 PC
- Re-purposed an old Acer laptop as the MediaServer, installing Debian Linux and managing it over SSH from the Nebula PC
- Built an automated media request pipeline (Radarr, Sonarr, qBittorrent) connected via API keys
- Added Tailscale for secure remote access, so the media library works on the go
- Added Vaultwarden and Home Assistant (Tapo cameras, Google Calendar integration)
- Added an n8n Telegram webhook pipeline for receipt tracking
- Added a Notion finance tracker (Transactions and Warranties databases)
- Added automated notification webhooks for new movies/shows added. User will be aware of completed requests
- Fixed the Jellyfin/Sonarr season folder structure
