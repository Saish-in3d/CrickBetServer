# Video → Timestamp Events → JSONBlob Updater

A single-file static site (for GitHub Pages) that:
- Plays a remote MP4 video
- Fetches timestamp events from a **source JSONBlob**
- When playback crosses a timestamp, **PUT**s `{ time, isbettinglocked, ballnumber }` to a **destination JSONBlob**

## Deploy (GitHub Pages)
1. Create a new public repo and add `index.html` (this folder’s file).
2. [Settings] → [Pages] → **Deploy from a branch** → Branch: `main`, Folder: `/ (root)` → **Save**.
3. Open the Pages URL printed by GitHub.

> Optional: keep an empty `.nojekyll` file at repo root so Jekyll doesn’t interfere.

## Endpoints (edit inside `index.html` if you fork)
- SOURCE: `https://jsonblob.com/api/jsonBlob/1406225213049462784`
- DEST:   `https://jsonblob.com/api/jsonBlob/1406234849446125568`
