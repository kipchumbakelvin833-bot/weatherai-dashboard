# SkyDesk — WeatherAI Dashboard

A clean, responsive weather dashboard built as a take-home assignment integrating the [WeatherAI API](https://weather-ai.co/docs). It fetches real-time weather conditions, AI-generated summaries, hourly forecasts, and 7-day outlooks for any city worldwide.

**Live Demo →** _[your-netlify-url.netlify.app]_

---

## Features

- 🌡️ **Current Conditions** — Temperature, humidity, wind, UV index, visibility, pressure
- ✦ **AI Summary** — Gemini-powered weather narrative from the `/v1/weather` endpoint
- 🕐 **24-Hour Hourly Forecast** — Scrollable hourly breakdown with precipitation probability
- 📅 **7-Day Daily Forecast** — Hi/lo temps, weather icons, and rain chance
- 📍 **GPS Auto-Location** — Uses browser geolocation to detect your position
- ⚡ **Quick Cities** — One-click presets for Nairobi, Lagos, London, Tokyo, and more
- 🔑 **Session Key Storage** — API key saved in sessionStorage (never sent anywhere except the WeatherAI API)

---

## APIs Used

| Endpoint | Usage |
|---|---|
| `GET /v1/weather` | Current conditions + 7-day forecast + AI summary |
| `GET /v1/hourly` | 24-hour hourly breakdown |
| Nominatim (OpenStreetMap) | Free city geocoding (no key required) |

---

## Setup (Local)

This is a **single HTML file** — no build step or dependencies required.

### Option 1 — Open directly

```bash
git clone https://github.com/your-username/weatherai-dashboard.git
cd weatherai-dashboard
open index.html   # macOS
# or: xdg-open index.html  (Linux)
# or: start index.html     (Windows)
```

### Option 2 — Local dev server (avoids CORS on some browsers)

```bash
# Python 3
python3 -m http.server 3000
# open http://localhost:3000
```

### Get an API Key

1. Go to [weather-ai.co](https://weather-ai.co) and sign up (free tier: 1,000 req/mo)
2. Navigate to **Dashboard → API Keys** and copy your `wai_...` key
3. Paste it into the key field at the top of the dashboard

---

## Deployment

### Netlify (Recommended — free)

**Option A — Drag & Drop**
1. Go to [app.netlify.com](https://app.netlify.com) → Sites → "Add new site" → "Deploy manually"
2. Drag and drop the project folder

**Option B — Git Integration**
1. Push this repo to GitHub
2. On Netlify: New site → Import from Git → select repo
3. Build command: _(leave empty)_
4. Publish directory: `.`
5. Click **Deploy**

### Render

1. Push repo to GitHub
2. On Render: New → **Static Site** → connect repo
3. Build command: _(empty)_
4. Publish directory: `.`

### Firebase Hosting

```bash
npm install -g firebase-tools
firebase login
firebase init hosting   # set public dir to "."
firebase deploy
```

---

## Project Structure

```
weatherai-dashboard/
├── index.html      # Single-file app (HTML + CSS + JS)
├── README.md       # This file
└── netlify.toml    # Netlify config (optional headers)
```

---

## Architecture Notes

- **Zero dependencies** — Pure HTML/CSS/JS, no frameworks, no bundler
- **Geocoding** — City names are converted to lat/lon via Nominatim (free, rate-limited) before calling the WeatherAI API
- **API key security** — The key lives in `sessionStorage` (cleared on tab close), never in source code or a `.env`
- **Responsive** — CSS Grid + Flexbox layout adapts from mobile to wide desktop
- **Atmospheric UI** — Animated star field, glassmorphism cards, CSS custom properties for theming

---

## License

MIT
