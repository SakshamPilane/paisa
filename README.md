# Paisa: a free, offline money tracker for iPhone

Paisa is a Progressive Web App. It needs no App Store and no Apple developer fee, and it doesn't use any server.
All your data stays on your phone in Safari's storage.

## Deploy to GitHub Pages (about 5 minutes)
1. Create a new **public** repo on GitHub, e.g. `paisa`.
2. Upload all files in this folder (index.html, sw.js, manifest.json, icon-*.png) to the repo root.
   Or use the terminal: `git init && git add . && git commit -m "Paisa" && git branch -M main && git remote add origin https://github.com/<you>/paisa.git && git push -u origin main`
3. Go to Settings → Pages. Set Source to "Deploy from a branch", choose `main` and `/ (root)`, then Save.
4. After about a minute, the site is live at `https://<you>.github.io/paisa/`.

## Install on iPhone
1. Open the URL in **Safari** (it has to be Safari).
2. Tap Share, then **Add to Home Screen**, then Add.
3. Open it once from the Home Screen while you're online. After that it works in airplane mode.

## Notes
- **Backups:** go to More, then Export backup (JSON), and save it to Files or iCloud Drive. To restore, use More → Restore. The CSV export opens in Excel or Sheets.
- If you delete the Home Screen app, **your data is deleted too**. Export a backup first.
- **Updating the app:** edit the files, bump `CACHE = 'paisa-v2'` in sw.js, then push. Fully close the app and reopen it twice.
- Recurring entries (rent, SIP, salary) are logged automatically when you open the app on or after their day.
