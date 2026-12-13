<div align="center">

<img src="favicon.png" alt="" width="84">

# Realistic Vinyl Player

**A turntable in one HTML file. It plays your own audio files and tries to look, move and sound like a real deck.**

[Run it](#run-it) · [What is realistic](#what-is-realistic) · [Controls](#controls) · [Limits](#limits)

<img src="https://img.shields.io/badge/licence-MIT-blue" alt="Licence: MIT">
<img src="https://img.shields.io/badge/one-HTML%20file-e34c26" alt="One HTML file">
<img src="https://img.shields.io/badge/install-nothing-brightgreen" alt="Nothing to install">
<img src="https://img.shields.io/badge/network%20requests-none-brightgreen" alt="No network requests">

<img src="docs/demo.webp" alt="In focus mode, pressing play: the platter spins up, the tonearm lowers onto the lead-in groove and the progress bar starts moving" width="520">

</div>

The platter spins up and coasts down, the tonearm tracks across the whole record, and the pitch follows the platter speed. The "try it" link loads three short demo tracks.

Remake of [Gitguy268/Vinyl-Player](https://github.com/Gitguy268/Vinyl-Player). Same layout, controls, themes and saved data; new materials, physics and audio engine.

<div align="center">
<img src="screenshots/minimal-dark.png" alt="The whole page in the Minimal theme: deck, tracklist, transport and sound controls" width="640">
</div>

| Wood | Clear |
|---|---|
| ![Wood theme](screenshots/wood.png) | ![Clear theme](screenshots/clear.png) |

<!-- live-links -->
**Live:** [gitguy268.github.io/realistic-vinyl-player](https://gitguy268.github.io/realistic-vinyl-player/) · [realistic-vinyl-player.vercel.app](https://realistic-vinyl-player.vercel.app)
<!-- /live-links -->

<!-- run-steps:start -->
## Run it locally, step by step

1. **Get the code:**

   ```sh
   git clone https://github.com/Gitguy268/realistic-vinyl-player.git
   cd realistic-vinyl-player
   ```

2. **Open `index.html`** by double-clicking it. There is nothing to install or build.

3. **Optional: try it without music** by adding `?demo` to the address. It loads three short synthesized tracks.
<!-- run-steps:end -->

## Run it

Open `index.html` in a browser. That is all: no build step, nothing to install, no network requests. It works offline and from `file://`.

Add `?demo` to the URL to load three short synthesized tracks, so you can try it without any files. Demo tracks are kept in memory and never touch your saved library.

Add `?shelf` and the page waits for one album from [Vinyl Shelf](https://github.com/Gitguy268/vinyl-shelf), a 3D record shelf over your music folder. That album plays beside your saved library and never enters it: shelf mode does not open the database, save the queue or load the demo.

To preview it the way the website serves it, run this in the repository folder and open <http://localhost:8000/>:

```
python3 -m http.server 8000
```

## What is realistic

**Motion**

- Platter speed is exact: 33⅓ rpm is 200°/s, 45 is 270°/s, 78 is 468°/s. The motor takes about 1.4 s to reach speed and the platter coasts for about 3 s.
- The tonearm is a pivoted arm. Its angle comes from the pivot geometry (law of cosines), so the stylus traces the arc a real arm would.
- The record holds the whole playlist. Tracks are groove bands sized by their duration, with gaps between them, a lead-in at the edge and a run-out with a locked groove near the label.
- Play starts the motor and lowers the stylus with a damped cue and a small landing bounce. Pause lifts it. Track changes lift, swing and lower in under a second.
- Drag the tonearm and drop it on a groove to play from there. Drop it on a gap for the next track's start, or off the record to park it.
- Put a hand on the record to scrub. On release it slips against the mat and catches the platter in about a quarter of a second.
- At the end of the record the stylus runs into the locked groove, thumps once per turn, then the arm returns.
- Optional: record sides. The playlist is cut into sides of about 22 minutes, only the side that is up is on the record, and you flip it to continue.
- Optional: record size follows speed. A 12-inch LP at 33⅓, a 7-inch single on an adapter at 45, a 10-inch shellac at 78.

**Sound**

- Pitch follows platter speed everywhere: spin-up, spin-down, the 45 and 78 settings, the ±8% pitch fader, and wow and flutter.
- Scratch mode plays the real track under your hand, forwards and backwards.
- After the EQ the signal gets what a cut record gives it: mono bass below 120 Hz, −25 dB channel crosstalk, a high-frequency roll-off (lower at 78 and towards the inner grooves) and a little soft saturation.
- Surface noise is generated, not looped: hiss, randomly timed crackle, rare pops and faint motor rumble. Each record has its own scratches, which tick once per turn at the place where they are drawn.
- Cue lever, arm, needle drop, motor, speed switch and record placement all have synthesized sounds.

**Look**

- Machined platter with strobe marks that stand still at the right speed and drift when the pitch is off.
- Record face drawn once per change: rim, lead-in, grooves shaded by each track's loudness, track gaps, run-out and locked groove.
- Two highlights stay fixed in the room while the record turns under them.
- Plinth per theme: matte (Minimal), walnut veneer (Wood), glass with a translucent record (Clear). All textures are generated; there are no image files.

## Controls

| Control | What it does |
|---|---|
| ⏻ | Motor on or off. With the stylus down, the music winds up or down with the platter. |
| ⏮ ▶ ⏭ | Previous, play or pause, next |
| 🔀 🔁 | Shuffle; repeat off, one, all |
| 33⅓ / 45 / 78 | Platter speed |
| Theme, ☀ | Minimal, Wood or Clear; light or dark |
| Accent, BG, Panel, Text | Custom colours (these override the light/dark toggle) |
| Vol, Bass, Mid, Treble | Volume and three-band EQ |
| Scratch | Hear the record while you turn it by hand |
| Effects | Mechanical sounds on or off |
| Vinyl noise | Level of everything the record surface adds |
| Pitch | ±8%. Double-click to reset. |
| Condition | Mint, Good, Worn or Beat-up: hiss, crackle, scratches, dust and treble loss |
| Cue lever, tonearm click | Lift or lower the stylus; the motor keeps running |
| Record Info | Tags for the current track and editable liner notes |
| Deck settings | Imperfection (wow, flutter, wobble), keep the platter spinning when paused, auto-return, record sides, record size follows speed, keep playing with the screen locked, and the graphic EQ |
| Graphic EQ | Winamp's ten bands and preamp after the tone controls, its 17 presets and loading of Winamp `.eqf` preset files. Off by default; a trim ahead of it takes back any boost so it does not clip. Its settings and imported presets are shared with the other players in this family when they are served from the same address, or opened as local files in the same browser. |
| Side A ⇄ | Flip the record. Shown beside the tracklist heading when "Record sides" is on and the playlist needs more than one side. Choosing a track on another side flips it for you. |
| Focus | Larger deck with a floating control bar |
| ♫ Visualizer | A visualizer on the record label while a record plays, in place of the cover. Each press steps on: off, MilkDrop, spectrum bars, lines (a ridgeline), oscilloscope, spectrogram, radial spectrum. It stays upright as the record turns. |
| 🗂 Desktop | The library as a desktop: artists and albums open as folders in movable windows. Double-click a track, or drag it onto the Turntable icon, to play it. Esc closes the front window, then the desktop. |
| Media keys | Play, pause, previous, next and seek from the keyboard's media keys or a headset |

Drag audio files or a cover image onto the page to add them.

### Keyboard

| Key | Action |
|---|---|
| Space | Play or pause |
| ← / → | Back or forward 5 s. ← near the start of a track goes to the previous track. |
| ↑ / ↓ | Volume |
| S | Shuffle |
| R | Repeat |
| F | Focus mode |
| Esc | Leave focus mode |

## Privacy

Everything stays on your device. Audio files, cover art and notes are stored in your browser's IndexedDB (`vinyl-db`); settings are in `localStorage`. The page makes no network requests.

Your library and settings from the original Vinyl-Player carry over when this page is served from the same address as the original was. New settings are stored under a separate key (`vinyl-deck`), so the original keeps working beside it. The two share the saved library: when this page reads tags the original could not, a track that had none may get its tag title as its name, and the original then shows that name too.

## Limits

- Tracks longer than 20 minutes, and files the browser cannot decode into memory, play through the plain media element. They still follow platter speed and pitch, but they scrub silently, cannot play backwards and do not get wow and flutter. In Safari that path cannot glide: the music starts once the platter is at speed and stops when the motor is switched off.
- A decoded track is held as 16-bit samples: about 0.18 MB of memory per second of stereo audio, and twice that for a moment while it is being decoded. Only the current track and the next one are held.
- Above 33⅓ rpm the sped-up audio is smoothed by a simple averaging filter. Measured: a 20 kHz tone played at 78 folds back 30 dB quieter than without it, and at 45 it costs 0.7 dB at 13.5 kHz (both measured in Chromium).
- Tags and cover art are read from MP3 (ID3 v1, v2.3, v2.4), FLAC, M4A/MP4, Ogg Vorbis, Opus and WAV files. Other formats play, without tags. A track saved before its format was supported is read once more the next time the page opens.
- MilkDrop needs WebGL 2; without it the Visualizer button offers the bars alone. Both stay off under `prefers-reduced-motion`. Butterchurn's code is about 60% of the file.
- The flip is drawn flat (the record turns edge-on and back), without perspective.
- On touch devices the sound is sent through a media element, so that a locked phone keeps playing and shows lock-screen controls. This has not been confirmed on a real phone yet. The detour adds a little output delay (not measured), which you may notice when scratching; "Keep playing with the screen locked" in Deck settings turns it off, or on for a desktop.

## Development

There is nothing to build to run it. Two URL switches help with testing:

- `?selftest` checks the arm geometry, the track-to-groove mapping, the side packing and the tag parsers, and logs `selftest ok`.
- `?debug` exposes the deck state as `window.__deck`.
- `?shelf` takes one album over the [vinyl-shelf/1 protocol](https://github.com/Gitguy268/vinyl-shelf/blob/main/docs/PROTOCOL.md) (`postMessage` from the parent frame or opener).

The checks in `test/` drive the page in Chromium, Firefox and WebKit with Playwright. Playwright is a development dependency of the tests only.

```
cd test
npm ci && npx playwright install
npm run lint          # syntax, no outside resources, no debug leftovers, links
npm run build         # assembles the published site in _site/
npm test              # behaviour, in all three browsers
npm run test:audio    # pitch, glide, aliasing and click measurements (prints a report)
ORIGINAL=/path/to/Vinyl-Player/index.html npm run parity   # layout against the original
```

Versions are pinned: Playwright in `test/package.json`, Node and the GitHub Actions in `.github/workflows/`.

All tunable physical constants (record dimensions, spin-up and coast times, wow and flutter amounts, noise levels, arm timings) are in one block at the top of the script in `index.html`.

## Deploy

The site is static. Every push to `main` runs `.github/workflows/pages.yml`, which copies `index.html`, `llms.txt`, `sitemap.xml` and `screenshots/` into `_site/` and publishes that folder to GitHub Pages. To set it up on a fork: Settings → Pages → Source: GitHub Actions, and keep "Enforce HTTPS" on.

For a custom domain, add a `CNAME` file with the domain to the published folder (copy it in the `build` script in `test/package.json`) and set the domain under Settings → Pages.

## Contributing

Bug reports, ideas and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first; it covers how to run the checks and the few rules that keep the player a single offline file. Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md). Report security problems privately, as described in [SECURITY.md](SECURITY.md).

## Changes

See [CHANGELOG.md](CHANGELOG.md).

## Licence and attributions

Code: [MIT](LICENSE).

- The MilkDrop visualizer is [butterchurn](https://github.com/jberg/butterchurn) 2.6.7 with the "minimal" pack of [butterchurn-presets](https://github.com/jberg/butterchurn-presets) 2.4.7, copyright 2013-2018 Jordan Berg, embedded unmodified in `index.html` under the MIT licence. The licence text is in the file, above that code. The presets are community MilkDrop presets converted for butterchurn; each is named after its authors.
- The bars visualizer follows [Musializer](https://github.com/tsoding/musializer) (MIT licence, copyright 2023 Alexey Kutepov and Musializer Contributors): its spectrum analysis and its bars, dots and smears, rewritten for the browser.
- The graphic EQ uses the band layout and the 17 built-in preset values of [Webamp](https://github.com/captbaritone/webamp) (MIT licence, copyright 2015 Jordan Eldredge), and its `.eqf` reader is written from the format notes in Webamp's winamp-eqf package. No Winamp skin or artwork is used. Winamp is a trademark of its owner; this project is not affiliated with or endorsed by Winamp, Nullsoft or Webamp.
- The library desktop follows the idea of [Winampify](https://github.com/remigallego/winampify) (MIT); no code was taken.
- The Lines, Scope, Spectrogram and Radial visualizers are ideas found through [awesome-audio-visualization](https://github.com/willianjusten/awesome-audio-visualization) (CC0), among them its "Lines" experiment and the "Awesome Audio Player" and "CircleLineNERDDISCO" pens. They are drawn from scratch.
- No other third-party code, and no fonts, images, icons or audio, are included. Text uses the fonts already on your device, every texture is generated in the page, and the demo tracks are synthesized.
- Screenshots in `screenshots/` show the demo tracks only.
- The [Code of Conduct](CODE_OF_CONDUCT.md) is the [Contributor Covenant 2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/), used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- The layout, themes and ID3 parser come from the original [Vinyl-Player](https://github.com/Gitguy268/Vinyl-Player) by the same author.

## Offline tag repair

New local imports use the compact [Tag-rep-0.2B](https://github.com/Gitguy268/Tag-rep-0.2B) model.
Before importing, press **Alt+Shift+M** (Option+Shift+M on Mac) and choose
[tag-rep.tr4](https://huggingface.co/Lucasgitguy-co/Tag-rep-0.2B/resolve/main/tag-rep.tr4)
to use the full model for this tab. The player reads the file locally. It never writes
to the source audio. Existing cached entries are unchanged. Ambiguous text can be
misread. Tag-rep code and weights are covered by [Apache 2.0](LICENSE-Tag-rep.txt).
