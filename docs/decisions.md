# Design decisions

> Status: **historical**. The current kernel internalizes the layout model,
> JSONC loader and modes in `xtop/src/core/layout` and does not link
> `xtop-layout`; user layouts are plain JSONC files. The crate documented here
> is kept as the source of the format and is not published or a public Rust
> API. The decisions below are retained for context.

Short log of the decisions that shape this crate and the layout file
format. Grounded in this repo's code and in the kernel sources referenced
below.

## D-1 — Layouts live in a standalone, UI-free crate (DR-3)

**Decision (ROADMAP DR-3), historical.** The layout model, loader and modes
were originally defined only in `xtop-layout`; the crate has no ratatui
dependency and no dependency on any `xtop-*` contract crate: it is pure data
+ serde (`src/lib.rs` module docs). The current kernel internalizes the
model, loader and modes in `core/layout`, embeds only the native `Base`
layout and installs the JSONC files as catalog assets; it no longer links
`xtop-layout`.

**Why.** The kernel stays a thin host; layout authoring, defaults and the
degradation rules are testable without a terminal or the widget pack
ecosystem; the layout format is a stable interchange surface between repos
that never needs the widget registry at compile time. Consequences accepted:

- The format schema is implicit in the serde model + manual visitor of
  `src/model.rs` — documented formally in `docs/layout-schema.md` instead of
  a generated `.schema.json` (nothing consumes a JSON Schema file today).
- Widget ids are opaque strings (next entry), and nothing in this repo can
  verify them against the widgets or plugins repos.
- Historically only the base Dashboard was embedded in this crate. The
  current kernel embeds only the native `Base` layout; downloaded and user
  layouts are resolved by display name through the internal merge. The kernel
  no longer depends on a fixed seven-slot default order. `mode_from_layout_index`
  remains as a legacy helper for mode-ordered lists (see
  `docs/authoring.md`).

## D-2 — Widget ids are unvalidated strings; resolution is runtime

**Decision.** Layout files name widgets as plain strings (`LayoutNode::Widget
{ name }` in `src/model.rs`). The format does not carry an allowlist: it has
no dependency on the widgets/plugins repos, so it cannot know which ids are
valid for a given kernel build (which runtime widget addons or plugins are
installed).

**Consequence, as implemented in the current kernel.** Widget ids resolve at
render time against, in order: plugin/runtime widget addons (for example a
plugin named `samurai`), then the internal pack table (only the native
`base` renderer) (`xtop/src/tui/layout/engine.rs`, `render_named`). If
nothing matches, the id **renders nothing** — the layout
area is left blank; the kernel reports unknown names once per process on
stderr (`warn_unknown_widgets`, `engine.rs`) and the full-screen path shows
`No widget registered for '<name>'` (`xtop/src/tui/screen.rs`). This repo's
own reporting is limited to skipping structurally invalid *files* on stderr
(the historical crate's loader); a file with a valid shape but an unknown
widget id parses fine.

**Why it stays this way.** Compile-time validation would couple this repo to
the widget registry and to every feature flag combination of the kernel;
runtime resolution keeps layouts portable across kernel builds. The
structural safety net that *does* exist is `xtop layout check` (kernel
`commands/layout.rs`), which validates files with the kernel's internal
parser in `xtop/src/core/layout`.

## D-3 — Name-based merging, slot-preserving

**Decision.** Merging is by the layout `"name"` field with exact,
case-sensitive equality (`merge_layouts` in `src/loader.rs`): a user file
replacing a default keeps the default's palette slot; new names are
appended after the defaults. `mode_from_layout_index` keeps its legacy slot
mapping for consumers that still treat a list as mode-ordered, but the kernel
now resolves layouts by name (`config.layout_name`). The current kernel
embeds only the native `Base` layout; every other layout (including Dashboard
and the `detail_*` presets) is an external catalog asset or a user file.

**Why.** Palette order and mode ↔ layout coupling must stay stable while
users freely customize; see `docs/authoring.md` §6 for the contract this
imposes on contributors (unique names, defaults order never renumbered).

## Status

- Source crate: `xtop-layout` v0.1.1, `rust-version = "1.87"`, edition 2021,
  GPL-3.0-or-later, no third-party deps beyond serde/serde_json. It is kept
  for reference and is not published; the kernel internalizes the same model,
  loader and modes.
- Decisions D-1..D-3 recorded 2026-09-04 as part of milestone M6
  (documentation of the implicit schema).
