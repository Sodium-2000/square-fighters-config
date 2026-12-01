# Live content (`content.json`)

Characters, arenas, campaign levels and the Map of the Day come from **`config/content.json`**.
New maps, balance changes and new (data-only) characters ship **without an app update**.

- **Live copy:** `https://sodium-2000.github.io/square-fighters-config/content.json`.
  The bootstrap config's `content.manifest_url` points here.
- **Bundled copy:** the same file is packed into the app (`res://config/content.json`). Offline phones use it.
- **Order of trust:**
  1. Fresh download.
  2. The last good download, cached on the phone.
  3. The bundled copy.
- **Bad files:** a file that is bad as a whole (invalid JSON, wrong `schema`) is ignored. The game keeps
  the copy it already had.
- **Bad entries:** a bad entry inside a good file is skipped on its own, with a warning in the log.
- **Content is data only** (JSON; later images/sounds by URL), never code. That keeps it within store rules.
- **Code:** `scripts/autoload/content_db.gd` (`Content` autoload).
- **Tests:**
  - `run_tests.ps1` → "live content" and "campaign levels".
  - **Every level is played by an autopilot with every character.** It must be finished with no pit
    falls, so a gap that is too wide or a step that is too high fails the build.

## Publish a change
1. Edit `config/content.json`, then raise `"version"` by 1.
   A phone never replaces cached content with a lower version.
2. Run `powershell -ExecutionPolicy Bypass -File .\run_tests.ps1`. The campaign test proves new levels
   can be finished.
3. Commit, push `origin`, then run `publish-config.bat`. It's live in about a minute; phones pick it up on
   their next launch.

## Top level
| Field | Meaning |
|---|---|
| `schema` | Must be `1` (this build's format). A breaking change gets a new file name |
| `version` | Integer. Raise it on every change |
| `characters` | Overrides of the built-in fighters, or new data-only fighters |
| `arenas` | Backdrops for Vs Bot / Online matches (visual only) |
| `levels` | Campaign and Map of the Day maps |
| `campaign` | Chapters: `{ "id", "name", "levels": [level ids in play order] }` |
| `daily` | Map of the Day: `{ "epoch": "YYYY-MM-DD", "levels": [ids], "schedule": { "YYYY-MM-DD": id } }` |

- **Map of the Day:**
  - A `schedule` entry for today's date (UTC) wins.
  - Otherwise the game uses `levels[(days since epoch) mod count]`.
- **`min_client`:** any entry may set `"min_client": "0.5.0"`. Older apps then skip it, so new features
  don't break old builds.

## Characters
- **Fields:** each entry uses the same field names as `CharacterData` (`scripts/characters/character_data.gd`):
  - `id`, `display_name`, `description`, `color` (`"#rrggbb"`), `size` (`[w, h]`), `max_health`,
    `walk_speed`, `back_speed_mult`, `jump_velocity`, `gravity`, `air_jumps`, `weight`.
  - `attack_*`.
  - `special_type` (`"slam"` / `"dash"` / `"projectile"`), `special_*`, `projectile_size`.
  - `moves` (v0.7): `{"sweep": {...}, "smash": {...}, "air_poke": {...}, "air_smash": {...}, "poke": {...}}`, each
    with optional `name`, `anim`, `damage`, `range`, `height`, `y`, `startup`, `active`, `recovery`, `knockback`,
    `hitstun`, `lift`, `lunge` (v0.10: px charged forward during the strike). A missing move or key uses the basic attack. A v0.6 `combo` array is read as sweep + smash.
    `"dodge"` (v0.9) gives the character a backward roll (double-tap away or DODGE), with optional `name`, `anim`,
    `startup`, `active` (invulnerable frames), `recovery`, `distance` (px) and `cooldown` (frames).
- **Built-in id** (`brick`, `dash`, `zap`): only the fields you give are changed, so this is a balance patch.
  Example: `{ "id": "brick", "max_health": 150 }`.
- **New id:** a new fighter with the placeholder look; missing fields use defaults.
- **Retire a character:** `"hidden": true`.
- **Online fairness:** the host sends both fighters' exact stats at match start. Two phones with different
  content versions still fight with identical numbers.

## Arenas
`{ "id", "name", "sky": [colors top→bottom], "far", "floor", "floor_edge" }`
- Art: put `res://assets/stages/<id>/background.png` in a build. Otherwise colours only.

## Levels
| Field | Meaning |
|---|---|
| `id`, `name`, `description` | Shown on the campaign screen |
| `width` | Level length in px (1280–40000) |
| `spawn_x`, `goal_x` | Start and finish (goal flag) |
| `par_time_s` | Beat it for the time star |
| `ground` | Solid blocks `[x0, x1]` (top at the floor, y 600) or `[x0, x1, top_y]`. **Gaps between blocks are pits** |
| `platforms` | One-way platforms `[x, top_y, width]`; you can jump up through them |
| `enemies` | `{ "x", "char", "difficulty": "easy/normal/hard", "hp": multiplier, "aggro": wake-up distance px, "name" }` |
| `boss` | Same as an enemy, or omit it. While it lives, the goal is gated |
| `pickups` | `{ "x", "y", "type": "heal", "amount" }` |
| `checkpoints` | x positions; a fall respawns you at the last one passed |
| `theme` | `sky_top`, `sky_bottom`, `far`, `ground`, `ground_top`, `platform` colours |

- **Rules:** a fall costs 20% health. Stars: finishing; beating par time; losing under a third of your health.
- **Design limits:** the shortest jump in the roster is Brick's, about 140 px high and about 160 px far.
  - Keep pits ≤ 200 px wide.
  - Keep steps up ≤ 100 px.
  - Keep platforms ≤ 110 px above where you jump from.
  - The campaign test checks this for you.
