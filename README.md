# Iron Ledger — installable build

A self-contained web app. No build step, no dependencies, no server code.
Put these files on any HTTPS host and it installs on Android and iOS like a native app.

```
index.html              the whole app
manifest.webmanifest    name, icons, standalone display
sw.js                   offline cache
icon-*.png              launcher icons
```

**Live at https://tamojeetk.github.io/iron-ledger/**

**Case study: https://tamojeetk.github.io/iron-ledger/case-study/** — problem framing,
product decisions and what changed after feedback.

## 1. Hosting

This repo deploys itself via GitHub Pages from `main`. Push to `main` and the
live site updates within a minute or so.

If you'd rather host it elsewhere, every file here is static — drag the folder
onto app.netlify.com/drop, or `npx vercel deploy --prod`. HTTPS is required
either way; service workers and install prompts don't run over plain HTTP.

There's no login. Anyone with the URL gets a working, empty copy of the app —
they can't see your data, which lives only in your own browser.

## 2. Install it

- **Android / Chrome** — open the URL, then either tap the install prompt or use
  menu → *Install app*. There's also an Install button under **Me → Install**.
- **iPhone / Safari** — open the URL, tap Share, then *Add to Home Screen*.
  iOS only offers this in Safari, not Chrome.

Once installed it launches full screen with no address bar and works with no
connection. Your log lives in the browser's local storage on that device.

## 3. Turn the AI back on (optional)

Outside Claude there's no model attached, so physique analysis and plan
generation are off until you connect one. Iron Ledger talks to Gemini directly.

1. Get a key at aistudio.google.com/apikey
2. In the app: **Me → AI provider**, paste the key, tap **Connect**
3. Pick a model from the list it pulls back, and you're done

The key is stored on your device only and is sent to Google and nowhere else.
It is still readable by anyone who can open your copy of the page, so restrict
it to the *Generative Language API* in Google Cloud Console → Credentials.

Everything else — logging, the muscle map, the volume heatmap, your saved
programme — works with no key at all.

## What differs from the Claude version

| | Claude artifact | This build |
|---|---|---|
| Data | syncs to your Claude account, any device | this device only |
| AI | built in | your own Gemini key |
| Offline | no | yes |
| Home screen | no | yes |

## Updating

Replace `index.html` and bump the version in `sw.js`:

```js
const CACHE = 'iron-ledger-v2';   // was v1
```

Without the bump, installed copies keep serving the old cached page.

## Backing up

**Me → Copy backup** puts the whole dataset on your clipboard as JSON. Worth
doing before you clear browser data or move phones — local storage is not
backed up by iCloud or Google account sync.
