# Daily Check-In PWA

A Progressive Web App for your morning ritual. No backend. No database. Just you and your intentions.

**Features:**
- Offline first — works without internet
- Installable on iOS and Android (add to home screen)
- Auto-saves as you type
- Browse past entries by date
- Earthy, calm interface
- Zero tracking, zero analytics

---

## Deploy to Vercel (5 minutes)

### 1. Push to GitHub

```bash
# Create a new repo on GitHub (e.g., "daily-checkin")
# Then locally:

git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/daily-checkin.git
git push -u origin main
```

### 2. Import to Vercel

1. Go to [vercel.com](https://vercel.com)
2. Click **Add New** → **Project**
3. Import your GitHub repo
4. Vercel will auto-detect it's a static site
5. Click **Deploy**

Done. You'll get a live URL in 60 seconds.

---

## Install on Your Phone

### iOS

1. Open the live URL in **Safari** (not Chrome — PWA install only works in Safari)
2. Tap **Share** (bottom middle)
3. Scroll down, tap **Add to Home Screen**
4. Confirm

It'll now appear on your home screen as a native app icon with no browser chrome.

### Android

1. Open the URL in Chrome or Brave
2. Tap the **menu** (three dots)
3. Tap **Install app** (or **Add to Home Screen**)
4. Confirm

---

## How It Works

**Data storage:** Everything saves to your device's `localStorage`. No server, no database, no login.

**Offline:** The service worker caches the app on first load, so it works even without internet.

**Syncing:** If you use the app on multiple devices, you'll need to manually export/import. (Future feature: cloud sync via Notion.)

**Backup:** Your data lives in localStorage. If you clear app data or uninstall, it's gone. Export regularly if important.

---

## What Gets Saved

- How you want to feel
- Your one main focus
- Bonus tasks
- Which anchor habits you hit (movement, journal, breath)
- Notes
- All timestamped by date

Browse old entries using the date dropdown. Edit past days if needed.

---

## Customisation

Edit `index.html` directly:

**Colors:** Search for hex codes like `#A8945F` and `#C8B4A8`

**Fonts:** Change `Cormorant Garamond` and `DM Sans` in the `@import` line

**Sections:** Add/remove fields in the form — they'll auto-save if you add them to the JavaScript object in `saveCurrentEntry()`

---

## Troubleshooting

**App won't install on iOS:** Make sure you're using Safari, not Chrome.

**Data disappeared:** Check if you cleared your browser's app data or cache.

**Service worker won't update:** Hard refresh (Cmd+Shift+R on Mac, Ctrl+Shift+R on Windows/Linux).

---

**Made for calm, intentional mornings.**
