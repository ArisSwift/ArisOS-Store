# ArisOS Store

The catalog home for the ArisOS Store. One JSON file lists every app, and
each app is a zip beside it. GitHub Pages serves this folder as-is; there
is no server and no build.

## Layout

- `catalog.json` — the app list. Each entry names the app, says where its
  zip lives (`url`, relative to the catalog), and carries the zip's
  SHA-256 (`sha256`). The Store checks the checksum before it unpacks
  anything, and refuses an app whose manifest names a different id.
- `apps/<id>.zip` — the app folder zipped at its root: `manifest.json`,
  the entry page, the icon, and whatever else the app needs. Nothing above
  the app folder itself.
- `README.md` — this file.

## Adding an app

Build first, then publish: compile the app (TypeScript to JavaScript and
whatever else it needs) before zipping, so the zip holds finished files.
The Store never builds anything; it downloads, checks the checksum,
unpacks, and installs.

1. Zip the built app folder's contents (not the folder) into `apps/<id>.zip`.
2. `sha256sum apps/<id>.zip` and put the hash in the catalog entry.
3. Add the entry to `catalog.json`, commit, and push.

## Going live

Push this repo to GitHub, then in the repo's Settings, under Pages, deploy
from the `main` branch at the root. The catalog then lives at:

`https://arisswift.github.io/ArisOS-Store/catalog.json`

Point the OS config's `catalog_url` at that address and the Store reads it
from here instead of a local file.
