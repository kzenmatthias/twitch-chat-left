# Changelog

## [Unreleased]

### Fixed

- Popup: declares its encoding, so the checkmark and the dash in "5–25s" cannot show up as garbled characters
- Popup: clear keyboard focus, a more visible switch when auto-claim is off, the explanation is tied to the switch for screen readers, and no transitions with reduced motion

### Changed

- Updated the development dependencies

## [1.4.0] - 2026-10-05

### Fixed

- Auto-claim finds the bonus button again when Twitch renders it without a real `<button>` around the chest icon, via `data-test-selector`, or with only a (localised) aria-label; disabled buttons are skipped (#9)
- Popup: `lang="en"`, a proper heading structure, and `aria-pressed` plus a checkmark on the active chat position instead of colour alone (#1, #3, #4)
- Accessible name for the chat toggle button in the chat header (#2)

### Removed

- Bingo auto-yoink helper for towdan (panel, `bingo.js` and its styles)

### Changed

- Auto-claim polls every 30 s instead of every 2 s while the tab is hidden, and checks right away when you come back (#5)

## [1.3.0] - 2026-05-17

### Added

- Auto-claim channel points: detects the green claim-bonus button next to chat and clicks it after a random 5–25s delay so it looks human
- Popup toggle (on by default) to enable/disable auto-claim, persisted via `chrome.storage.sync`

## [1.2.0] - 2026-05-17

### Added

- Bingo helper panel for towdan's custom Bingo: manually enter your numbers (DM'd to you), and the extension watches chat for PoguinBot's pull messages and auto-sends `!yoink` when one of your numbers is called
- Floating panel with add/remove number chips, auto-yoink toggle, manual `!yoink now` button, and a "Clear" button
- Draggable panel header — position persists across sessions and is re-clamped to viewport on resize
- 3-second delayed auto-yoink on match, with a loud blink/shake alert and pulsing button so you can click `!yoink now` to send sooner
- Pull-message parser: gated to author `PoguinBot`, reads message body only (ignores badge/username text), takes the last 1–99 number in the body, and skips winner announcements
- Panel is scoped to `twitch.tv/towdan` (activates/tears down on SPA navigation)
- State persisted in `chrome.storage.local`

## [1.1.0] - 2026-04-27

### Added

- Toggle button in the Twitch chat header to switch chat between left and right
- Popup UI (extension icon) to switch chat position
- Position preference saved via `chrome.storage.sync` (persists across sessions)
- Support for both expanded and collapsed sidebar states
- ESLint + Prettier setup for code linting and formatting

### Fixed

- Player double-offset when switching streams via SPA navigation
- Player position reset when toggling back to right side

## [1.0.0] - 2026-04-27

### Added

- Initial release
- CSS-only approach to move Twitch chat to the left side of the video player
- Manifest V3 Chrome extension
