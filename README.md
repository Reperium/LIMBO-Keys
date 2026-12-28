# LIMBO Keys

> Watch the keys shuffle, then select the correct key. Every round carries a code you can share.

**[▶ Play it now](https://reperium.github.io/Limbo-Keys/LIMBO%20Keys.html)** · [Repository](https://github.com/Reperium/LIMBO-Keys)

8 keys start on a 2×4 array. One of them flashes green for a moment, but they all become red. The keys shuffle through the dark, and the board morphs into a spinning ring that glows one key at a time. Click the moment the previously green key lights up.

The whole game lives in a singular self-contained Hyptertext Markup Language 5 file. This includes all fonts, music, video, icons and code, without installation, network requests, or build setups. Inspired by the LIMBO level's key-hiding sequence.

---

## Features

### ♻️ Shareable, reproducible rounds

**Every round is deterministic and encodes itself into a number**.

- The **Keys' State Code** packs the round-defining sliders plus a **Code Modifier** (0–127) into one integer out of over 7.7 billion codes. Each contains a distinct choreography *and* key state per modifier.
- Two independently seeded RNG streams (movement and key state) drive the shuffle, so a code reproduces the exact same round everywhere, forever.
- The result screen shows the round's **full shareable URL** and both codes, each with its own copy button. Anyone who opens the link replays your exact round.
- **REPLAY is guarded**: edit any setting on the end screen and the button dims until the exact code + modifier are back — a replay always reproduces the round that was just played.
- In-round **REPLAY** restarts the same plan from the top at any moment, exactly as long as PAUSE is available.

### 🎛️ Settings that shape the round

| Setting | Range | Effect |
|---|---|---|
| Shuffles | 14–60 | How many moves the board runs (default 24) |
| Key Speed | 0.5×–3× | Global animation speed |
| Key Size | 50–150% | Board and ring scale |
| Key Distance | 75–125% | Ring diameter |
| Correct Key Clarity | 0–100% | Tints the correct key toward green during the shuffle (practice aid; cosmetic, not part of the code) |
| Wrong Key Clarity | 0–100% | When replaying from a WRONG screen, tints the key you picked wrong toward yellow — a gentle hint while you re-watch |
| Music / Sound Effects | 0–100% | Independent volumes with a perceptual loudness taper |

Plus three toggles:

- **User Interface** — unchecked, every piece of UI (wordmark, score, links, HUD, buttons) steps off the board for a clean, distraction-free round.
- **Background Video** — an embedded backdrop that plays during rounds.
- **Theme** — night (native) or day sky via a sun/moon capsule switch; follows your system light/dark preference until you pick one yourself.

All settings persist in `localStorage` and survive reloads.

### ⏱️ HUD & score

- The **HUD** covers the whole round: shuffle counter (`07 / 24`) with the *name of the move currently on screen*, a millisecond stopwatch, and a frame counter.
- **Victories / Quits / Failures** tallies persist across visits and stay consistent across multiple open tabs.
- The tab **favicon recolors itself** to the last round's correct key — and remembers it for your next visit.

### 📱 Installable, portable, responsive

- **PWA-ready**: a manifest is generated at load time, so the browser's own install flow ("Download Application") puts the game on a home screen as a standalone app when available.
- **Download Static File** saves a byte-faithful copy of the game itself — fetched from the host when reachable, rebuilt from a pristine DOM snapshot when opened from disk. Either way the saved file is the complete game, audio and video included.
- Everything is sized in viewport units with breakpoints for portrait and phone widths; the end screen re-seats itself around the settings panel on narrow windows. The ring even shrinks itself to stay inside small viewports.

### 🧩 Craft details

- **Pause that actually pauses** — every Web Animation on the board is frozen the instant you click (not a frame later), music and video included.
- Named shuffles — *Twin Orbits, Gearworks, Backlash, Whirlpools, Carousel, Undertow, Updraft, Cascade, Mirror Swap, X Swap, Diagonal Waltz, Counter Waltz* — each a distinct per-cell choreography.
- Keyboard support: <kbd>Space</kbd> picks the glowing key, <kbd>Enter</kbd> plays/returns, <kbd>Esc</kbd> quits or leaves the result screen.
- Springy easings everywhere: keys anticipate, overshoot and settle — the ring morph captures each key's mid-spin rotation so nothing ever snaps.
- Debug/automation hooks on `window.__limbo` for tooling and tests.

## Controls

| Input | Action |
|---|---|
| Click / tap | Pick the glowing key during the circuit; press buttons |
| <kbd>Space</kbd> | Pick the glowing key |
| <kbd>Enter</kbd> | Start a round from the menu / return from the result |
| <kbd>Esc</kbd> | Quit a round to the menu / leave the result screen |
| PAUSE / RESUME | Freeze or resume the entire round |
| REPLAY | Restart the same round (in-round or from the end screen) |
| QUIT | Abandon the round (tallied as a quit) |

## Running it

Nothing to build, nothing to install:

- **Online:** open the [hosted game](https://reperium.github.io/Limbo-Keys/LIMBO%20Keys.html).
- **Offline:** download `LIMBO Keys.html` (in-game via *Download Static File*) and open it in any modern browser — it works entirely from `file://`.

A round can also be deep-linked: the result screen's URL encodes `#seed=<code>` (and its modifier), so a shared link opens straight into that exact round's settings.

## Under the hood

- Vanilla HTML/CSS/JS in a single file — no dependencies, no framework, no build.
- Determinism from `mulberry32` seeded streams plus 32-bit avalanche mixing; the shuffle move table is part of the contract (it must stay byte-identical for old codes to replay).
- The Web Animations API drives the board; CSS custom properties keep stylesheet and script easings, timings and tokens in lockstep.
- Roboto and Roboto Mono ship embedded as base64 WOFF2 under their Google Fonts licenses, so the right letters are on screen before the first paint.
- The stylesheet renders a complete static page; the board, reveal row and copy buttons are stamped from templates at load and stay hidden without JavaScript.

---
