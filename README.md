# 2026 NBA Draft Hub

A live-connected NBA draft tracker. Shows draft order seeded from real standings, future pick trades with conditions, and a lottery simulator.

---

## Quick start (local)

```bash
# Option 1 — Python (no install needed)
python3 -m http.server 8000
# Open http://localhost:8000

# Option 2 — Node
npx serve .
```

> You must serve from a local server (not open index.html directly) because the app fetches picks.json via HTTP.

---

## Enable live standings

The app uses **balldontlie.io** for live NBA standings. The free tier requires a free API key.

1. Register at https://www.balldontlie.io/register (free, no credit card)
2. Copy your API key
3. Open `index.html` and find this line near the top of the `<script>`:

```js
const BDL_API_KEY = '';
```

4. Paste your key:

```js
const BDL_API_KEY = 'your-key-here';
```

Without a key the app falls back to hardcoded 2024–25 standings automatically.

---

## Updating pick trades

All trade data lives in **`picks.json`**. When a trade happens:

1. Open `picks.json`
2. Find the relevant team(s)
3. Edit `own`, `owe`, or `incoming` arrays
4. Update `_last_updated` at the top

Each team entry looks like:

```json
"BKN": {
  "own":     ["2026 2nd (own)"],
  "owe":     ["2026 1st to PHX (unprotected)", "2026 2nd to WAS"],
  "incoming": []
}
```

- **own** — picks this team currently holds
- **owe** — picks they have sent away to other teams
- **incoming** — picks they are receiving from other teams

---

## Free hosting options

### GitHub Pages (recommended, 100% free)

1. Create a GitHub account if you don't have one
2. Create a new public repository (e.g. `nba-draft-hub`)
3. Upload `index.html` and `picks.json`
4. Go to repo Settings → Pages → set source to `main` branch
5. Your site will be live at `https://yourusername.github.io/nba-draft-hub`

To update picks later: edit `picks.json` directly on GitHub (click the file → pencil icon → commit).

### Netlify (also free, easier drag-and-drop)

1. Go to https://netlify.com and sign up free
2. Drag the `nba-draft-hub` folder onto the Netlify dashboard
3. Done — live URL generated instantly

To update: drag the folder again, or connect your GitHub repo for auto-deploy on every commit.

---

## Files

| File | Purpose |
|------|---------|
| `index.html` | Full app — HTML, CSS, JS in one file |
| `picks.json` | Trade data — edit this to update picks |
| `README.md` | This file |

---

## API used

- **balldontlie.io** — free tier, 60 requests/minute, no credit card required
  - Endpoint: `GET /v1/standings?season=2024&per_page=30`
  - Docs: https://www.balldontlie.io/api.html

---

## Notes

- Lottery odds use the official NBA weighted system (14.0% → 0.5% for seeds 1–14)
- Pick trade conditions and protections are manually maintained in picks.json — no API tracks this automatically
- The 2026 draft order is projected based on current standings; final order locks after the regular season
