# Bifrost merge report — 2026-12-17

**Result:** the two Bifrost copies are merged into one. Everything the original
`nexus-web-server` had that `nexus-bifrost-bridge` lacked (13 features, including AI Horde and the
go2rtc camera proxy) now lives in bifrost-bridge on the branch **`merge/web-server-features`**.
Both original repos are untouched. The merged server compiles and passed a smoke test on a spare
port (18443). The old copy still has to be stopped and archived on the Screaming Demon; steps are
at the end.

Co-created by HackenStacks — hackenstacks@protonmail.com

---

## 1. Why there were two Bifrosts

| | nexus-web-server (original) | nexus-bifrost-bridge (spin-off) |
|---|---|---|
| Repo | github.com/hackenstacks/nexus-web-server (`main`) | github.com/hackenstacks/nexus-bifrost-bridge (`dev`) |
| Active | Jul 28 – Sep 20, 2026 | Sep 13 – Nov 2, 2026 |
| Server file | `nexus_web_server.py` (3999 lines) | `server/nexus_web_server.py` (3686 lines) |
| Port | 8443 | 8443 |
| Started by | something still points at `~/Projects/nexus-web-server` (found Dec 15) | `bifrost.initd` (OpenRC) |

The bridge was copied from a local, never-pushed version of the original on Sep 13. The
original then got another week of work (Sep 20 commits: Aether broadcast API, dock plugins,
AI Horde, go2rtc cameras, auto-start). Neither copy has the other's later work, and both
bind 8443, so whichever starts second fails with "address in use".

## 2. Feature comparison

### Only in nexus-web-server → **ported** to the merge branch

| # | Feature | Routes |
|---|---|---|
| 1 | AI Horde text (free, async submit→poll, OpenAI-shaped reply) | `POST /api/llm/aihorde/...`, `/api/llm` with `provider: aihorde` |
| 2 | AI Horde image | `POST /api/nexus/aether/image` |
| 3 | go2rtc camera proxy | `GET /api/nexus/aether/cameras`, `POST .../camera`, `GET .../camera-mjpeg?src=` |
| 4 | Aether radio (MPD) + status | `GET .../aether/status`, `POST .../aether/radio/{play,pause,next,prev,stop,status}` |
| 5 | Aether network toggles | `GET .../aether/networks`, `POST .../aether/network/*` |
| 6 | AI authority scopes (Captain's Chair) | `GET/POST .../aether/authority` |
| 7 | Fireside chat, personas, interview | `.../aether/chat`, `.../personas`, `POST .../interview` |
| 8 | Forge Sessions broadcast | `POST .../aether/broadcast` |
| 9 | Dock plugins (zero-dep) | `GET /api/nexus/rss-fetch`, `/spider`, `/search-web` |
| 10 | Publisher bridge (auto-starts publisher on :8092) | `POST /api/nexus/publish`, `GET /api/nexus/posts`, `/publish/`, `/twtxt.txt` |
| 11 | Hister reverse proxy (:4433) | `/hister/*` (all methods) |
| 12 | aichat reverse proxy (:3030) | `/aichat/*` (all methods) |
| 13 | **Registry auto-start** — start a stopped app when you open it | `NEXUS_APP_<ID>_start`, `NEXUS_APP_<ID>_label`, splash page, `GET /api/nexus/app-status?prefix=` |
| — | Small extras | wiki-sync looks in `~/NeXuS/scripts` then `~/scripts`; Governor / Publish / Social buttons on the map page; Governor link on Timeline; `audio: piper`, `video: go2rtc` in `/api/providers` defaults |

### Only in nexus-bifrost-bridge → **kept as is**

| # | Feature |
|---|---|
| 1 | NNCC dual-backend proxy `/nncc/api/*` (FastAPI :8801 + Go darknet :8802) |
| 2 | highlight.js theme API + slide-out theme panel (`/api/theme`, `/static/hljs/nexus-active-theme.css`) |
| 3 | TTS proxy `POST /api/tts` |
| 4 | Taskwarrior REST API `/api/nexus/tasks` |
| 5 | Pollinations live model cache, Oct-2026 model-name translation, default-model injection, free-tier image fallback on 402 |
| 6 | HTTP/1.1 with chunked SSE streaming (filters Pollinations' empty-choices preamble), connection-close fixes |
| — | Also: `nexus-router` provider (:8810) as main default, newer OpenCharacters injection (runtime provider switch, image generation), refactored Governor, `frame-ancestors 'self'`, extra Grafana headers, `bifrost.initd`, `nncc/`, `web/` assets |

### Decisions made during the merge

- **Defaults:** the bridge's newer choices stay (`main: nexus-router`, `image: pollinations`).
  AI Horde is fully working as a provider but is not the default. To make it the default
  again, set `"main"`/`"image"` to `"aihorde"` in `DEFAULTS` (one line, commented in the code).
- **AI Horde entry:** the bridge listed AI Horde as a plain OpenAI-style endpoint, which can't
  work (Horde has its own async API). It now uses the original's `async_horde` handler.
- **OpenCharacters, Grafana, Governor:** where both copies had the same feature, the bridge's
  newer version was kept.
- **HTTP/1.1 compatibility:** the bridge speaks HTTP/1.1 and the original spoke 1.0. Ported code
  that streams without a length (camera MJPEG) now closes the connection when done, and the
  auto-start splash uses the bridge's helper so it closes cleanly too.
- **Auto-start detaching:** apps launched by auto-start now run in their own session, so
  restarting Bifrost doesn't take them down.

### What couldn't be done from the cloud

- Stopping and archiving the old copy, and finding what launches it (needs the laptop).
- A live test of AI Horde, go2rtc, MPD, Hister and aichat. Those services aren't here, so the
  smoke test only confirmed each route answers cleanly when its backend is missing.

## 3. Smoke test (merged server, port 18443, throwaway HOME)

| Check | Result |
|---|---|
| `python3 -m py_compile` | OK |
| pyflakes undefined names | none (only unused imports, same as before) |
| Every function from both copies present, no duplicates | OK |
| `GET /api/health` | 200 |
| `export MISTRAL_API_KEY=...` line in nexus.env | read as present (was missed before, see K1) |
| `GET /twtxt.txt`, `/api/nexus/posts`, `/api/nexus/aether/cameras` | 200, clean "go2rtc unreachable" when go2rtc is down |
| `/hister/`, `/aichat/` | 502 with a clear "is it running?" message |
| **Auto-start:** `/demo/` with backend down and `NEXUS_APP_DEMO_start` set | 503 "Starting Demo Backend…" page → backend launched → `app-status` up → `/demo/` 200 |
| Two requests on one keep-alive connection | 200, 200 |
| AI Horde text | route reached Horde handler; no internet DNS in the sandbox, so 502 "unreachable" as expected |

## 4. Why keys aren't issued and services don't start

### Keys

- **K1 (fixed on the branch):** lines written as `export KEY=value` in `nexus.env` were silently
  skipped, so that provider showed "no key". Confirmed: the old code sees a `GROQ_API_KEY=` line
  but not an `export MISTRAL_API_KEY=` line. Most likely cause if the file is also `source`d by
  shell scripts.
- **K2 (fixed on the branch):** when `$HOME` is empty (possible under a service manager), the
  secrets folder became the relative path `NeXuS/secrets`, so no keys were found at all.
  Confirmed in a test with an empty environment.
- **K3 (check on the machine):** three different `nexus.env` locations appear in the code and
  docs. The server reads `~/NeXuS/secrets/nexus.env` (or `$NEXUS_SECRETS_DIR`). The docstrings
  say `~/.config/nexus/secrets/nexus.env`. One terminal command sources `~/NeXuS/nexus.env`.
  A key in the wrong file is invisible to Bifrost. The startup log line "secret precedence"
  shows which file it actually reads.
- **K4 (not changed):** `/api/health` reports keyless local providers (aichat, ollama, aihorde,
  nexus-router) as `true` even when they aren't running, so the UI can look green for a
  service that's down.
- **K5 TLS keys (if that's what "keys" meant):** with no `--cert/--key`, Bifrost generates a
  self-signed cert into `server/` on first run. If `openssl` is missing or `server/` isn't
  writable by the service user, generation fails and Bifrost doesn't start. The generated cert
  only covers `localhost`/`127.0.0.1`, so any other hostname or IP gets a certificate warning.
  `bifrost.initd` doesn't pass `--cert/--key`.
- **Still open:** the bridge repo has a TLS private key committed under `certs/`. It isn't used
  by default, but it's public, so rotate it and remove it from the repo history.

### Services

- **S1 (the port fight):** both copies bind 8443, so whichever starts second dies with
  "address in use". This alone can make "Bifrost won't start". Retiring the old copy fixes it.
- **S2 (fixed on the branch):** "open it in the NeXuS interface and it starts the service"
  **existed only in the old copy** (registry auto-start). The bridge had lost it. It's restored
  and tested. Each app needs a `NEXUS_APP_<ID>_start=` line in `nexus.env`:

  ```bash
  NEXUS_APP_TXT_prefix=/txt
  NEXUS_APP_TXT_backend=http://127.0.0.1:8095
  NEXUS_APP_TXT_start=cd ~/NeXuS/projects/txt && exec python3 server.py
  NEXUS_APP_TXT_label=TXT Blogger
  ```

  The start command runs through the shell, so it must only ever come from your own
  `nexus.env` (keep it `chmod 600`).
- **S3:** under OpenRC, Bifrost gets a minimal `PATH`, so service control reports "not found"
  for anything in `~/.local/bin` or `/usr/local/bin`. `bifrost.initd` also defaults to user
  `user` and `/home/user/NeXuS`, and the reticulum entry hardcodes `/home/user/.local/bin/rnsd`.
  If your account isn't literally `user`, those are wrong.
- **S4:** `RetroShare-nogui` is 16 characters, and `pgrep -x` only matches the first 15, so it
  always reads "not running" and "start" always says it exited. Fix: use `pgrep -f` for that
  entry (not changed yet).
- **S5:** root services (opensnitch, gopher, batman) need a `doas` nopass rule for
  `rc-service`, otherwise the API returns 403.
- **S6:** aichat/ollama auto-start lives in `nexus-api-proxy.sh` (scripts repo), not in Bifrost.
  If OpenRC starts Bifrost on its own, aichat isn't started.
- **S7:** the default chat provider is `nexus-router` on :8810. If that isn't running, default
  chat requests fail.

### ProTech Studio and exposure

- **ProTech Studio dock:** the studio's dock calls `/api/nexus/aether/*`, the camera routes,
  `rss-fetch`, `spider` and `search-web`. Those existed only in the old copy; they are all
  ported, so the studio works against the bridge on this branch.
- **Open, not changed:** both copies send `Permissions-Policy: microphone=(), camera=()`, which
  blocks the mic and camera for every page Bifrost serves, ProTech Studio at `/studio` included.
  Loosening it (for example `microphone=(self), camera=(self)`) is a security choice for you.
- **Open, not changed:** `/api/nexus/*` (service control, exec whitelist, Aether) has no login and
  Bifrost listens on `0.0.0.0` by default. Anyone on the LAN who reaches 8443 can use it.
  `--host 127.0.0.1` in `bifrost.initd` closes that if only this machine needs it.

## 5. Steps for the Screaming Demon (once the laptop is connected)

Backup first, never delete: every step archives.

```bash
# 1. See who holds 8443 right now
ss -tlnp | grep 8443

# 2. Find what launches the old copy
grep -rn "Projects/nexus-web-server" ~/.config/autostart ~/.bashrc ~/.profile ~/.xinitrc \
     /etc/local.d /etc/init.d ~/NeXuS/scripts ~/scripts 2>/dev/null
crontab -l 2>/dev/null | grep -n nexus-web-server
ps -eo pid,ppid,cmd | grep -n "[n]exus_web_server.py"

# 3. Stop the old copy (only the one running from ~/Projects/nexus-web-server)
pkill -f "Projects/nexus-web-server/nexus_web_server.py"
#    …and comment out (don't delete) the launcher line found in step 2

# 4. Archive the old folder (never delete)
mkdir -p ~/NeXuS/archive
tar -czf ~/NeXuS/archive/nexus-web-server-$(date +%Y%m%d).tar.gz -C ~/Projects nexus-web-server
mv ~/Projects/nexus-web-server ~/NeXuS/archive/nexus-web-server.retired-$(date +%Y%m%d)

# 5. Back up the live bridge, then check out the merge branch
cp -a ~/NeXuS/bifrost-bridge ~/NeXuS/archive/bifrost-bridge.pre-merge-$(date +%Y%m%d)
cd ~/NeXuS/bifrost-bridge && git fetch origin && git checkout merge/web-server-features

# 6. Restart and confirm only the bridge holds 8443
doas rc-service bifrost restart
ss -tlnp | grep 8443          # expect exactly one python3 line
curl -sk https://localhost:8443/api/health
```

Then check `nexus.env` for `export` lines (now fine) and the right file location (K3), add
`NEXUS_APP_<ID>_start=` lines for the apps you want auto-started, and confirm `bifrost.initd`'s
user and paths match your account (S3).
