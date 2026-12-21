# Moving Sazón & Sugar to another account

The app has two parts, and you move each one separately:

1. **The app itself:** the files in this folder. `app/index.html` is the whole app.
2. **Your data:** recipes, uploaded photos, kitchen inventory, freezer log and meal plans. These live in the app's storage in your current account, so you export them from inside the app.

## Step 1: Export your data from the old account

1. Open the app in your current account, in a claude.ai browser tab: https://claude.ai/artifact/LmDiEuthuqTU3LWyvBQJSR
2. Go to **Backup** and tap **Download everything**.
3. Save the file (`sazon-sugar-YYYY-MM-DD.json`). It holds every recipe and every photo you've added.

## Step 2: Create the app in the new account

Sign in to the new account and start a chat or Claude Code session there. Attach `app/index.html` and `app/photos/banana-chocolate-chip-muffins.jpg`, then ask:

> Make these files an artifact. Use index.html as the page and serve the photo at `photos/banana-chocolate-chip-muffins.jpg`. Give it these capabilities:
> `{"db": {"rules": [{"path": "", "read": "view", "write": "admin"}]}, "user": {}, "sample": {"images": true}, "assets": {}, "downloads": true}`

The capabilities let the app:

- **db:** save your recipes so they sync across devices
- **assets:** store photos
- **sample:** use Claude to read imported recipes
- **downloads:** create backups

## Step 3: Restore your data in the new app

1. Open the new app and go to **Backup**.
2. Under **Restore from a file**, choose the file from step 1 and tap **Restore**. The photos are uploaded into the new app.
3. If it stops part way, tap **Restore** again. It's safe to repeat.

Skip **Load my recipes** in the new app. The restore already brings in your recipes, edits and photos.

## Rebuilding the app from source (optional)

`src/` has the source code and `data/` has the starter recipes and kitchen. To rebuild `app/index.html`:

```
cd src
python3 build.py
```
