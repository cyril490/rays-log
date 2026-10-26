# Ray's Log

Personal training, food and progress tracker. Installable web app with offline support, synced between devices through Firebase.

## Structure

- `public/index.html` the whole app (plan data, UI, sync)
- `public/notes.json` notes from Claude, shown in the Notes tab (newest `at` first)
- `public/sw.js` offline cache
- `public/manifest.webmanifest`, `public/icons/` home screen install
- `firestore.rules` each Google account can only read and write `users/{uid}`

## Data

Per person data lives in Firestore at `users/{uid}`. Each change is written as a merge of the one changed field, so edits from different devices combine. Personal starting numbers live in `state.profile` in Firestore, not in the code.

## Deploy

```
firebase deploy --only hosting,firestore:rules
```

Firebase project: `ray-log`. Open the app at `https://ray-log.firebaseapp.com` (the `.web.app` address redirects there so Google sign in works inside the iPhone home screen app).

## Adding a note

Add an entry to the top of `public/notes.json` with a new `at` timestamp, commit, push, deploy. The Notes tab shows a red dot until it is read.
