# FindTrace

A consent-based device finder: paying customers pair a device they own (or a
company-issued phone) with a code; that device grants location permission
itself, and only then does it show up on the owner's dashboard. Also
includes a real (checksum-validated) IMEI checker.

## Folder structure

```
findtrace-project/
├── frontend/                  the actual website
│   ├── index.html
│   ├── css/style.css
│   └── js/
│       ├── firebase-config.js  <- put YOUR Firebase project config here
│       └── app.js               all app logic (auth, pairing, dashboard...)
└── backend/                   Firebase project config (Auth + Firestore
    ├── firestore.rules         are Google's managed backend — no server
    ├── firebase.json           process to run yourself)
    ├── firestore.indexes.json
    ├── .firebaserc.example
    └── README.md               setup + deploy instructions
```

## Quick start

1. Read `backend/README.md` and follow the one-time Firebase setup (create
   project, enable Email/Password + Anonymous auth, create Firestore, enable
   the config values).
2. Paste your Firebase config into `frontend/js/firebase-config.js`.
3. Deploy `backend/firestore.rules` (`firebase deploy --only firestore:rules`)
   so the database is actually locked down — don't skip this step.
4. Host `frontend/` anywhere static (Firebase Hosting, Netlify, GitHub Pages,
   Vercel). It's plain HTML/CSS/JS, no build step required.

## What's real vs. still a demo

- **Real:** email/password accounts, Firestore-backed device pairing, live
  browser-geolocation sharing, ring/lost-mode, IMEI Luhn-checksum validation.
- **Still a demo:** the Plan/billing tab just flips a field — no payment
  processor is wired in. The IMEI brand/model lookup is a small illustrative
  sample, not a live GSMA/carrier registry.

## Publishing with GitHub + Vercel

1. **Add your Firebase config first** — edit `frontend/js/firebase-config.js`
   with your real project's values (see `backend/README.md`). Do this before
   pushing, or push a placeholder and edit-then-redeploy later.
2. Create a new empty repo on GitHub (no README/license, so it's truly empty).
3. From inside this project folder:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```
4. Go to https://vercel.com → **Add New... → Project** → import that GitHub repo.
5. Vercel will ask for a **Root Directory** — set it to `frontend`. Framework
   preset: **Other** (it's plain static HTML/CSS/JS, no build command needed).
6. Click **Deploy**. You'll get a live URL like `your-repo.vercel.app`.

`vercel.json` at the repo root is included as a backup so a plain `vercel`
CLI deploy from the repo root also works without manually setting the Root
Directory — but the dashboard's Root Directory setting (step 5) is the
simplest path if you're using GitHub import.

After that, any `git push` to `main` auto-redeploys the site — including
future edits to `frontend/js/firebase-config.js` if you rotate keys.

Still deploy `backend/firestore.rules` separately via the Firebase CLI (see
`backend/README.md`) — Vercel only hosts the static frontend; it has no
effect on your Firestore security rules.

## Important limits, by design

- A device only appears on a dashboard **after** it has been paired and has
  granted location permission in its own browser. There's no way to look up
  a phone number or IMEI's location without that device's participation —
  that's intentional, not a missing feature.
- Location only updates while the tracked phone keeps that browser tab open
  (or installed as a PWA). Always-on background tracking needs a native app.
- Use this only for devices you own or are authorized to manage (e.g. with
  an employee's knowledge) — see the disclaimer in the site footer.
