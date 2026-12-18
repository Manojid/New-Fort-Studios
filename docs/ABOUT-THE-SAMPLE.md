# About the sample

The sample in `prototype/` is a clickable preview of the New Fort Studios photo selection service. It uses made-up photos and data, and nothing is really sent, saved or uploaded.

## What it shows

**Client side (opens from a link, works on phone, tablet and computer)**
- Optional gallery password, with a block after 5 wrong tries.
- "Who is picking?" first-name screen, so two people can share one list.
- Swipe to pick, reject or skip. A grid with filters, full screen photo viewer, and review and send.
- Landscape and portrait photos mixed.
- New Fort Studios name and rights wording on every page.

**Studio side**
- Sign-in with Forgot password and reset steps, and a code for the Admin.
- Two login types: one Admin and many Users, with fixed rules.
- Home, Event, Upload photos (drag and drop or choose a folder), Collect originals (with changes since the last collection), Users, Online storage (Google Drive), Activity log.

## Demo logins (made up)

| Where | Login |
| --- | --- |
| Client gallery password | `fort2026` |
| Studio sign-in | any email, password `studio2026` |
| Studio as a User | an email containing `priya` or `rahul` |
| Studio as the Admin | any other email, then the code `123456` |

## What is not real yet

- No real server, database, Google Drive connection or sign-in.
- The Upload App is shown as a window inside the page. The real one is a Windows program.
- "Collect originals" shows how it will work. It does not copy real files.
- The gallery link, Google screens and emails are mock-ups.

## Build plan in brief

1. Setup and a short test of the risky parts (Drive speed, photo pairing, resume after a crash).
2. Studio sign-in, Users and the database.
3. Client gallery.
4. Upload App.
5. Collect originals.
6. Storage and the Google Drive connection.
7. Hardening and a pilot with one real event.

Planned tools: React, Vite, TypeScript and Tailwind for the websites; Hono on Cloudflare Workers for the server; Supabase for the database and sign-in; Google Drive now and Cloudflare R2 later for photo storage; Tauri for the Windows Upload App.

The full plan is kept separately by New Fort Studios.
