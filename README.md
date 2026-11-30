# GTA 6 100% Tracker

A walkthrough, missables list, glossary and 100% checklist for GTA 6. It installs on your phone's home screen, works offline, and backs itself up to a secret gist in your GitHub account.

## 1. Put it online (about 5 minutes, easiest on a computer)

1. Sign in at github.com (or create a free account).
2. Click **+** (top right) → **New repository**. Name it `gta6-tracker`, leave it **Public** (free GitHub Pages needs a public repo), and click **Create repository**.
   Only the app's code is public. Your progress lives in a separate secret gist, not in this repo.
3. On the empty repo page, click **uploading an existing file**. Drag in all eight files from this folder, then click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, **Branch** to `main` and `/ (root)`, then **Save**.
5. After a minute or two, the app is at `https://YOUR-USERNAME.github.io/gta6-tracker/`.

## 2. Put it on your phone

- **iPhone:** open the link in **Safari** → Share button → **Add to Home Screen**.
- **Android:** open the link in **Chrome** → ⋮ menu → **Install app** (or *Add to Home screen*).

It now opens full screen from its own icon and works with no signal.

## 3. Bring over your progress from the Claude version

1. In the Claude version, scroll to **Your progress** → **Back up progress** → **Copy**.
2. In the app, scroll to **Your progress** → **Paste text** → paste → **Restore**.

## 4. Turn on automatic backup (once per device)

1. In the app, tap the status pill at the top right (or **Automatic backup** at the bottom).
2. Tap the **GitHub's new token page** link. The token name and the `gist` permission are already filled in. Choose an expiration, then **Generate token**.
3. Copy the token (starts with `ghp_`), paste it into the app and tap **Connect**.

From then on every tick is copied to GitHub about 1.5 seconds after you make it. Offline changes are kept and sent when you're back online. Opening the app pulls any newer progress from your other devices. On a second device, connect with the same (or a new) token and it restores automatically. If both devices already have progress, it asks which one should win.

If the pill turns pink and says the token expired, make a new token and connect again.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `sw.js` | Makes it work offline |
| `manifest.webmanifest` | Lets phones install it |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | Home-screen icons |
| `README.md` | This guide |

## Updating later

When you get a new `index.html`, upload it to the repo the same way (it replaces the old one). If `sw.js` also changes, upload that too. Phones pick up the new version the next time the app opens with a signal.
