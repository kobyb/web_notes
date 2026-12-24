# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Web Notes: a single-page sheet-music editor (note entry, engraving, playback, print, MusicXML export, share links). The whole app is `index.html` — inline CSS, markup and one `<script>`. No build step, no package manager, no server. The only dependency is VexFlow 4.2.5, loaded from a CDN.

Keep it that way: no bundler, no framework, no extra files unless asked. Deliberate shortcuts are marked with `// ponytail:` comments that name the ceiling and the upgrade path; keep that convention when adding one.

## Commands

- Run: open `index.html` in a browser (or `python3 -m http.server` and visit `localhost:8000`; the clipboard-based share button needs a secure context, which `localhost` is and `file://` may not be).
- Test: there is no test runner. A self-check block of `console.assert` calls at the bottom of the script runs on every page load and covers pitch maths, bar splitting, pickups, repeat/coda play order, transposition and timing. After changing that logic, reload and check the browser console for assertion failures; extend that block instead of adding a test framework.
- Deploy: GitHub Pages serves the repository root at `notes.gnupad.com` (`CNAME`). Merging to `main` is the deploy, and every file in the root is publicly served.

## Architecture

### Data model

- `sheets` is the list of documents, `active` the open index, `doc = sheets[active]`. A doc is `{ title, composer, tempo, clef, key, time, pickup, notes }` (see `blank()`).
- `doc.notes` is a flat array with no bar structure. A note (`mkNote`) carries one pitch `{ step, alter }` plus `chord` (extra pitches), `dur`/`dot`/`trip`, `rest`, `tie`, `slur`, the per-note fields `lyric`/`sym`/`dyn`/`art`, and the bar marks.
- Pitch: `step = octave * 7 + letter index (C = 0)`, valid range 14–49; `alter` is the sounding accidental (-1/0/1), not the printed one. Key-signature handling goes through `keyAlter`.
- Durations are measured in 96ths of a whole note (`UNITS`, quarter = 24) so triplets stay integers. `doc.pickup` is in the same units.
- Bar marks (`BAR_MARKS`: `rs`, `re`, `volta`, `sign`, `jump`) are stored on a note, not on a bar, and apply to whichever bar that note lands in. Editing code that removes or pastes notes must carry them over (see `cut` inside `act`).

### Derived state: bars are computed, never stored

`measures(notes, time, pickup)` lays the flat note list into bars of pieces `{ i, dur, dot, trip, first, cont }`. A note crossing a barline becomes several tied pieces; `first` marks the piece that owns the note's lyric and marks, `cont` means tied to the next piece. `render()` runs this on every edit and fills the module-level `bars`, `pos` and `hits` that everything else reads: cursor drawing and click hit-testing, playback (`playOrder` → `playNotes` → `play`) and `toXML()`. Anything that reads `bars` is only valid after a `render()`.

`playOrder(bars)` resolves repeats, voltas and D.C./D.S./coda jumps into a list of bar indices; `playNotes` re-joins split pieces across consecutive bars for sustain.

### Edit flow

All editing funnels through `act(k)`, where `k` is a key name or command string. The `keydown` listener maps keys to `k`; toolbar and touch-keypad buttons call the same thing through a single delegated click handler on `data-k` attributes. Add a command by adding a branch to `act` and, if wanted, a `data-k` button; do not add per-button listeners.

After mutating `doc`, call `commit()`: it pushes the previous JSON snapshot to `hist` (undo), writes localStorage via `store()`, and re-renders. Undo history is per sheet visit; `openSheet` clears it.

Header fields (`FIELDS`) and per-note fields (`NOTE_FIELDS`) are wired generically by element id equal to the property name.

### Persistence and the trust boundary

`readSheets(text)` is the single sanitiser for all untrusted input: localStorage (`STORE = 'web_notes'`), loaded JSON files, and share links. It rebuilds each sheet field by field and drops anything the renderer cannot draw. A new doc or note field must be added there (and to `blank()`/`mkNote`), or it will be silently discarded on reload.

Share links carry the whole sheet in the URL fragment: `#s=z<base64url deflate-raw JSON>` or `#s=j<base64url JSON>` as the fallback. `openShared` imports the sheet as a new one, strips the hash so a reload does not re-import, and caps the inflated size.

### Layout and print

`W` is the layout width: `PAGE` (1000) on desktop and paper, narrower on phones via `fitWidth()`. `beforeprint` forces `PAGE`, and `afterprint` restores it. "Print all" renders every sheet into `#printall` under a `body.all` class and is undone by `endPrintAll()`.

## Conventions

- Commits: Conventional Commits with gitmoji, e.g. `feat: ✨ share a sheet by link`.
- Changes land through a feature branch and a pull request, never a direct push to `main`.
