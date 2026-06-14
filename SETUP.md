# DayFlow — Setup Guide

## What's in this folder
```
dayflow/
├── index.html      ← The full app
├── manifest.json   ← Makes it installable on phone
├── sw.js           ← Offline support
└── SETUP.md        ← This file
```

---

## Step 1 — Deploy to Netlify (2 min)

1. Go to **https://netlify.com** and sign in (or create a free account)
2. On your dashboard, look for **"Add new site"** → **"Deploy manually"**
3. **Drag the entire `dayflow` folder** into the upload box
4. Netlify gives you a URL like `https://your-name-abc123.netlify.app`
5. That's your app — it's live

**Optional:** In Netlify Site Settings → rename it to something like `hari-dayflow.netlify.app`

---

## Step 2 — Add to your phone home screen

### On Android (Chrome):
1. Open your Netlify URL in Chrome
2. Tap the **3-dot menu** (top right)
3. Tap **"Add to Home screen"**
4. Done — it appears like an app icon

### On iPhone (Safari):
1. Open your Netlify URL in **Safari** (must be Safari, not Chrome)
2. Tap the **Share button** (box with arrow)
3. Tap **"Add to Home Screen"**
4. Done

---

## Step 3 — Google Calendar sync

The app has a **"Add all to Calendar"** button on the Schedule tab.

Tapping it opens each routine in Google Calendar with a **daily recurrence** already set. You just confirm and save — then Google Calendar sends you reminders on your phone automatically.

You can also tap any individual block → expand it → tap **"📅 Add to Calendar"** to add just that one.

---

## How to use the app

| What | How |
|---|---|
| Mark done / skipped | Tap ✓ or ✕ on any block |
| See tips for a block | Tap anywhere on the block row |
| Add a new routine | Tap **+** button (bottom right) |
| Add a to-do | Go to To-Dos tab → tap **+** |
| Edit a block | Expand it → tap **Edit** |
| Remove a block | Expand it → tap **Remove** |
| Log streak | Progress tab → "Log today's progress" |
| Notes & ideas | Notes tab — free-form scratchpad |

---

## Updating the app later

If you want to make changes and redeploy:
1. Edit `index.html`
2. Go to Netlify → your site → **Deploys** → drag the folder again

Your data is saved in the phone's browser storage — it persists between sessions.

---

## Questions?
Just ask.
