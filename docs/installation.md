# Installation

[Back to README](../README.md)

## Browser Compatibility

- Google Chrome
- Mozilla Firefox
- Microsoft Edge, Brave, Vivaldi, and other Chromium-based browsers

## Chrome Web Store

For Google Chrome and other Chromium-based browsers, install the published version from the [Chrome Web Store](https://chromewebstore.google.com/detail/youtube-smart-tv/hbjlacanppahcoagjkfgpkolhbfdkmdi).

## GitHub Releases

1. Go to [Latest Release](https://github.com/rafalczajka/yt-smart-tv/releases/latest).
2. Download the ZIP package for your browser:
   - Chromium: `yt-smart-tv-*-chrome.zip`
   - Firefox: `yt-smart-tv-*-firefox.zip`
3. Add the extension to your browser:

   <details>
   <summary><strong>Chromium</strong></summary>

   - Unzip `yt-smart-tv-*-chrome.zip`.
   - Open `chrome://extensions`.
   - Enable **Developer mode** (top-right).
   - Click **Load unpacked** and select the extracted folder.

   </details>

   <details>
   <summary><strong>Firefox</strong></summary>

   - Unzip `yt-smart-tv-*-firefox.zip`.
   - Open `about:debugging#/runtime/this-firefox`.
   - Click **Load Temporary Add-on...** and select `manifest.json` in the extracted folder.
   - **Note:** This installation lasts until Firefox restarts. Permanent installation in standard Firefox requires a Mozilla-signed build.

   </details>

To build and install your own copy, see [Build from source](development.md#build-from-source).
