# Hand-off: current state

Moved from a Claude cloud session to local Claude Code on Dec 4, 2026. The standing
instructions are in `CLAUDE.md`; this file is the snapshot of where things stand.
Update it after each release.

## Version
- Current version: **1.9** (versionCode 53), released Nov 25, 2026 as
  [v1.9](https://github.com/m0n0t0ne0ne/Matrix-Key/releases/tag/v1.9). It was
  published automatically, which confirms the auto-release workflow works.
- Release notes for every version are in `docs/release-notes/`.

## Recent history
- **1.8**: Multi-select in Scan text.
- **1.8.1**: a lone "i" becomes "I" in apps that take letters straight in (Google
  Keep); swipes use the word you just tapped as context; fixing a swiped word
  teaches the right word pair; more built-in word pairs.
- **1.8.2**: the first letter tapped after a swipe no longer gets cut off the word
  (Keep sent late cursor reports), so "i" after a swiped word becomes "I".
- Auto-release: the Release workflow now publishes whenever a push to `main`
  raises `versionName`.
- **1.9**: swipes trust the path more than habit (shape weights ×1.25, capped
  boost for often-used words, smaller boost for words picked to fix a swipe);
  deleting a just-swiped word with ⌫ unlearns it; a swiped word right after a
  period gets a capital; toolbar buttons can be reordered by long-press and drag.

## Confirmed working on the phone
- 1.8 Multi-select in Scan text; the taller emoji and GIF panels (1.7); automatic
  scanned-text insert in Messages and WhatsApp (confirmed Oct 30).
- The 1.8.2 fixes ("I" after swiped and tapped words; whole words after a swipe),
  seen in the Nov 24 recordings.

## Open items: released in 1.9, not yet confirmed on the phone
- Toolbar reordering by long-press and drag, remembered after the keyboard closes.
- Swipes picking the traced word over common words, e.g. three/the,
  showing/something, finger/fine, code/did, our/out, none/now, pace/peace,
  parent/patent, gender/green.
- A capital after a period when swiping straight after it ("up. Instead").
- Deleting a just-swiped word not teaching it.

## Notes
- Learned word counts from before 1.9 are kept, but now only add a capped boost.
- The simulator estimated a heavy user's swipe accuracy on the recorded words at
  about 84%, up from about 80%. Real-phone results may differ.
- Background use: the owner has the app's "Allow background usage" off, and GIFs
  still load while the keyboard is open. That's fine; if the keyboard is ever slow
  to appear, turning it back on is the fix.
- The owner's Claude Project "Matrix Key" also has a copy of the project brief
  (`Matrix-Key-project-brief.md`); this file and `CLAUDE.md` replace it for Claude Code.
