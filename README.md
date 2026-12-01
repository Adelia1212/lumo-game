# LUMO — The Little Light (Game)

A complete, playable 3D adventure game for the **Meshy Z-Axis Awards (Gaming track)**.
Single self-contained HTML file — no build step, no bundler.

## Play

Open `index.html` from any static host (GitHub Pages). Desktop or mobile.

| Control | Action |
|---|---|
| WASD / arrows | Move |
| Mouse (click to lock) | Look |
| Space | Jump |
| Left click (hold) | Light-blast attack |
| B | Open the shop |
| M | Mute music |
| Touch | Left joystick to move, drag right side to look, JUMP / ATK buttons |

## The game

- **3 floating islands** (Sunrise Isle → Ember Isle → Crown Isle). Each island is a level.
- **Collect crystals** — crystals ARE the level-up resource. Every 3 crystals = +1 level
  (max level 5; each level: +attack, +speed, +max HP). 12 crystals total.
- **Monsters & minions** roam the islands. Defeating them drops **coins**.
- **Shop (B)** — coins buy Lumo skins (exactly 2):
  - **Golden Lumo** (25 coins) — +50% attack damage
  - **Shadow Lumo** (45 coins) — +30% speed, +50 max HP
- **Gates** — collecting every crystal on an island opens the gate to the next island.
  Walk through it to teleport.
- **Win** — collect all 5 crystals on Crown Isle → Lumo becomes **Ruler of the Islands**.
- **Lose** — HP 0 → respawn at the current island start (crystals, coins and level are kept).
  Falling into the sky costs 15 HP and respawns you on the island.

## Tech

- Three.js r160 via CDN importmap (jsdelivr). No other network requests.
- All visuals are procedural (Three.js geometry + canvas textures). No external assets.
- All sounds are synthesized with WebAudio (effects + a gentle generative music pad).
- Warm sunset palette (gold / orange / soft purple), matching the LUMO film.

## Z-Axis compliance

- Complete, playable game (not a demo of assets); 3D is the core.
- AI was used for at least one key 3D asset: the Lumo character, the Floating Island and
  the Crystal Shard were designed with **Meshy AI** (text-to-3D) and are the design basis
  for this game's procedural models. Tools declared on entry: Meshy, Three.js, WebAudio.
- Original work, completed after 1 Feb 2026, suitable for YouTube.
- The demo video for the entry must be recorded from **actual gameplay of this game**.

## Testing

- `node --check` on the extracted module script: clean.
- Headless logic test (`/tmp/lumo-test.js`, stubs THREE + DOM): **43/43 passed** —
  crystal/level progression, gate unlock + teleport, monster kills → coin drops,
  coin pickup, both skin purchases + buffs, boss kill, death respawn (progress kept),
  win condition, 600-frame simulation (movement, projectiles, monster AI, contact
  attack, void-fall respawn) with no errors.
- Note: the Hatch-managed Chromium in this VM refuses direct launch
  ("Hatch WebGL domain policy is required"), so no live-browser screenshot test
  was possible here. Verify visually in a real browser before recording the demo video.
