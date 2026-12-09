# Changelog

All notable changes to this project will be documented in this file.

## [1.7.1] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.7.0] - 2026-12-09

### Added
- "Zoom in on the board" in the menu when the grid's cells are under 7 mm,
  which happens with the largest grids in landscape (10×10: 6.3 mm): a part of
  the board drawn bigger (cells about 9 mm), moved by dragging (game-common's
  `board_zoom.lua`). Smaller grids, and the board with the zoom off, draw
  exactly as before. The row clues (left) and the column clues (bottom) stay
  in view, and Hint moves the view onto its cell.

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.
- Thick grid lines from the shared Display setting (title-bar menu →
  Display) now reach the grid, its border and the fleet's outlines. Thin
  grid lines draw exactly as before.

### Fixed
- Taps, holds, Undo, Check, Reveal and the fleet repainted the board widget
  alone instead of the screen (a board is not a window, so only the status
  line update made them show); `test_refresh_spec.lua`
  checks it.

## [1.6.9] - 2026-12-09

### Changed
- Picks up game-common 1.24.0: a shared Display setting in the menu (larger
  text, thicker grid lines, landscape controls on the left; one choice for
  every game), and the Records screen and Daily Challenge solves where the
  game reports them.

## [1.6.8] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.6.7] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.6.6] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.6.5] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [1.6.4] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.6.3] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.6.2] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.6.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.6.0] - 2026-11-05

### Added
- The fleet is now shown on the game screen, as a row of ship glyphs above
  the status line (two rows in the narrow landscape panel). A ship you have
  finished, closed off by water or the edge on every open side, turns grey
  and is struck through, so Medium and Hard's fleet counting no longer
  means reopening the rules.

## [1.5.0] - 2026-11-05

### Fixed
- Every puzzle now has exactly one solution and can be solved by logic
  alone, with no guessing. Cells used to be revealed at random, and most
  grids (all of them on 10×10 Hard) had several solutions; a built-in
  logic solver now checks each puzzle and reveals cells where it gets
  stuck until it can finish the grid.
- Any grid that keeps every rule (row and column counts, the standard
  fleet, ships straight and never touching) now counts as solved, not only
  the stored solution, so a game saved by an older version can still be
  won the other way.

### Changed
- The three levels now differ in the reasoning they need, not just in how
  many cells are revealed: Easy needs only the row/column counts and the
  water around ships, Medium also counting the ships already found, Hard
  also working out where the remaining ships can still fit (with fewer
  reveals).
- The rules now list the fleet (1 battleship, 2 cruisers, 3 destroyers,
  4 submarines).
- A progress bar shows if building a puzzle takes a moment.

## [1.4.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.4.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.4.0] - 2026-11-04

### Changed
- Opening the game no longer builds a puzzle it then throws away (it was
  generated even when a saved game was about to be restored).

## [1.3.3] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.3.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.3.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.3.0] - 2026-10-30

### Changed
- Redesigned play screen: the grid and its clues fill the room the controls
  leave, with a full-width Undo/Check/Hint/Reveal bar.
- The status line reads "8×8 · Medium · Ships: 5/20" and wraps in landscape.
  The "Tap=cycle Hold=water" gesture help moved to the rules, which now
  describe the cycle correctly (ship, water, empty).
- Title-bar menu: "Size: 8×8" and "Difficulty: Medium" instead of the bare
  values.
- Once the fleet is found (or revealed), the action bar shows "New game" in
  place of its buttons.

### Fixed
- Clue numbers overflowed their band on high-DPI screens (their size was
  scaled by DPI twice); they are now fitted to it.
- The grid was drawn one clue row too low, leaving an empty band above it and
  pushing the column clues past the bottom of the board.
- An applied Hint no longer wipes the saved game (game-common saved it as
  nil). When a hint fills the last cell, the status now shows the win message.

## [1.2.2] - 2026-10-07

### Fixed
- The Tools menu entry is translated again. `main.lua` took `_` from
  KOReader's `gettext`, which knows nothing of this plugin's strings, so the
  menu label stayed English while the game's own screen, which goes through
  `i18n`, was translated. `_` now comes from `i18n` here too.


## [1.2.1] - 2026-10-01

### Fixed
- Picks up game-common v1.5.0. Play statistics were recorded under a key no
  tool could match: `ReaderUI`/`FileManager:registerModule()` rewrite a plugin
  instance's `name` to `reader<id>` / `filemanager<id>` right after it is
  built, so this game's sessions were split across two rows and neither
  carried its plugin id. Rows written under the old keys are merged back on
  first read. The same release brings the `stopPlugin()` /
  `deletePluginSettings()` hooks KOReader 2026.07 calls when a plugin is
  deleted from the device (PR #15240).

  No change to this plugin's own code -- it inherits all of it from the
  shared library.

## [1.2.0] - 2026-09-30

### Added
- **Hint** button. Two taps, not one: the first says which cell is about to
  give, the second acts on it -- a player who is told where to look usually
  finds the rest themselves, and only pays for the full reveal if they want
  it. A cell that contradicts the solution is always reported before a fresh
  one is revealed, and on a mistake the hint empties the cell rather than
  solving it.
