# 30-Min V-Shape Dumbbell Plan

Static, single-page dumbbell guide. `index.html` includes the HTML, CSS, and JavaScript for a **circular 4-day queue**, guided work/rest timers, exercise library, and embedded form videos.

## How Progress Works

- Only the current day in the rotation is remembered (`localStorage` key `gym-queue-v1`).
- **Mark day complete** advances to the next day (Shoulders + Arms → V-Back → Chest + Shoulders → Legs + Abs → repeat).
- **Rest today** keeps the same day on top.
- Progress stays on this phone/browser. Same URL matters (file vs deployed site do not share storage).

## Guided Session

Each day targets about 30 minutes:

1. Warm-up
2. Per move: work timer → rest timer → next set/exercise
3. Controls: Start / Pause / Skip interval / End session

## Local Preview

Open `index.html` directly in a browser, or run a small static server:

```bash
bun run dev
```

## Deploy To Vercel

No build step. Deploy as a static project from the repository root.

- Entry file: `index.html`
- Build command: leave empty
- Output directory: leave empty / project root
- Config: `vercel.json`

## Checks

```bash
bun run check
```

## Video Embeds

Exercise cards use `youtube-nocookie.com` embed URLs with lazy-loaded iframes and descriptive titles. Each card also includes a YouTube search link as a fallback.
