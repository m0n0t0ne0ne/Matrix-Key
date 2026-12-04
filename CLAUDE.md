# Matrix Key: instructions for Claude Code

Matrix Key is an Android keyboard (an `InputMethodService` in Kotlin) built for the
owner's Nothing phone, in the Nothing dot-matrix style. It's public and MIT-licensed.
Package `com.matrixkey`; it needs Android 10+ (minSdk 29) and builds arm64 only.

For where things stand right now (version, open items, what still needs testing on
the phone), read `docs/HANDOFF.md`.

## How the owner works (follow this)
- The owner tests on their phone and sends **screen recordings**. Go through them
  frame by frame (ffmpeg contact sheets with timestamps work well) and work out the
  cause in the code before changing anything.
- Fix exactly what's reported. Don't add unrequested features or refactors.
- Ship every change as a new version (see Releasing), then summarize it in plain,
  non-technical words.
- Say clearly what has **not** been tested on a phone. Never claim it works on the
  phone until the owner confirms it.
- After a release, update the "Open items" list in `docs/HANDOFF.md`.

## Building and checking
- JDK 17, Gradle wrapper (`./gradlew`), compileSdk 35. The build downloads
  `app/src/main/assets/dict/en_50k.txt` and the Doto font; both are git-ignored.
- Check a change compiles: `./gradlew assembleDebug` (or `assembleRelease`, which
  CI runs; without the release key it is debug-signed and must never be published).
- **Installing a local build on the owner's phone:** a debug build is signed with a
  different key from the release APK, so it can't install over the official app.
  Installing it means uninstalling first, which **wipes the learned words and
  settings**. Ask before doing that. Normally the owner installs from GitHub Releases.
- CI: `.github/workflows/ci.yml` ("Build check") builds every push to `main`.

## Releasing (automatic)
1. Raise `versionCode` and `versionName` in `app/build.gradle.kts`.
2. Add `docs/release-notes/v<versionName>.md`, written for users, with
   **New / Changed / Fixed / Install** sections (copy the Install section from the
   previous notes).
3. Commit and push to `main`. `.github/workflows/release.yml` then sees that no
   release exists for that `versionName`, builds it, signs it with the key in the
   repo secrets (`KEYSTORE_BASE64`, `KEYSTORE_PASS`, alias `matrixkey`) and publishes
   the GitHub release with the APK, its SHA-256 and the certificate fingerprint
   (starts `5be0277a`, ends `c89cdf`). It takes about 3½ minutes; check it with
   `gh run list` and `gh release view v<version>`.
- Pushes that don't change the version publish nothing. Release can also be run by
  hand from Actions, or by pushing a `v*` tag.
- **Never commit, print or share the release key.** It lives only in GitHub secrets
  and the owner's own backup. `*.jks` and `*.keystore` are git-ignored.
- `main` is protected against deletion and force-push. Don't rewrite history.

## Code map (`app/src/main/java/com/matrixkey/`)
- `MatrixKeyService.kt`: the main logic.
  - Typing, suggestions, autocorrect and capitalization. Only a lone "i" always
    becomes "I" (`capitalI` for composed/swiped words, `capitalizeLoneI` for text
    already in the field). Mid-sentence "i'm", "i'll", "i'd", "i've" stay lowercase
    **by the owner's own rule**; they're capitalized only at a sentence start. A word
    swiped right after "." "?" "!" gets a capital (`sentenceEndJustBefore`).
  - Apps like Google Keep set "no suggestions": tapped letters go straight into the
    field (nothing is composed) and only swipes get suggestions. The space after a
    swiped word and the next letter go in as one batch edit, and `staleOwnUpdate`
    ignores cursor reports that lag behind the keyboard's own typing.
  - Swipe learning: the previous word is read from the field (`contextWord`).
    Swapping a swiped word from the bar unlearns the wrong guess (`unlearnWord`) and
    learns previous word → chosen word; deleting a just-swiped word with ⌫ also
    unlearns it.
  - Toolbar order: `orderTools` / `fullToolOrder` / `onToolsReordered`, saved as
    `tool_order` (`Prefs.toolOrder`). Hidden tools keep their slots.
  - Enter adds a new line in multi-line and message fields; swiping down on the
    toolbar hides the keyboard; emoji and GIF panels are about 1.4× the key height,
    capped at half the screen.
  - Scanned-text insert: a delayed insert, checked and retried, with an
    "Insert scanned text" chip as the fallback.
- `engine/WordEngine.kt`: dictionary, predictions and the swipe decoder
  (`decodeGlide`): shape matching (DTW), turn/pause anchors, double-letter loops,
  context and learning. Since 1.9 the shape weights are 1.25× the 1.8 tuning, and
  learned word counts only give a capped boost (`glideFreq`). Context comes from
  learned word pairs (looked up in lowercase), the built-in `CONTEXT_NEXT` table,
  and a penalty for "you're"/"I'm"-type words after "be", "to", "the" and similar.
- `engine/EmojiData.kt`: emoji search (names, ~170 aliases, groups).
- `keyboard/`: `KeyboardView` (keys, swipe input), `TopBarView` (toolbar and
  suggestions; long-press a tool ~450 ms, drag, release to reorder), `Feedback`
  (vibration), `Icons`.
- `panels/`: emoji (skin-tone popup on long press, remembered), GIF, clipboard, AI.
- `ScanActivity.kt` + `TextSelectView.kt`: Scan text with on-device ML Kit; tap or
  drag to select words, Select all / Clear / Multi-select, zoom up to 6×.
- `VoiceInput.kt`: voice typing through the phone's own `SpeechRecognizer`
  (on-device when available).
- `Prefs.kt`, `settings/`: preferences, settings screens, About page.

## Tools
- `tools/glide-sim/`: Python models of the swipe decoder. Change decoder weights
  here first and measure, then copy them into `WordEngine.kt`. Needs `en_50k.txt`
  next to the scripts (from FrequencyWords, or the copy the app build downloads).
  `feats_rec.py` simulates swipes of words from the owner's recordings, `exp.py`
  models a heavy user's learned counts, and `tune6.py` tunes. See its README.
- `tools/readme-images/`: renders the README screenshots in `docs/images`.

## Privacy stance (keep it this way)
- Permissions are only INTERNET (GIF search and AI writing, both opt-in), VIBRATE
  and RECORD_AUDIO (voice). Don't add permissions, analytics or background services
  without asking.
- No cloud backup and no device-transfer copies of user data. ML Kit's telemetry is
  disclosed in `SECURITY.md`.
- The keyboard does no work while hidden (no foreground service, jobs, alarms or
  wake locks). Keep it that way.

## Commits
Commit straight to `main` with a message that starts with the version, e.g.
`1.9: Swipes follow the path more; drag to reorder toolbar buttons`.
