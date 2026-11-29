# Square Fighters bootstrap config

The game has **one** hardcoded URL, `GameState.BOOTSTRAP_URL` in `scripts/autoload/game_state.gd`.
It points at `config.json`, a static file that tells the game where its servers are.
Edit that file to move servers, add TURN or turn on maintenance. Players don't need an app update.

| File | What it is |
|---|---|
| `config.json` | **The live config.** Publish it (below). |
| `index.html`, `.nojekyll` | A small status page for the config site. `.nojekyll` makes GitHub Pages serve files as they are. |
| `default_config.json` | The copy **bundled inside the app**. The game uses it when it is offline and has never downloaded a config. Keep it the same as `config.json` when you release a build. It is not published. |

## How the game uses it
- **When:** at startup, in the background, with a 6 s timeout. Vs-bot play and the menus never wait for it.
  The game downloads it again when the Online screen opens, if the copy it has is older than `config_ttl_s`.
- **Order of trust:**
  1. A fresh download.
  2. The last good download, cached on the phone (`user://remote_config.json`).
  3. The bundled `default_config.json`.
- **Rejected files:** a file with a different `schema`, invalid JSON, or a `matchmaker.url` that is not
  ws:// or wss:// is ignored. The game then keeps the copy it already had.
- **Online gating:** Quick Match and rooms are disabled, with the message shown, while `maintenance.active`
  is true or the app is older than `min_client_version`.
  - Vs-bot play is never blocked.
  - LAN play (Online → Advanced) is never blocked.

## Fields (schema 1)
| Field | Type | Meaning |
|---|---|---|
| `schema` | int | **Must be 1.** See "Changing the format" |
| `config_ttl_s` | int | How long a download counts as fresh (60–86400; default 3600) |
| `matchmaker.url` | string | The matchmaking server, `wss://...` (Render terminates TLS) |
| `matchmaker.p2p_timeout_ms` | int | Optional. How long to try direct WebRTC before switching to the relay (2000–30000; default 8000) |
| `ice_servers` | array | WebRTC ICE servers: `{"urls": [...], "username"?, "credential"?}`. Only `stun:`, `turn:` and `turns:` URLs are used |
| `min_client_version` | string | Older apps can't play online and see "please update". `""` turns the check off |
| `latest_client_version` | string | Older apps see a soft "new version available" notice |
| `store_urls.android` / `store_urls.ios` | string | Where the "Update the game" button goes. `""` hides the button |
| `maintenance.active` / `maintenance.message` | bool / string | Turns internet play off, showing the message |
| `motd` | string | A one-line message shown in the Online screen (max 300 characters) |
| `content.manifest_url` | string or null | Where the live content file is (characters, arenas, campaign levels, Map of the Day). Format: `CONTENT.md` |

The app's version is `config/version` in `project.godot` (currently 0.4.0).
Versions are compared number by number, so `0.10.0` is newer than `0.9.0`.

## Where it is published (GitHub Pages)
- **Repo:** the **public** repo `Sodium-2000/square-fighters-config` holds a copy of this folder at its root.
  It is public because the game reads it without logging in, so keep secrets out of it.
  The README and `default_config.json` are published too; that is harmless.
- **Pages setting:** Settings → Pages → "Deploy from a branch", branch `main`, folder `/ (root)`.
- **Live URL:** `https://sodium-2000.github.io/square-fighters-config/config.json`. That is `GameState.BOOTSTRAP_URL`
  in the game.
- **Moving it:** changing that URL is the one change that needs an app update. That is why a domain we own is better
  (next section).

**Recommended: use our own domain.** Point `config.<our-domain>` at GitHub Pages with a CNAME in Pages settings,
and use `https://config.<our-domain>/config.json` as `BOOTSTRAP_URL`.
We can then later move the config to any host, a CDN, or a server-generated config behind a load balancer,
just by changing DNS. Players don't need an app update.

## Change servers or settings later
1. Edit `config.json` in the config repo. Use the GitHub web editor, or edit and push.
   Keep `config/` in the game repo (`Sodium-2000/fighter-game`) in step, so the next build bundles the same values.
2. Check that it is valid JSON. The `index.html` page shows an error if it is not.
3. **Wait for it to reach phones.** GitHub Pages caches files for about 10 minutes. Phones pick up the change
   on their next start, or when they open the Online screen after `config_ttl_s`.
- **Move the server:** change `matchmaker.url`. Keep the old server running until most phones have the new config.
- **Maintenance:** set `"maintenance": {"active": true, "message": "Back at 18:00 UTC"}`, and set it back to `false` afterwards.
- **Force an update:** raise `min_client_version` and fill in `store_urls`.
- **Add TURN:** add `{"urls": ["turn:turn.example.com:3478"], "username": "...", "credential": "..."}`
  to `ice_servers`. The credential is public in this file, so use a TURN service with short-lived credentials or per-app limits.

## Changing the format
- **Additive changes:** new optional fields keep `schema: 1`. Older apps ignore fields they don't know.
- **Breaking changes:** a renamed or removed field needs `schema: 2` in a **new file**, `config.v2.json`, read by the new app version.
  Keep `config.json` (schema 1) published for older apps.

## The dev server's own `/config.json`
- **What it does:** the matchmaking server (`server/`) also answers `GET /config.json` with the same format.
  It is built from `CONFIG_*` env vars; see `server/README.md`.
  Its `matchmaker.url` defaults to the server itself, so the game finds the right address on its own.
- **Who uses it:**
  - `play.bat`: `--bootstrap=http://127.0.0.1:8080/config.json`.
  - The tests.
  - A phone with a **DEV server override** set in Online → Advanced. With an override, the game reads the
    config from that server instead of `BOOTSTRAP_URL`.
