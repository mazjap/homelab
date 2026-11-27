# OTA test builds

A catalog of iPhone test builds, reachable at home or over WireGuard. A Mac builds and uploads them with `ota-build`; the phone installs them from Safari. The site's name is in `.env` as `OTA_HOST` (examples here use `apps.example.com`).

| File | What it is |
|---|---|
| `nginx.conf` | Config for the `ota-web` container (10.2.0.27 on `pihole_net`, no host port). JSON directory listings under `/builds/`, `text/xml` for manifests, `application/octet-stream` for IPAs, no caching for the page and listings. |
| `www/index.html` | The catalog page. It reads the listings and each build's `meta.json`, groups builds by app, newest first. |
| `builds/` | Uploaded builds, `<bundle id>/<build id>/{app.ipa,manifest.plist,meta.json}`. Not in git. |
| `mac/ota-build`, `mac/ota-build.env.example` | The Mac's build script (installed at `~/.claude/bin/ota-build`) and a template for its config (`~/.config/ota-build.env`, which holds the real host, team ID and device UDID). |

Outside this folder:

- **NPM**: proxy host `apps.example.com -> http://10.2.0.27:80` on a Let's Encrypt wildcard certificate for `*.example.com` (DNS challenge through a Cloudflare token limited to that one zone). Force SSL and HTTP/2 on, HSTS off.
- **Pi-hole**: local DNS record `apps.example.com -> 192.168.0.40`. The domain has no public DNS records.
- **Upload key**: one line in `~jman/.ssh/authorized_keys`, `restrict,command="/usr/bin/rrsync /mnt/pistack-data/pistack/ota/builds" ssh-ed25519 …`. The Mac uses it through an `~/.ssh/config` Host (`ota-pi`). It can only read and write `builds/`.

To delete builds, remove their folders under `builds/`. The catalog only lists builds whose `meta.json` exists, and `ota-build` uploads that file last.
