# Neocities update checklist

## Site being updated

Local source folder:

```text
~/Downloads/New Folder With Items/daily-fabrication-html
```

This folder is a **finished static site**. No Node.js, npm, Vite, AI Studio, Gemini key, or build step is needed for Neocities.

Current local size: **about 348 MB**. Check your Neocities plan/storage. The Free plan lists **1 GB storage / 200 GB bandwidth**; existing files on your domain also count. The Free allowed-file-types list includes `.html`, `.htm`, `.js`, `.css`, `.png`, `.jpg`, `.md`, and `.json`. This output currently uses only `.html`, `.png`, `.jpg`, and `.md`. Remove stale remote files if your domain is over the storage limit.

## 1. Where to upload

Upload the **contents inside** `daily-fabrication-html`, preserving folder names, to the root of your Neocities domain.

At the domain root, you should have:

```text
index.html
downloads.html
README.md                 optional
NEOCITIES-CHANGES.md      optional
games/
assets/
downloads/
```

Opening `https://YOUR-SITE.neocities.org/` should load `index.html`.

Do **not** rename `index.html`, `games`, `downloads`, `assets`, any linked game file, or any linked image. Paths are relative. Do not upload `node_modules`, `src`, `package.json`, `vite.config.ts`, `dist`, or `.DS_Store`. If `index.html` already exists at the Neocities domain root, replace it; merge only if you have separate customizations that must be preserved.

## 2. Neocities CLI

With Neocities CLI installed and API-key setup complete:

```sh
cd ~/Downloads/"New Folder With Items"/daily-fabrication-html
neocities push --dry-run .
neocities push .
```

Notes:

- `neocities push` uploads new and changed files; it does **not** require rebuilding.
- `neocities push` normally keeps remote files that are not in the local folder.
- Do **not** blindly use `neocities push --prune .` unless this folder contains **everything** that should remain on the domain. `--prune` can delete unrelated remote files.
- `.DS_Store` has been removed locally.
- API keys are not included in this output.

## 3. Pages added or made playable

### BitLife

- Source page added: `downloads/bitlife.html`
- Secret menu entry added: **BitLife**
- Category: **Arcade**
- Menu `iframeSrc`: `./downloads/bitlife.html`
- Copied from local Downloads `bitlife.html`
- Added `safeGetGamepads`, returning no controllers if Chrome blocks gamepad permissions.
- Added harmless `downloads/logo.png`
- Added `downloads/TemplateData/progressEmpty.Dark.png`
- Added `downloads/TemplateData/progressFull.Dark.png`

### Bloons TD 5

- Source page added: `downloads/bloons-TD-5.html`
- Secret menu entry added: **Bloons TD 5**
- Category: **Arcade**
- Menu `iframeSrc`: `./downloads/bloons-TD-5.html`
- Copied from local Downloads `bloons-TD-5.html`
- Added `safeGetGamepads`, returning no controllers if Chrome blocks gamepad permissions.
- Verified its Ruffle/Flash canvas in Chromium.
- No external `.swf`, `.js`, or asset companion files are needed; the game page unpacks its bundled content.

### Madalin Stunt Cars 2

- Source page added: `downloads/madalin-stunt-cars-2.html`
- Secret menu entry added: **Madalin Stunt Cars 2**
- Category: **Racing**
- Menu `iframeSrc`: `./downloads/madalin-stunt-cars-2.html`
- Copied from local Downloads `madalin-stunt-cars-2.html`
- Added `safeGetGamepads`, returning no controllers if Chrome blocks gamepad permissions.
- Verified canvas rendering and no matching console errors in testing.

### Space Waves

- Page included: `downloads/space-waves.html`
- Secret menu entry added: **Space Waves**
- Category: **Arcade**
- Menu `iframeSrc`: `./downloads/space-waves.html`
- Added `safeGetGamepads`, returning no controllers if Chrome blocks gamepad permissions.
- Added `downloads/logo.png`
- Disabled optional Microsoft Start ads in this standalone copy.
- Verified rendering and console checks in testing.

### Eugene’s Life / Eugenes Life

- Page included: `downloads/eugenes-life.html`
- Secret menu entry added: **Eugene’s Life**
- Category: **Arcade**
- Menu `iframeSrc`: `./downloads/eugenes-life.html?v=gamepad-fixed-1`
- Added `safeGetGamepads`, returning no controllers if Chrome blocks gamepad permissions.
- Prevented empty Poki `fetch` calls from reading `index.html`/the game page as JSON; return harmless `{}` instead.
- Disabled unavailable Unity3D telemetry rewrites to a local `e` file; return harmless JSON instead.
- Verified rendering and no console errors in testing.
- The `?v=gamepad-fixed-1` query string is only cache busting; keep it or hard-refresh after updating.

### Eaglercraft

- Page included: `downloads/eaglercraft-26.2-single-a07aaa7656796892.html`
- Secret menu entry added: **Eaglercraft**
- Displayed subtitle: **Play Eaglercraft in your browser.**
- Category: **Arcade**
- Menu `iframeSrc`: `./downloads/eaglercraft-26.2-single-a07aaa7656796892.html`
- Actual bundled version: **Eaglercraft 26.2 0.4-dev**
- Verified canvas rendering and no matching console errors in testing.
- No extra `.wasm`, `.pak`, `.dat`, `.bin`, `.swf`, `.zip`, or `.mp3` files are referenced by this page; its needed content is embedded in the HTML. Check the page itself if your copy requests external assets.

### Granny

- Source page added: `downloads/granny.html`
- Secret menu entry added: **Granny**
- Category: **Action**
- Menu `iframeSrc`: `./downloads/granny.html`
- Copied from local Downloads `granny.html`
- Added `safeGetGamepads`, returning no controllers if Chrome blocks gamepad permissions.
- Added harmless `downloads/logo.jpg`, `downloads/unity-logo-dark.png`, `downloads/unity-progress-bar-empty.png`, and `downloads/unity-progress-bar-full.png` placeholders if those optional loading images were absent.
- The source contains an embedded ZIP containing `Granny.data`, `Granny.wasm`, `Granny.framework.js`, sounds, and `StreamingAssetsUrl: "StreamingAssets"`. If a particular copy requests external `StreamingAssets`, upload `downloads/StreamingAssets/` matching its expectations.
- **No testing was performed for this addition.**

### Geometry Dash

- Source page added: `downloads/geometry-dash.html`
- Secret menu entry added: **Geometry Dash**
- Category: **Arcade**
- Menu `iframeSrc`: `./downloads/geometry-dash.html`
- Copied from local Downloads `Geometry Dash.html` as `geometry-dash.html`
- Added `safeGetGamepads`, returning no controllers if Chrome blocks gamepad permissions.
- This copy uses `<base href="https://cdn.jsdelivr.net/gh/Ale7208/geometry-dash-wasm/">`, so bundled external WASM/data/assets are loaded from **CDN.jsdelivr.net** unless your copy embeds them. Internet access is required; no separate local `.wasm` or `.data` files are included. Google Analytics is present in the source and can be removed if unwanted.
- **No testing was performed for this addition.**

### GUST

- Source page added: `downloads/GUST.html`
- Secret menu entry added: **GUST**
- Category: **Arcade**
- Menu `iframeSrc`: `./downloads/GUST.html`
- Copied from local Downloads `GUST.html` as `GUST.html`
- Bundled page title: **GUST Browser**
- **No testing or bug fixing performed.**

### Demolition Derby (existing secret-arcade game, repaired)

- App `iframeSrc` changed to `./games/demolition-derby-crash-racing-fixed2.html`
- Upload `games/demolition-derby-crash-racing-fixed2.html`
- Upload `games/Build/Poki.jpg`
- Fixed accidental injection of embedded `null.html` (a “page not found” HTML page) as JavaScript.
- Added safe handling for `navigator.getGamepads` `SecurityError`.
- Added safe handling for incomplete Poki ad-settings responses.
- Fixed disabled Unity3D rewriting / missing `Poki.jpg` loading artifacts in the tested copy.
- Verified launch, rendering, and no matching console errors in testing.

## 4. Secret-menu changes in `index.html`

The secret press-room arcade opens by clicking **The Metro Chronicle** logo **three times quickly**. The top **The Metro Chronicle** logo or masthead logo both work. Then choose **Arcade**, **Racing**, or search **All**.

New entries added to `GAMES`:

```js
{
  id: 'eugenes-life',
  title: "Eugene's Life",
  subtitle: 'Play the bundled Eugene’s Life game.',
  icon: Gamepad2,
  iframeSrc: './downloads/eugenes-life.html?v=gamepad-fixed-1',
  category: 'Arcade',
},
{
  id: 'space-waves',
  title: 'Space Waves',
  subtitle: 'Play the bundled Space Waves game.',
  icon: Joystick,
  iframeSrc: './downloads/space-waves.html',
  category: 'Arcade',
},
{
  id: 'eaglercraft',
  title: 'Eaglercraft',
  subtitle: 'Play Eaglercraft in your browser.',
  icon: Grid2X2,
  iframeSrc: './downloads/eaglercraft-26.2-single-a07aaa7656796892.html',
  category: 'Arcade',
},
{
  id: 'bitlife',
  title: 'BitLife',
  subtitle: 'Play the bundled BitLife life simulator.',
  icon: Gamepad2,
  iframeSrc: './downloads/bitlife.html',
  category: 'Arcade',
},
{
  id: 'bloons',
  title: 'Bloons TD 5',
  subtitle: 'Play Bloons Tower Defense 5.',
  icon: Grid2X2,
  iframeSrc: './downloads/bloons-TD-5.html',
  category: 'Arcade',
},
{
  id: 'stunt-cars',
  title: 'Madalin Stunt Cars 2',
  subtitle: 'Play Madalin Stunt Cars 2.',
  icon: Car,
  iframeSrc: './downloads/madalin-stunt-cars-2.html',
  category: 'Racing',
},
```

Required `ExtendedGameId` additions if patching the original AI Studio/Vite source instead of using built `index.html`:

```ts
| 'eugenes-life'
| 'space-waves'
| 'eaglercraft'
| 'bitlife'
| 'bloons'
| 'stunt-cars'
```

**Secret-menu count changed from 13 to 27.** The list includes existing games: **Retro Bowl College**, **Football Bros**, **Basket Random**, **Super Liquid Soccer**, **Polytrack**, **Drive Mad**, **Demolition Derby**, **Tag**, **Five Nights at Freddy's**, **Papa's Pizzeria**, **Scoop Hunter**, **Leak Sweeper**, **Edition 2048**, plus the fourteen games above.

Removed from secret arcade:

- `retro-bowl` / **Retro Bowl**; `games/retro-bowl.html`
- `getaway-shootout` / **Getaway Shootout**; `games/getaway-shootout.html`
- Known unused matching `assets/aistudio/retro-bowl_d0555617.html`
- Known unused matching `assets/aistudio/getaway-shootout_fb26a89e.html`

**Retro Bowl College was not removed.**

On an existing Neocities site, remove remote copies of deleted files if they were previously uploaded, for example:

```sh
neocities delete games/retro-bowl.html
neocities delete games/getaway-shootout.html
neocities delete assets/aistudio/retro-bowl_d0555617.html
neocities delete assets/aistudio/getaway-shootout_fb26a89e.html
```

Only run deletion commands for files you know are safe to remove. `neocities push` alone will not delete old remote files.

Other homepage changes:

- The temporary **“Open all HTML pages from Downloads →”** button/link was removed from `index.html`.
- `downloads.html` was rebuilt accurately. In the currently staged local output it lists the **6 HTML pages currently in `downloads/`**, not stale entries. Re-upload `downloads.html`.
- `downloads.html` itself is still available, but no homepage button links to it unless you add one.
- No Gemini API key or `.env.local` is needed. No server-side component was found.

## 5. Original AI Studio source-project version

If updating an AI Studio/Vite source project rather than just uploading built output:

1. Add the six `GAMES` objects shown above to `src/components/SecretArcade.tsx`.
2. Add the six `ExtendedGameId` union values shown above.
3. Remove `retro-bowl` and `getaway-shootout` `GAMES` entries if they still exist.
4. Copy `downloads/bitlife.html`, `downloads/bloons-TD-5.html`, `downloads/madalin-stunt-cars-2.html`, `downloads/eugenes-life.html`, `downloads/space-waves.html`, and `downloads/eaglercraft-26.2-single-a07aaa7656796892.html` to `public/downloads/`.
5. Copy `downloads/logo.png`, `downloads/TemplateData/progressEmpty.Dark.png`, `downloads/TemplateData/progressFull.Dark.png`, and `games/Build/Poki.jpg` equivalents to `public/...` matching paths.
6. Apply the `safeGetGamepads`, Eugene’s Life `window.fetch` / `rewriteURL`, Space Waves ad/logo, and Demolition Derby patches to the original embedded game files.
7. Build with `npm run build`, then upload contents of `dist/`, not `src/`. Use `viteSingleFile` only if you want a single `index.html`, but keep `games/`, `assets/`, `downloads/`, and `downloads.html` alongside it.

Reusable shim to insert at the beginning of Unity game HTML:

```js
(function () {
  var originalGetGamepads = null;
  try {
    originalGetGamepads = navigator.getGamepads
      ? navigator.getGamepads.bind(navigator)
      : null;
  } catch (_) {}

  function safeGetGamepads() {
    try { return originalGetGamepads ? originalGetGamepads() : []; }
    catch (_) { return []; }
  }

  try {
    Object.defineProperty(navigator, 'getGamepads', {
      value: safeGetGamepads,
      configurable: true,
    });
  } catch (_) {
    try { navigator.getGamepads = safeGetGamepads; } catch (_) {}
  }
})();
```

## 6. Final verification

1. Open `https://YOUR-SITE.neocities.org/`.
2. Confirm `games/`, `assets/`, `downloads/`, and `downloads.html` uploaded with capitalization and filenames unchanged.
3. Press **Cmd + Shift + R** on macOS Chrome, or **Ctrl + Shift + R** on Windows/Linux Chrome.
4. Open **F12 → Console**, clear it, then reproduce.
5. Triple-click **The Metro Chronicle**.
6. Search for **BitLife**, **Bloons TD 5**, **Madalin Stunt Cars 2**, **Space Waves**, **Eugene’s Life**, **Eaglercraft**, and **Demolition Derby**.
7. Launch each; check Console for `SecurityError`, `getGamepads`, `Unexpected token`, `not valid JSON`, `SyntaxError`, missing `.js` / `.wasm` / `.pak` / `.data` / `.unityweb` / `.png` / `.jpg`, or `Unity content` errors.
8. Confirm **Retro Bowl** and **Getaway Shootout** are absent; **Retro Bowl College** remains.
9. Confirm no homepage **Downloads** button was re-added unless wanted.
10. Test `https://YOUR-SITE.neocities.org/downloads.html` if using it.

If something still fails, record which game, whether it fails on `file://` or on Neocities, and paste the **new Console error**; Chrome console errors are more useful than only the on-page Unity message.
