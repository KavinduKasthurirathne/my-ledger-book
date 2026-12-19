# My Ledger 2.0: setup guide

A private, offline money manager. Your data lives only on your own devices, and it is encrypted when you set a passphrase.

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The whole app. Double-click it to use it on a laptop right away. |
| `manifest.webmanifest`, `sw.js`, `icon-*.png`, `apple-touch-icon.png` | Make it installable on a phone and let it work offline. |

## Option A: laptop only (no setup)

Double-click `index.html`. That's it. Data is saved in that browser on that computer.

## Option B: phone + laptop (installable app, about 5 minutes)

Phones can only install a web app from an `https://` address, so the app's **code** needs a free static host. The host never sees your data: the app is blocked from sending anything over the network (a Content-Security-Policy with `connect-src 'none'`), and your data stays in each device's own browser storage.

**GitHub Pages (free):**
1. Create a free account at github.com and click **New repository** (for example `my-ledger`).
2. Click **uploading an existing file** and drag in every file from this folder. Commit.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and click **Save**.
4. After a minute your app is live at `https://YOUR-USERNAME.github.io/my-ledger/`.

> On a free GitHub plan the repository must be public. That only exposes the app's code, which contains no personal data.

**Install it:**
- **iPhone:** open the address in Safari, tap **Share**, then tap **Add to Home Screen**.
- **Android:** open it in Chrome, tap **⋮**, then tap **Install app**.
- **Laptop (Chrome/Edge):** click the install icon in the address bar, or use **Install app** in My Ledger's sidebar.

Installed apps open full screen, work offline and keep their storage safe.

## Keeping devices in sync

Sync uses one **encrypted sync file** in a cloud folder you already own (iCloud Drive, Google Drive, OneDrive). No My Ledger server is involved, and your cloud provider only sees scrambled data.

1. On your main device: **Settings → Security**, then set a passphrase. Use the **same passphrase on every device**.
2. **Laptop (Chrome or Edge):** **Settings → Sync → Create sync file** and save it inside your cloud folder. From then on every change syncs automatically.
3. **New phone:** on the welcome screen choose **"I use My Ledger on another device"** and pick the sync file from your cloud folder.
4. **Phone, day to day:** **Merge from sync file**, make your changes, then **Export sync file** and save it back to the same place (replace the old one).

Merging is safe: new and edited entries from both sides are kept, and deletions carry over.

## Importing bank statements

**Transactions → Import statement.** Use a CSV or Excel (.xlsx) file from your internet banking. If you only have a PDF or an old .xls file, open it in Excel or Google Sheets and save it as CSV.

- Columns are detected automatically, and the setup is remembered for each bank.
- Duplicates are detected, so overlapping statements are safe to import.
- Recurring items (Netflix, Mobitel, salary) are matched and ticked off automatically.
- If the statement has a Balance column, My Ledger checks that your B/F figures match the bank to the cent.
- Fix a category once and the app learns the rule for next time.

## Backups

Your data is stored in the browser. **Settings → Export backup** about once a month, and keep the file somewhere safe. If you set a passphrase, the backup is encrypted too. **If you forget the passphrase, the data cannot be recovered.**

## Updating to a future version

Replace `index.html` (and the other files, if they changed) in your GitHub repository. Installed apps pick up the update the next time they open with an internet connection. Your data is not affected.
