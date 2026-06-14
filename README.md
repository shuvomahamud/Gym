# 30-Min Dumbbell Body Plan

Static, single-page dumbbell workout guide. `index.html` is the site entry point and includes the HTML, CSS, and JavaScript needed to render the workout cards, exercise guide, timers, saved checkboxes, and embedded exercise videos.

## Local Preview

Open `index.html` directly in a browser, or run a small static server:

```bash
npm run dev
```

## Deploy To Vercel

This site has no build step. Vercel can deploy it as a static project from the repository root.

- Entry file: `index.html`
- Build command: leave empty
- Output directory: leave empty / project root
- Config: `vercel.json`

## Video Embeds

Exercise cards use `youtube-nocookie.com` embed URLs with lazy-loaded iframes and descriptive titles. Each card also includes a small YouTube search link as a fallback if the selected embedded video is unavailable.
