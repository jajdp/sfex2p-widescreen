# Changelog

All notable changes to this mod. Dates are `YYYY-MM-DD`.

## [1.0.6] — 2027-01-02

Only the documentation changes. Coming from 1.0.5, there is nothing to do.

### Added

- **Where to tell us that something fails.** The README has a section for it, **Something fails?**, with the link to the form and what to
  send with it. The form asks for what it takes to find a fault: the version, where it happens, how to repeat it and one proof.

## [1.0.5] — 2026-12-27

### Changed

- **It has now been played on an Xbox Series S, and it runs well.** The README used to say that console
  had never been tried, because it had not. Played with a controller in December 2026, through the UWP
  port of this game and with the same files as on the Series X. Nothing was measured there, and the mod
  is the same as in 1.0.4.
- The download carries the table of credits that the front page already had.

## [1.0.4] — 2026-10-20

### Changed

- **The README now says which console this was tested on, and which one it was not.** This mod was
  played on Windows and on an **Xbox Series X** in Developer Mode, through the UWP port of this game; a
  **Series S has never been tried**, so nothing here says anything about one. The wording used to say
  "Xbox Series", which reads as if it covered both, and it does not.

## [1.0.3] — 2026-10-13

### Added

- **Every command block now says where to type it.** The guides were written as if the reader
  already knew to open a terminal, which folder to be in, and that a block starting with `$` is
  PowerShell. None of that is obvious if this is not your trade. Each block now names its terminal
  and the folder it runs from, and blocks that are *output* rather than commands are marked as
  such, so there is no guessing about what you are supposed to type.
- **It is spelled out that administrator is not needed.** Nothing here asks for an elevated
  window: the installer writes into your own copy of the game project, and the build that follows
  is an ordinary one.

## [1.0.2] — 2026-10-13

### Added

- **`docs/HOW-IT-WORKS.es.md`.** The README, the NOTICE and the install guide were already
  bilingual; the document that explains how the mod actually works — the disassembled backdrop
  loop, the 22 patched instruction words and the orphan link — was English-only. The Spanish
  README and NOTICE now link to the Spanish one.

## [1.0.1] — 2026-10-10

A code-review pass over the three repositories of this project. The plugin's behaviour is
unchanged.

### Fixed

- `tools/apply_widescreen.py` detected its own CMake block by a sentence of prose that the block
  itself writes. Editing that comment would have silently broken idempotence, appending the block
  again on every run. It now keys on a dedicated constant.
- The installer promised atomic writes, but the two file copies used `shutil.copyfile`, which is
  not atomic. Every write now goes through a temporary file and a single replace.

### Changed

- `LICENSE` now carries the **canonical** PolyForm Noncommercial 1.0.0 text from
  polyformproject.org, which is what the `PolyForm-Noncommercial-1.0.0` identifier names; the copy
  shipped before was an abridged variant missing the sections that let a recipient share and build
  on this.
- The plugin reads better: a dead `#define` the compiler flagged as unused, a redundant guard the
  loop below already performed, and Spanish identifiers in otherwise English code are gone, along
  with the debugging chronicle in the VBlank comment — the mechanism and the trap it warns about
  stay, the measurements of one particular demo match moved out. It still compiles with
  `-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wunused-macros` without a single warning.
- The installer no longer recognises a marker from before the public release, which only the
  author's own tree could have carried.
- One shared `.gitignore` across the three repositories, with the strictest protection of the
  three: this one was missing `*.BIN` and `SCPH*`, the BIOS.

## [1.0.0] — 2026-10-08

First public release. Developed and tested on Windows and on an Xbox Series X in Developer
Mode (60 FPS, complete backdrop, no seams).

### Added

- Native-wide 16:9 for the fights, requested by a game-owned trusted plugin before renderer
  start; 2D screens stay 4:3 with side bars.
- Real backdrop in the revealed margins: the game's own tile loop is widened from 17 to 23
  columns, with its packet buffers relocated to the GPU-DMA mod aperture. 22 instruction
  words are patched, each verified against its original value first.
- A launcher toggle (**Mods → Visual → Widescreen (16:9)**), on by default, with shared save
  compatibility.
- `tools/apply_widescreen.py`: idempotent, atomic installer for a game project, with
  `--dry-run`.

### Fixed

- **The backdrop drawn only half way** in the first attract-mode match after boot, which then
  flickered. The game's ordering-table bookkeeping forgets a link when a frame draws no
  backdrop, leaving a stale jump in the middle of the longer chain. The plugin now repairs,
  once per VBlank, only the links before the packet the game's own table points at — relinking
  the whole buffer leaves the game with the stage and nothing else. See
  [docs/HOW-IT-WORKS.md](docs/HOW-IT-WORKS.md) §5.
- Vertical seams in the margins caused by combining the widened loop with the framework's
  `nw_phase_backdrop` stretch. The installer now sets that option to `false`.

### Documentation, same day

Verified from scratch: the game cloned fresh from its own repository, the installer applied to
that untouched tree (exactly the five promised changes, nothing else), the game rebuilt, and the
feature confirmed active at boot — `mod selected fixed display aspect 16:9`. The install guide
now also says where the game project comes from and that it needs a retail SCPH-1001 BIOS.

Published as a release: `sfex2p.widescreen-1.0.0.zip`, a source kit with the plugin, the
installer and the package. There is no binary to ship — the plugin is compiled into the game
executable, which this project does not distribute.

### Installer, same day

`tools/apply_widescreen.py` no longer carries any lines copied out of the game project's own
`CMakeLists.txt`. It used to locate its two insertion points by matching those lines
literally; it now anchors on the framework's parameter name (`CODEGEN_SETUP_SOURCES`) for the
plugin entry, and simply appends the staging block at the end of the file — which is also
where it belongs, since `POST_BUILD` commands run in declaration order and the framework's own
staging clears `mods/packages` first. The result written into a game project is unchanged, and
the release archive was replaced with this version.
