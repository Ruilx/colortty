# Changelog

## 0.1.1 — 2025-12-24
### Fixed
- Black color handling: setting black (order 0) was incorrectly rejected by the 0–7 color check and produced "Not a valid color type". Foreground and background black (including lighter variants) now work correctly.
- Empty output: when no color or style was set, output contained an empty escape sequence. It now returns an empty string with no escape codes.

## 0.1.0 — Initial release
- Initial features: foreground/background colors, lighter variants, 256-color index, RGB truecolor, and text attributes.
