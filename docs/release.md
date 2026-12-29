# Release Checklist

Publish the GitHub release first, then submit the Chrome package manually to the Chrome Web Store. Firefox builds are distributed through GitHub Releases only.

## 1. Prepare the Release

1. Start from an up-to-date `main` branch. Check `git status` for local changes and identify the tag of the [latest GitHub release](https://github.com/rafalczajka/yt-smart-tv/releases/latest).
2. Review every commit and the full diff since that tag. Replace `vX.Y.Z` with the **previous** release tag:

   ```bash
   git fetch --tags
   git log --oneline vX.Y.Z..HEAD
   git diff vX.Y.Z HEAD
   ```

3. Manually set the `version` field in `package.json` to the new version, then run the following command to update `package-lock.json`:

   ```bash
   npm install
   ```

4. In [CHANGELOG.md](../CHANGELOG.md), add `## [X.Y.Z] - YYYY-MM-DD` below `## [Unreleased]`. Use the GitHub release date. Move any relevant unreleased entries into the new section and summarize notable changes from the user's perspective under headings such as `### Changed` and `### Fixed`.
5. Commit the version bump and changelog with the message `Release vX.Y.Z` (for example, `Release v1.1.0`). Keep the Chrome Web Store version and date in the README unchanged until the update is live.

## 2. Build and Test

Run the checks and build both ZIP packages locally from the release commit:

```bash
npm ci
npm run format:check
npm run lint
npm run typecheck
npm test
npm run build
```

Follow the [manual installation instructions](installation.md#github-releases) using the new ZIPs from `dist/`. Test both Chromium and Firefox:

- [ ] Open a video in TV mode from the player and verify that playback resumes at the same position.
- [ ] Open TV mode from the expanded and collapsed sidebars. Check hover, keyboard focus and activation in both themes.
- [ ] Navigate between YouTube pages without reloading. Check for missing or duplicate buttons.
- [ ] Open regular YouTube, TV mode and settings from the popup.
- [ ] Toggle each control, verify the changes on YouTube and reopen settings to confirm they persist.
- [ ] Test opening TV mode in a new tab in the source window, a separate window and a fullscreen window.
- [ ] [Pair a phone](usage.md#link-your-phone-with-a-tv-code) and control playback.
- [ ] Verify each change listed in the new changelog entry, including relevant regression cases.

If anything fails, fix it, commit the changes, rebuild and retest. Push the tested commit to `main` and wait for CI to pass.

## 3. Publish on GitHub

1. [Draft a new release](https://github.com/rafalczajka/yt-smart-tv/releases/new). Create a tag in the format `vX.Y.Z` targeting the exact commit you tested. Use the same value for the release title.
2. Copy only the body of the new changelog entry, omitting the version and date heading. Promote each section heading from H3 to H2 (for example, `### Fixed` becomes `## Fixed`).
3. Attach both tested ZIPs as release assets:
   - `dist/yt-smart-tv-X.Y.Z-chrome.zip`
   - `dist/yt-smart-tv-X.Y.Z-firefox.zip`
4. Preview the notes, verify the tag and both filenames, then select **Publish release**.

## 4. Submit to the Chrome Web Store

1. Open **YouTube Smart TV** in the [Developer Dashboard](https://chrome.google.com/webstore/devconsole).
2. Under **Package**, select **Upload New Package** and upload the same Chrome ZIP attached to the GitHub release.
3. Leave the listing unchanged unless an update is needed. If the description or screenshots change, keep [the store listing](../assets/store/CHROME_WEB_STORE.md) in sync.
4. Select **Submit for review** and check the publication settings before confirming:
   - **Skip review: leave unchecked.** This option is limited to [eligible safe static rule updates](https://developer.chrome.com/docs/webstore/skip-review). The extension uses dynamic `declarativeNetRequest` rules to modify request headers.
   - **Publish automatically: leave checked** so the update goes live after approval without a second manual step. See [Chrome Web Store publishing options](https://developer.chrome.com/docs/webstore/publish).
5. Confirm the submission. Once the new version is visible on the [public store page](https://chromewebstore.google.com/detail/youtube-smart-tv/hbjlacanppahcoagjkfgpkolhbfdkmdi), update the Chrome Web Store row in [README.md](../README.md) with the published version and store publication date.
