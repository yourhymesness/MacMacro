# Changelog

## 0.2.1 — Initial public beta candidate

### Added
- Native macOS keyboard and mouse automation, text entry, and app/URL launching.
- Run once, repeat, alternate, and repeat-while-held modes.
- Keyboard command repeat shorthand (e.g. `{{TAB:6}}`).
- Configurable command delay and key hold.
- Quick command insertion and built-in command reference.
- SDK 3 manifest and universal Apple Silicon/Intel executable.

### Fixed
- Removed Node.js runtime dependency to address plugin startup failures.
- Improved settings persistence and saving feedback.
- Improved consecutive keystroke delivery using batches and explicit key hold timing.
- Improved diagnostic logging and error handling.

### Known limitations
- macOS only; accessibility permissions are required, and text entry may require System Events automation.
- Dynamic interfaces may change navigation order; some applications require longer delays.
- Macro recording, visual editing, variables, conditional logic, and import/export are not implemented.
- Full compatibility with third-party macro syntax is not guaranteed.
- Cross-version macOS testing, official Marketplace validation and DRM testing remain outstanding.
- v0.1.5 keyboard reliability was confirmed by the developer's user testing; the later beta needs broader end-to-end testing.
