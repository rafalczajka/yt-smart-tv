# Development

[Back to README](../README.md)

## Requirements

- **Node.js** 24+
- **npm** 11+
- A compatible browser (see [Browser compatibility](installation.md#browser-compatibility))

## Build From Source

1. Clone the repository:

   ```bash
   git clone https://github.com/rafalczajka/yt-smart-tv.git
   cd yt-smart-tv
   ```

2. Install dependencies:

   ```bash
   npm ci
   ```

3. Build the extension:

   ```bash
   npm run build
   ```

   This creates production builds and ZIP packages in:

   - Chromium (production build): `dist/chrome-mv3/`
   - Firefox (production build): `dist/firefox-mv2/`
   - Chromium (ZIP package): `dist/yt-smart-tv-*-chrome.zip`
   - Firefox (ZIP package): `dist/yt-smart-tv-*-firefox.zip`

4. Add the extension to your browser (choose one method):

   <details>
   <summary><strong>Chromium: Load unpacked</strong></summary>

   - Open `chrome://extensions` (or your browser's equivalent extensions page).
   - Enable **Developer mode** (top-right).
   - Click **Load unpacked** and select the `dist/chrome-mv3/` folder.

   </details>

   <details>
   <summary><strong>Firefox: Load temporary add-on</strong></summary>

   - Open `about:debugging#/runtime/this-firefox`.
   - Click **Load Temporary Add-on...**
   - Select `dist/firefox-mv2/manifest.json`.
   - **Note:** Temporary add-ons are removed when Firefox is closed/restarted (they are intended for development).

   </details>

   <details>
   <summary><strong>Firefox: Install from ZIP/XPI (persistent)</strong></summary>

   - Find the ZIP package: `dist/yt-smart-tv-*-firefox.zip`.
   - Rename the file from `.zip` to `.xpi`.
   - Open `about:addons` -> gear icon -> **Install Add-on From File...** -> select the `.xpi`.
   - **Note:** Standard Firefox requires a Mozilla-signed build for permanent installation; renaming `.zip` to `.xpi` does not sign it. Unsigned builds require Firefox Developer Edition/Nightly with signing disabled, or temporary installation as described above.

   </details>

## Run Locally

Run the extension in dev mode:

- Chromium: `npm run dev:chrome`
- Firefox: `npm run dev:firefox`

To build and package only one browser version, use `npm run build:chrome` or `npm run build:firefox`.

## Checks

Before submitting changes, run:

```bash
npm test
npm run lint
npm run typecheck
npm run format:check
```
