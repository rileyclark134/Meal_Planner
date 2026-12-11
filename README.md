# Weekly Meal Planner

Plan the week's meals, keep recipes and build a grocery list. Installs to a phone home screen as an app.

## Files
| File | What it does |
|---|---|
| index.html | The app |
| manifest.json | App name, icon and full-screen setting |
| icon-180.png | iPhone home-screen icon |
| icon-192.png, icon-512.png | Android icons |
| sw.js | Lets the app open offline |
| icon.svg | Source artwork for the icons (optional) |

## Put it online with GitHub Pages
1. github.com → **+ → New repository** → name it `meal-planner` → **Public** → Create.
2. Click **uploading an existing file**, drag in every file in this folder, **Commit changes**.
3. **Settings → Pages** → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save.
4. Wait 1–2 minutes. Your link: `https://YOUR-USERNAME.github.io/meal-planner/`

## Install on a phone
- iPhone (Safari): Share → **Add to Home Screen**
- Android (Chrome): ⋮ → **Install app**

## Moving your existing recipes over
The new site starts with sample recipes and stores data separately from the old link. On the old version: Groceries tab → Backup and restore → **Copy backup**.
In the installed app: Groceries tab → Backup and restore → **Restore from backup** → paste → Restore.

## Updating later
Upload the changed `index.html` to the repo, and change `meal-planner-v1` to `meal-planner-v2` in `sw.js` and upload that too.
