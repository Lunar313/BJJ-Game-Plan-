# BJJ Arsenal — Firebase Setup Guide

This doc walks you through wiring up real user accounts (login, signup, cross-device data sync) for BJJ Arsenal. Time required: about **10 minutes**.

The app works *without* Firebase — it just runs in offline-only mode (data lives in the user's browser, no accounts). Following these steps unlocks real accounts.

---

## What Firebase gives you

- Email + password user accounts
- Password reset via email
- Each user's game plans, journal, custom techniques, etc. synced to the cloud
- Login from phone, continue from laptop
- Free up to 50,000 monthly active users and 1 GB of stored data (more than enough to start)

---

## Step 1 — Create a Firebase project

1. Go to **https://console.firebase.google.com** and sign in with a Google account.
2. Click **"Add project"**.
3. Name it — for example, `bjj-arsenal`. Click **Continue**.
4. Google Analytics: you can disable it for now (uncheck the toggle). Click **Create project**.
5. Wait about 30 seconds for the project to be created, then click **Continue**.

---

## Step 2 — Register a Web App

You're now on the project overview page.

1. In the middle of the page you'll see icons for iOS / Android / Web. Click the **`</>` (Web)** icon.
2. App nickname: enter something like `bjj-arsenal-web`.
3. **Do NOT** check "Also set up Firebase Hosting" (you can use any host you like). Click **Register app**.
4. You'll now see a code block that looks like this:

```js
const firebaseConfig = {
  apiKey: "AIzaSyB...",
  authDomain: "bjj-arsenal.firebaseapp.com",
  projectId: "bjj-arsenal",
  storageBucket: "bjj-arsenal.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abcdef1234567"
};
```

**Copy this block.** You'll paste it into the HTML file in a moment.

5. Click **Continue to console**.

---

## Step 3 — Enable Email/Password authentication

1. In the left sidebar of the Firebase Console, click **Build → Authentication**.
2. Click **Get started**.
3. Under "Sign-in providers", click **Email/Password**.
4. Toggle **Enable** to ON. (Leave the second toggle "Email link" OFF for now.)
5. Click **Save**.

---

## Step 4 — Create the Firestore database

1. In the left sidebar, click **Build → Firestore Database**.
2. Click **Create database**.
3. Choose **Start in production mode**. Click **Next**.
4. Pick a region close to your users (e.g. `eur3` for Europe, `us-central1` for the US). Click **Enable**.
5. Wait about 60 seconds while the database is provisioned.

### Set the security rules

Once the database is up, click the **Rules** tab and replace whatever's there with:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

Click **Publish**.

These rules mean: every user can only read and write their own data, never anyone else's.

---

## Step 5 — Paste your config into BJJ Arsenal

1. Open `bjj-arsenal-prototype.html` in a text editor (TextEdit, VS Code, Notepad — anything).
2. Search for `FIREBASE CONFIG`. You'll find this block:

```js
const FIREBASE_CONFIG = {
  apiKey:            "PASTE_YOUR_API_KEY_HERE",
  authDomain:        "PASTE_YOUR_AUTH_DOMAIN_HERE",
  projectId:         "PASTE_YOUR_PROJECT_ID_HERE",
  storageBucket:     "PASTE_YOUR_STORAGE_BUCKET_HERE",
  messagingSenderId: "PASTE_YOUR_SENDER_ID_HERE",
  appId:             "PASTE_YOUR_APP_ID_HERE",
};
```

3. Replace each `"PASTE_..."` value with the matching value from the Firebase config you copied in Step 2. Keep the quotes. Example after pasting:

```js
const FIREBASE_CONFIG = {
  apiKey:            "AIzaSyB...",
  authDomain:        "bjj-arsenal.firebaseapp.com",
  projectId:         "bjj-arsenal",
  storageBucket:     "bjj-arsenal.appspot.com",
  messagingSenderId: "1234567890",
  appId:             "1:1234567890:web:abcdef1234567",
};
```

4. Save the file.

---

## Step 6 — Test it

1. Open `bjj-arsenal-prototype.html` in your browser.
2. You should now see the **BJJ ARSENAL** login screen.
3. Click **"Create an account"**, enter an email + password (min 8 characters), pick your belt, click **Create account**.
4. You're in. The top right shows your email and a green **Synced** indicator.
5. Add a game plan or log a session — within a second, data appears in Firebase Console → Firestore Database → `users/[your-uid]`.
6. Sign out (top right). Sign back in. Your data loads from the cloud.
7. Open the file on another device with your Firebase config — your data is there.

---

## Optional: deploy it online

Once Firebase is wired up, the same HTML file can be hosted on any static-file host:

- **Netlify Drop** — netlify.com/drop, drag the file in, done.
- **GitHub Pages** — push to a repo, enable Pages in settings.
- **Cloudflare Pages**, **Vercel**, **Firebase Hosting** — all free.

You'll also want to add your deployed domain to the **Authorized domains** list in Firebase Console → Authentication → Settings → Authorized domains. Otherwise login attempts from that domain will be blocked.

---

## Common issues

**"Firebase: Error (auth/configuration-not-found)"** — Email/Password sign-in is not enabled. Go back to Step 3.

**"Missing or insufficient permissions"** when saving data — Firestore rules are wrong. Re-paste the rules from Step 4 and click Publish.

**Login works locally but not after deploy** — Add your live domain to Authentication → Settings → Authorized domains.

**You want to remove a test account** — Firebase Console → Authentication → Users → click the user → Delete account.

---

## What's next

Once you've launched and have a handful of users, the natural next moves are:

- **Social login** (Google, Apple) — toggle on in Firebase Console, then a small code change.
- **Email verification** before allowing access.
- **Profile editing** — change name, belt, password.
- **Account deletion** — let users delete their account and data (required by GDPR/CCPA if you have EU/California users).

Ping me when you're ready and I'll wire any of those up.
