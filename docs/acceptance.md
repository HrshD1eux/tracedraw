# Acceptance criteria

Each criterion below describes either an active workspace test or a target
checked manually/locally as noted. Required CI gates on pull requests are
`cargo test --workspace --exclude tracedraw`, `cargo clippy --workspace
--exclude tracedraw -- -D warnings`, the sharded `tracedraw` app tests,
and `merged-work` (`.github/workflows/build.yml`, `merged-work.yml`).

## Visual and rendering checks

- Rendering and page-range behavior are tested in `crates/render/tests/`
  and `crates/render/src/lib.rs` (unit tests comparing rendered pixmaps).
- Visual screenshot capture and desktop window checks live in
  `scripts/visual/` (`window_check.sh` runs in Linux CI builds).

## Round trips

- `.tdraw`: save, load, and compare the `Document` structurally (serde
  equality) via unit tests in `crates/io`.
- `.cdr`: `crates/cdr/tests/conformance.rs` and `crates/cdr/tests/`
  round-trip synthetic fixtures across versions and verify object counts,
  bounding boxes (0.05 mm), fills, outlines, and flags.
- SVG and PDF: `crates/io/tests/` and `crates/io/src/` verify SVG/PDF
  output structurally and through round-trip import tests.

## Performance (target budgets, checked manually in release builds)

| Scenario | Budget |
|---|---|
| Open a `.tdraw` with 500 objects | under 300 ms |
| Open a `.cdr` with 500 objects | under 500 ms |
| Render a page of 1000 simple objects at 100% zoom, 1600x1000 | under 16 ms |
| Render a page of 5000 objects | under 100 ms |
| Undo or redo of any command on a 1000-object document | under 50 ms |
| Select all + move on 1000 objects (one frame) | under 16 ms |
| Export PDF of 1000 objects | under 1 s |
| Startup to first frame | under 1 s |

Frame-time and large-document benchmarks are `#[ignore]` tests run
manually in release mode (`cargo test --release -p tracedraw -- --ignored
frame_times --nocapture` in `pick_drag_tests.rs`, and `cargo test
--release -p tracedraw stress_ -- --ignored --nocapture` in
`stress_tests.rs`). CI does not enforce these timing budgets automatically.

## Robustness

- Mutation testing of every reader: `tracedraw-cli stress <file> [n]`
  feeds `n` damaged copies of a file (truncated, byte flips, cut spans,
  overwritten words) to the reader its extension selects and fails on
  any panic (`apps/tracedraw-cli/src/main.rs`).
- Opening any file yields a document, possibly empty, with a warning
  list; unit tests across `crates/cdr-format`, `crates/cdr`, and
  `crates/io` check truncated and corrupted inputs.

## Behaviour checks

- Each page in `docs/behavior/` lists checks ("given, when, then") that
  are unit tests in the owning crate. A row of `docs/features.md` moves to "works" only
  when those tests pass.
- Interaction smoke run (`scripts/visual/run.sh scripts/visual/smoke_edit.py`): draw one of every
  box tool, a freehand curve and text; select all; group, ungroup,
  combine, break apart and convert to curves; drop shadow and
  transparency drags; zoom and pan; add a page; open every panel tab.
  The process must still be running at the end with no panic in the log
  (Ctrl+Q once closed the application through egui's default quit
  shortcut; it is Convert to Curves). The same sequence runs headless in
  `ops::smoke_tests`. `scripts/visual/monkey.py` (MONKEY_SEED, MONKEY_STEPS)
  runs random clicks, drags, keys and chords; seeds 1 to 6 with 150 steps
  survive with no panic.
- Headless UI tests run the egui interface without a window
  (`egui::Context::run_ui`): `ui::dialogs::tests` draws every dialog over
  a document with a rectangle, text and a bitmap and presses Enter in
  each; `ui::menus::tests` clicks every enabled row of all twelve menus
  (submenus inlined through the `replay` hook) against a mixed document
  of rectangle, ellipse, text, bitmap and table, skipping only the rows
  that open a native file chooser, another program or close the window.
  `ui::tests` draws the whole window with every panel tab, every tool
  and each kind of selection, and drives every tool with pointer events
  (drags across the page and from an object, clicks on an object, on
  empty space and with the right button, then Esc). All must pass with
  no panic and a page left in the document.
- `.cdr` writing: a document with a rectangle (radius, dashed outline,
  name, transparency), a radial gradient ellipse, a transformed curve with
  a CMYK fill, bold text, a group, a 2 x 2 bitmap and a second page is
  written in every version from 7 to 27 and read back with every value
  within 0.05 mm (from version 15 the rectangle comes back as the curve
  it draws; tests in `crates/cdr/src/write/tests.rs`); truncated and
  bit-flipped copies of written files of versions 7, 12, 13, 15 and 21
  never panic the reader.
