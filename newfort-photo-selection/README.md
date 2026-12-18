# New Fort Studios: Photo selection

A private photo selection (proofing) service for New Fort Studios. Clients open a link, pick their favourite photos on any device, and send them to the studio. The studio then collects the matching original photos into a folder.

**Status:** clickable sample (prototype) only. The real application has not been built yet.

## What is in this folder

| Folder | What it is |
| --- | --- |
| `prototype/` | The clickable sample. One file, `index.html`, with made-up photos and data. This is what gets hosted for the client. |
| `docs/` | Notes about the sample and the build plan. |
| `apps/web` | Later: the client gallery and the studio website (React, Vite, TypeScript, Tailwind). |
| `apps/api` | Later: the server (Hono on Cloudflare Workers). |
| `apps/upload-app` | Later: the Windows Upload App (Tauri). |
| `packages/shared` | Later: shared types, the Admin and User rules, and the plain-language wording. |
| `packages/storage` | Later: the photo storage layer (Google Drive now, Cloudflare R2 later). |
| `.github/workflows` | Publishes `prototype/` to GitHub Pages. |

The folders under `apps/` and `packages/` are empty placeholders that match the build plan.

## See the sample on your computer

Open `prototype/index.html` in a browser. No install or internet is needed.

## Share the sample with the client (GitHub Pages)

1. Create a new repository on GitHub, for example `newfort-photo-selection`.
2. Push this folder to it (commands below).
3. In the repository, open **Settings, then Pages**, and set **Source** to **GitHub Actions**.
4. Open the **Actions** tab and wait for "Publish the sample to GitHub Pages" to finish (about a minute).
5. The sample is then at `https://<your-github-name>.github.io/<repository-name>/`. Send that link to the client.

Every time you push a change inside `prototype/` to the `main` branch, the sample is updated automatically.

### Push commands

```powershell
git init -b main
git add .
git commit -m "Add New Fort Studios photo selection sample"
git remote add origin https://github.com/<your-github-name>/<repository-name>.git
git push -u origin main
```

### Before you share

- **Public or private.** GitHub Pages is free only for public repositories. Anyone who finds a public repository can read the sample's code. The sample has made-up data and no secrets, so this is fine. A private repository with Pages needs a paid GitHub plan.
- **Keep the real build separate.** When real development starts, use a different private repository so client data, keys and the real code are never public.
- **Search engines.** The sample asks search engines not to list it. Only people with the link will normally find it.
- **Demo logins.** The sample shows its demo passwords on screen. They are not real.

## Try the sample

- Client view: demo gallery password `fort2026`. Swipe or tap to pick photos, use Phone 1 and Phone 2 to act as two people, and send the picks.
- Studio view: any email with the password `studio2026`. An email with "priya" or "rahul" signs in as a User. Any other email signs in as the Admin, with the demo code `123456`.

More detail is in `docs/ABOUT-THE-SAMPLE.md`.

## Rights

© 2026 New Fort Studios. All rights reserved. See `LICENSE`.
