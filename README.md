# ArisOS Store

The catalog home for the ArisOS Store. One JSON file lists every app, and
each app is a zip beside it. GitHub Pages serves this folder as-is; there
is no server and no build.

## Layout

- `catalog.json` — the app list. Each entry names the app, says where its
  zip lives (`url`, relative to the catalog), and carries the zip's
  SHA-256 (`sha256`). The checksum is only a sanity check: the zip and the
  checksum come from the same place, so anyone who can edit one can edit
  the other. What the Store actually trusts is the signature.
- `apps/<id>.zip` — the app folder zipped at its root: `manifest.json`,
  the entry page, the icon, and whatever else the app needs. Nothing above
  the app folder itself.
- `apps/<id>.zip.sig` — the zip's signature, base64, one line. Made with
  the ArisOS release key, and checked against the same key baked into the
  app, so a swapped zip or a swapped catalog cannot get past it.
- `README.md` — this file.

An app with no signature beside it is refused, and so is one signed by a
key the app does not know. There is no way to publish an unsigned app.

## Adding an app

Build first, then publish: compile the app (TypeScript to JavaScript and
whatever else it needs) before zipping, so the zip holds finished files.
The Store never builds anything; it downloads, checks the checksum,
unpacks, and installs.

1. Zip the built app folder's contents (not the folder) into `apps/<id>.zip`.
2. Sign it: `arisos-sign sign apps/<id>.zip`. That writes
   `apps/<id>.zip.sig` beside it. Sign every time the zip changes, or the
   app will be refused as not matching its signature.
3. `sha256sum apps/<id>.zip` and put the hash in the catalog entry.
4. Add the entry to `catalog.json`, commit, and push.

Publish the signatures before, or with, a build that checks them. Older
builds ignore the `.sig` files and will not care; a build that checks
signatures refuses every app until its signature is live.

## Going live

Push this repo to GitHub, then in the repo's Settings, under Pages, deploy
from the `main` branch at the root. The catalog then lives at:

`https://arisswift.github.io/ArisOS-Store/catalog.json`

Point the OS config's `catalog_url` at that address and the Store reads it
from here instead of a local file.
