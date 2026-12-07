# My Subway Surfer

A small React + Vite + Canvas endless-runner prototype with a behind-the-runner view.

## Run locally

1. Install Node.js (LTS recommended).
2. In this folder run:

```bash
npm install
npm run dev
```

3. Open the local URL printed by Vite (usually http://localhost:5173).

Create a production build with `npm run build`.

## Controls

- **← / →** or **A / D**: change lanes
- **↑** or **Space**: jump over barriers
- **↓** or **S**: roll under overhead obstacles
- **Mobile**: swipe left/right/up/down
- On-screen controls are also available.

## Gameplay notes

- Trains occupy one lane and must be avoided.
- Red low barriers can be jumped.
- Overhead arches can be rolled under.
- Coins add to the coin counter and score.
- Speed rises over time.
- Each obstacle is spawned in a single lane, leaving the other two lanes clear at that obstacle's depth.

This is an original learning prototype and is not affiliated with SYBO or the official Subway Surfers game.