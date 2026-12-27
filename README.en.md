# BunnyBoard 🐰

[Versión en español](README.md)

A shared whiteboard: you pick a name, choose an animal and draw or write with everyone else.
Hovering over something shows whose it is (on a phone: hand tool and tap).

It's a static site, with no build step. Without setting up Firebase it runs in **local mode**:
the drawings stay only in your browser.

## Making it shared (free, a few minutes)

1. Go to https://console.firebase.google.com and create a project (Analytics isn't needed).
2. **Authentication** → Get started → Sign-in method → enable **Anonymous**.
3. **Realtime Database** → Create database → locked mode.
4. In the **Rules** tab, paste the whole contents of `database.rules.json` and publish.
5. **Project settings** → Your apps → Web (`</>`) → register the app and copy the values
   into `config.js`. `databaseURL` must be there; if it doesn't show up, copy it from the Realtime Database page.

The values in `config.js` can be public: what protects the board are the rules.

## Publishing it on GitHub Pages

In this repository, turn on Settings → Pages → Deploy from a branch → `main` and `/ (root)`.
It will be at `https://bunnybraixen.github.io/bunnyboard/`.

## Good to know

- Each person can only move, edit or delete their own things; the server rules enforce it.
- Identity lives in the browser: if someone clears their data or switches devices, they can no longer edit what they made before.
- Names aren't unique and aren't verified.
- To moderate, delete items (or all of `items`) from the Firebase console.
- The 3000 most recent items are shown.
- Firebase's free plan allows 100 simultaneous connections.
