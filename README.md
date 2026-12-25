# Wildman Tracker

A small, dependency-free tracker (TOIC/ITK) for training cycles, weeks and days. It works in the browser and installs on a phone for offline use.

This is a personal project, not affiliated with or endorsed by <A HREF="https://www.wildmanathletica.com/">Wildman Athletica</A>.

<img width="1419" height="962" alt="image" src="https://github.com/user-attachments/assets/5abe6338-94a8-442b-bb11-4ccd0fbaf4ea" />


You can keep notes and refer back to them later. The tracker is aware of the club integration track:

<img width="1431" height="240" alt="image" src="https://github.com/user-attachments/assets/37480281-dcf7-449a-a7d3-c89054ac8969" />


## Where your data lives

| How you open it | Data is saved |
|---|---|
| `http://` from your own server | on the server (`/mwildman/api/cycles`) |
| `https://` (for example GitHub Pages) | in that browser, on that device |

There is no automatic sync. Use **export all (json)** and **import all (json)** to move data between devices. Importing a cycle that already exists but differs asks before replacing it.

To export only part of your history, set the **export range** dates (or tap 7d / 30d / 90d / this month) first. The button then reads **export range (json)** and writes just the days dated inside the range, for the cycles that have any. Undated planned days are left out. A range export is partial, so keep using **export all** for backups.

## Install on a phone

1. Open the GitHub Pages address while online.
2. iPhone: **Share → Add to Home Screen**. Android: **Install app**.
3. Open it once in airplane mode to confirm it works offline.

Export regularly. Clearing the browser's site data deletes the phone copy.

## Publish your own

In the repo, go to **Settings → Pages → Deploy from a branch**, choose `main` and `/ (root)`, then **Save**.

## Files

- `index.html`: the whole app
- `sw.js`: offline cache
- `manifest.webmanifest`, `icon.png`: home screen install

Keep your exported data files out of the repo.
