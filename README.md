# Dungeon Boss Rush

A single-file browser arcade game where you play as the dungeon boss and defend the center of the arena from waves of tiny heroes.

## Play locally

Open `index.html` directly in a browser, or run a local server:

```powershell
cd C:\Users\Kristine\bossrush
python -m http.server 8777 --bind 127.0.0.1
```

Then open `http://127.0.0.1:8777/index.html`.

## Controls

- Left click or tap: fire at the cursor.
- `1`, `2`, `3`: select a trap.
- Click the floor after selecting a trap: place it if charges are available.
- Survive all three waves to win.

## Difficulty knobs

Edit these values near the top of the `<script>` block in `index.html`:

- `BOSS_MAX_HEALTH`: higher is easier, lower is harder.
- `HERO_SPEED_MULTIPLIER`: lower is easier, higher is harder.
- `SPAWN_INTERVAL_MULTIPLIER`: higher is easier, lower is harder.

## Render

This repo is ready for Render as a static site:

- Build command: `true`
- Publish directory: `.`
- Branch: `main`
