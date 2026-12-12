# Changelog

## 2026-12-11

- The `xtop-layout` crate remains legacy, unpublished and not a public Rust
  API. Kernel `xtop-cli 0.1.2` internalizes the layout model/loader and
  embeds only the native `Base` layout; user layouts are JSONC assets.

## [0.1.1] - 2026-11-21

- Kept only the primary Dashboard layout embedded in the crate.
- Moved the other mode layouts, Detail presets and community layouts to the
  official catalog.
- Added the Process Tree opt-in layout and documented the tree widget option.
- Updated licensing under GPL-3.0-or-later and refreshed the docs and tests.
