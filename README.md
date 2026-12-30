# Green Code: Iraq pollution map

A website where people in Iraq can report pollution (rubbish, smoke, sewage and so on) with a photo
and a location, and see every confirmed report on a map. Launched for Baghdad and Karbala.

**Live site:** https://alizaid008.github.io/Green-Code/

![The home page with a 3D map of Iraq](screenshots/home.jpg)

![The pollution map](screenshots/map.jpg)

The live site is the free static version: map, news, stats and the report form (reports are
sent by WhatsApp). Accounts, points and the admin page need the Node server below.

## Pages

- **Home**: a 3D map of Iraq and the latest numbers
- **Map**: all published reports, filtered by type and governorate
- **Report**: photo, type, and location from GPS or by tapping the map
- **Stats** and **Leaderboard**: totals per governorate and the most active reporters
- **Profile** and **Login**: accounts, points and ranks
- **Admin**: review, publish or reject pending reports

## Run it locally

Node 22.5 or newer (it uses the built-in `node:sqlite`).

```
npm install
npm start          # http://localhost:3000
npm test           # API tests
```

Data is kept in `data/app.db` (SQLite). If `SUPABASE_URL` and `SUPABASE_KEY` are set, it uses
Supabase instead.

## Settings

Set these as environment variables, or put the first three in `static.config.json`
(copy `static.config.example.json`).

| Variable | What it is for |
|---|---|
| `WHATSAPP` | Number that receives reports on WhatsApp |
| `IMGBB_KEY` | imgbb API key for photo uploads |
| `ADMIN_KEY` | Password for the admin page |
| `BASE_URL` | Public address of the site, used in emails |
| `SMTP_USER`, `SMTP_PASS` | Gmail account and app password for sign-up emails |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | Optional Telegram alerts for new reports |
| `SUPABASE_URL`, `SUPABASE_KEY` | Optional hosted database |

## Updating the live site

The GitHub Pages site is the `docs` folder. After adding points through the local admin page:

```
npm run pages
git add docs && git commit -m "Update map" && git push
```

## Deploying the full version

See [DEPLOY.md](DEPLOY.md) for Render and [FREE-HOSTING.md](FREE-HOSTING.md) for a free static
version (`node scripts/build-static.js`).
