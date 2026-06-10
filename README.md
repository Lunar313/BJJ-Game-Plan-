# BJJ Arsenal

A Brazilian Jiu-Jitsu training companion. Game plans you build like decision trees, a roll journal that surfaces patterns over time, a card-game-style duel mode, a library of fundamental concepts, and a full IBJJF competition toolkit.

Single-file web app. No build step. Runs in any modern browser.

## Features

**Game Plans.** Build a tree-shaped game plan rooted at any position. Each branch is a reaction ("opponent postures up") leading to a technique, leading to a new position. Add custom techniques, custom positions, and custom reactions — BJJ is too big for any fixed library.

**Roll Journal.** Log a session in 30 seconds: partner, belt, rounds, submissions you hit, submissions that caught you, mood, notes. Over time, the app surfaces patterns — *"You've been caught in 3× Triangle recently — drill the defense?"*. Edit or delete any session.

**Duel Mode.** A turn-based grappling card game. Pick your opponent's belt, start in closed guard, play a card from your current position. Success depends on the belt gap and the move's difficulty. First to three exchanges or a submission wins.

**Concepts.** Fifteen core BJJ principles — frames, hip escape, posture breaking, kuzushi, pressure, timing, breathing — each with a summary, key principles, and related techniques. Add your own concepts to capture what your coach teaches.

**Competition.** IBJJF point tracker (sweep, pass, mount, back, advantages, penalties), match timer (5/6/7/8/10 min), weight-class calculator (gi + no-gi, male + female), opponent scouting notes, daily weight log, pre-match visualization read out loud through your browser's speech synthesis. Edit the visualization script to match your headspace.

**Real accounts.** Optional Firebase integration unlocks email + password login, password reset, and cross-device sync of every plan, technique, session, and note. See `FIREBASE-SETUP.md`.

## Running it locally

Open `index.html` in any modern browser. That's it.

Without Firebase configured, the app runs in offline-only mode — data lives in `localStorage`. To enable real accounts and cloud sync, follow `FIREBASE-SETUP.md` (about 10 minutes).

## Deploying

The app is a single static HTML file. Deploy it to any static-file host:

- **Netlify Drop** (`netlify.com/drop`) — drag the file in, get a URL in seconds.
- **GitHub Pages** — in repo settings, enable Pages from the `main` branch. The site will be at `https://<your-username>.github.io/<repo-name>/`.
- **Vercel** / **Cloudflare Pages** / **Firebase Hosting** — all free tiers more than enough.

If you've enabled Firebase, remember to add your live domain to *Firebase Console → Authentication → Settings → Authorized domains* before users will be able to log in from it.

## Project layout

```
bjj-arsenal/
├── index.html          The full app, single self-contained file
├── FIREBASE-SETUP.md   Step-by-step guide to enabling real accounts
└── README.md           This file
```

## Tech notes

- Vanilla HTML, CSS, JavaScript. No framework.
- Firebase compat SDK v10 (loaded via CDN on demand).
- Web Speech API for the visualization (Chrome / Safari / Edge).
- Data stored client-side in `localStorage`, optionally mirrored to Firestore.

## Status

Working prototype. Suitable for sharing with training partners and gathering feedback. Not yet a published mobile app.

## License

All rights reserved. Add a license here if you plan to open-source it.
