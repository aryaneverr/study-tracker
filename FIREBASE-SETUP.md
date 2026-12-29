# Enable multi-user login (one-time, free)

1. Go to https://console.firebase.google.com → Add project (e.g. mission-control).
2. Build → Authentication → Get started → enable **Google** sign-in.
3. Authentication → Settings → Authorized domains → add `aryaneverr.github.io`.
4. Build → Firestore Database → Create database (production mode).
5. Firestore → Rules → paste the rules from `firestore.rules` in this repo → Publish.
6. Project settings → Your apps → Web app → register app → copy the `firebaseConfig` values.
7. Paste those values into `index.html` where it says PASTE YOUR FIREBASE CONFIG (apiKey, authDomain, projectId, appId). The web apiKey is not a secret; security comes from the Firestore rules.
8. Commit/push. GitHub Pages redeploys automatically.

Each signed-in user only accesses `users/{their-uid}/items`, so accounts are fully separate.
