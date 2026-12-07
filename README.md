# MacMacro

Native macOS macro automation for Elgato Stream Deck, developed by HiTech Productions.

**Version 0.2.1 beta** · Apple Silicon and Intel · SDK 3 · MIT license

## Features

- Keyboard shortcuts, text entry, mouse movement, clicks and scrolling.
- Launch applications and open websites.
- Configurable command delays and key hold durations.
- Run once, alternate two macros, repeat a fixed number of times, or repeat while held.
- Repeat shorthand and quick command insertion.
- Native plugin executable; no Node.js runtime download required.

## Requirements and installation

Declared minimums: macOS 13 and Stream Deck 6.9. Compatibility testing is ongoing.

Open the built `.streamDeckPlugin` package in Stream Deck, drag MacMacro → Macro onto a key, and allow macOS Accessibility / Device Control and System Events automation permissions when prompted.

## Command reference

| Syntax | Action |
|---|---|
| `{{TAB}}`, `{{TAB:6}}` | Tab once or six times |
| `{{SHIFT}{TAB:3}}` | Shift-Tab three times |
| `{{CMD}{C}}`, `{{CMD+SHIFT+S}}` | Shortcuts |
| `{{ENTER}}`, `{{ESC}}`, `{{F5}}` | Special keys |
| `{{PAUSE500}}` | Wait 500 ms |
| `{{MOUSEXY:100,200}}` | Move pointer |
| `{{LBUTTON}}`, `{{RBUTTON}}`, `{{MBUTTON}}`, `{{MLEFTDBLCLICK}}` | Mouse clicks |
| `{{SCROLL:-3}}` | Scroll |
| `{{OPEN:TextEdit}}`, `{{OPEN:https://example.com}}` | Open an application or URL |
| Plain text | Type into focused application |

Repeat suffix applies to keyboard commands only, up to 500 expanded steps per macro. Fixed repeat supports 1–100 runs. Press a running macro key again to stop; releasing a held macro stops after the current command. Other modes batch up to eight keys. Default key hold is 30 ms; default delay is 50 ms (keyboard floor 20 ms). Verify critical entries before submission.

## Build

The v0.2.1 source package uses Go 1.23+ and Xcode command-line tools. Once the source tree is imported, run `bash build.sh` on macOS. The script builds Apple Silicon and Intel binaries, combines them with lipo, ad-hoc signs the executable, and packages the plugin. Parser tests use Go's standard test framework.

**Repository status:** Documentation initialized; source tree and binary release import pending. Marketplace validation and DRM testing are not yet confirmed.

## Troubleshooting

Use Save macro and check the confirmation if settings are not retained. Check Accessibility and automation permissions if input fails. Plugin log: `~/Library/Logs/MacMacro.log`. Stream Deck logs: `~/Library/Logs/ElgatoStreamDeck/`. Remove confidential information before sharing logs.

See [CHANGELOG.md](CHANGELOG.md) for changes and limitations. Report bugs and request features through [GitHub Issues](https://github.com/yourhymesness/MacMacro/issues).

## License

MIT — see [LICENSE](LICENSE).
