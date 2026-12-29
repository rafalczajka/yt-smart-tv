# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.1] - 2026-12-29

### Changed

- Update the Smart TV button's appearance and hover effects to match YouTube's redesigned sidebar in both expanded and collapsed views.

### Fixed

- Restore the Smart TV button's position immediately after Shorts in the collapsed sidebar.
- Show a visible focus ring when navigating to the Smart TV button with the keyboard.

## [1.1.0] - 2026-11-05

### Changed

- Refresh the popup and settings interface, with clearer layouts and links to support and release notes.
- Update Chrome Web Store screenshots.

### Fixed

- Ensure the Smart TV player button appears even when the video player loads slowly.
- Save settings changes immediately and consistently use the latest preferences when opening TV mode.
- Open TV tabs in the same browser window as the source YouTube page.
- Keep TV-mode compatibility adjustments from affecting other YouTube pages.

## [1.0.8] - 2026-09-03

### Fixed

- Ensure injected buttons are cleanly removed when disabled.
- Keep the mini sidebar button hover color consistent in light and dark themes.

## [1.0.7] - 2026-08-12

### Fixed

- Fix the extension not working on Firefox.

## [1.0.6] - 2026-08-08

### Changed

- Improve labels and descriptions in the extension settings and popup.
- Refine the extension description, project links, and installation instructions.

### Security

- Update dependencies to address known security vulnerabilities.

## [1.0.5] - 2026-03-29

### Added

- Add a privacy policy.
- Add Chrome Web Store listing assets (store icon and screenshots).

### Fixed

- Make TV exit overlay detection work regardless of the YouTube UI language.

### Changed

- Update dependencies and apply audit-related fixes.

## [1.0.4] - 2026-03-20

### Changed

- Update dependencies.

## [1.0.3] - 2026-03-01

### Changed

- Update dependencies.

## [1.0.2] - 2026-02-17

### Added

- Exit TV mode by holding `Esc` for 3 seconds.

### Fixed

- Handle TV exit on the `WELCOME` page.

## [1.0.1] - 2026-01-26

### Added

- Exit TV mode with `Esc` on the account selector screen.

### Fixed

- Preserve incognito context when launching TV mode from the popup.
- Persist options changes even if the options page is closed quickly.
- Correct mini guide button hover behavior.

### Changed

- Documentation updates.
- Dependency updates.

## [1.0.0] - 2026-01-01

### Added

- YouTube UI integration (sidebar + player button) to open YouTube in TV mode.
- Popup with quick actions (open YouTube, open TV mode, open extension options).
- Options page to configure which buttons are shown and how TV mode opens (new window/tab, fullscreen).
- Firefox build support alongside Chromium builds.
- Unit tests with Vitest.
- GitHub Actions CI workflow.
