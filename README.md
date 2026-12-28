# Ludo — Local Multiplayer

A self-contained, pass-and-play **Ludo** board game built with vanilla HTML, CSS, SVG, JavaScript, Tailwind CSS, and synthesized Web Audio. No build step or backend required.

## Features

- **2–4 Local Players + Optional Bots:** Quick presets for 2 (opposite corners: Red vs. Yellow), 3, or 4 players. Toggle any seat between **Human** and **Bot** and edit player names.
- **Classic 15×15 Board:** Crisp SVG board with warm ivory tiles, colored home lanes, directional entry arrows, 8 safe spots (4 starting squares + 4 star squares), and automatic fanning when multiple pawns share a square.
- **Tactile Gameplay:**
  - 3D tumbling CSS dice (click the die, click the active corner yard, or press `Space`/`Enter`)
  - Step-by-step parabolic pawn hopping animations
  - Capture shockwaves, home bursts, and victory confetti on a `<canvas>` overlay
  - Synthesized Web Audio sound effects (zero external audio assets)
- **Configurable House Rules:**
  - Need a `6` to exit yard
  - Three `6`s in a row forfeit the turn
  - Safe star squares
  - Bonus roll on capture / reaching home
- **Match Tracking:** Live pawn progress pips, compact match log, early-finish option for 3–4 player games, and a ranked podium with captures and sixes rolled.
- **Light & Dark Mode:** Automatically adapts to your OS color scheme.

## Controls

| Action | Control |
| --- | --- |
| Roll dice | Click the die, **Roll Dice**, the active corner yard, or press `Space` / `Enter` |
| Move pawn | Click a glowing pawn or press `1`–`4` |
| Mute / unmute audio | Click **Sound** or press `M` |

## Run Locally

Just open `index.html` directly in any modern browser — or serve it with a local static server:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Host on GitHub Pages

In your repository settings, go to **Pages** → **Build and deployment**, select **Deploy from a branch**, pick `main` / `/ (root)`, and save.
