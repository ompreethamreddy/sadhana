# Sadhana

Daily practice: timetable, spaced revisions (1 day / 1 week / 1 month), classes and attendance.

A single-page web app. Your data stays on your phone (browser storage). Use **More → Back up** often.

AI questions open in claude.ai: the app copies a ready-made prompt from your short notes, you send it in Claude, then copy Claude's reply and use **Paste questions** in the topic.

## Put it on GitHub Pages

1. On github.com, make a new **public** repository, for example `sadhana`.
2. Click **Add file → Upload files** and drag in every file from this folder: `index.html`, `sw.js`, `manifest.webmanifest`, the three `icon-*.png` files and `.nojekyll`. Commit.
   (On a Mac, press Cmd+Shift+. in Finder to see `.nojekyll`. It's optional.)
3. Go to **Settings → Pages**. Under *Build and deployment* pick **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
4. After about a minute the site is live at `https://<your-username>.github.io/sadhana/`.

## Your own domain

Use a subdomain such as `sadhana.yourdomain.com`:

1. At your domain provider, add a DNS record: type **CNAME**, name **sadhana**, value **`<your-username>.github.io`**.
2. In the repository, **Settings → Pages → Custom domain**, type `sadhana.yourdomain.com` and Save. GitHub adds a `CNAME` file for you.
3. When the DNS check passes (minutes to a few hours), tick **Enforce HTTPS**.

If your Expenses app already uses your root domain, a subdomain keeps the two apart.

## Install on iPhone

Open the site in **Safari → Share → Add to Home Screen**. It opens full screen with the Sadhana icon and works offline.

Important: the home-screen app and Safari keep **separate** data on iPhone. Pick one (the home-screen app) and restore your backup there.

## Move your data in

1. In the old app: **More → Back up** (saves a `.json` file).
2. In Sadhana from GitHub: **More → Restore** and choose that file.

## Updating

Upload the new `index.html` (and `sw.js`) over the old ones. The app picks up the update the next time it opens with internet; close and reopen it once if you don't see it.
