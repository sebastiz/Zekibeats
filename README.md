# Dance Track Maker — Step Seq · 16

A dance track maker that runs entirely in the browser. Everything is synthesized live with the Web Audio API — no samples, no build step, no dependencies beyond React loaded from a CDN.

**Live app:** https://sebastiz.github.io/Zekibeats/

## Features

- **10-track drum machine** — kick, snare, clap, rimshot, closed/open hats, low/high toms, cowbell, ride. All sounds generated with oscillators and filtered noise (909/808-style recipes).
- **Bass synth** — 303-style monophonic piano roll (one octave of your scale) with four voices (saw, square, sub, FM) and live cutoff/resonance for acid sweeps.
- **Lead synth** — one octave up, four voices (pluck, saw, bell, chip).
- **Chord machine** — one-tap chords on every step of the scale with stab, pad, and organ voices.
- **Vocal synth** — an octave of your scale sung through a formant filter bank, with 16 selectable vocal "samples" (AAH, OOH, EEE, CHOIR, VOX PAD, YEAH, WHOA, AIR VOX, and more). All formant-synthesized live — no audio files.
- **Frills track** — a pad-triggered one-shot FX lane with an extensive choice of 20 synthesized frills: whooshes, risers, downlifters, impacts, sub drops, blips, zaps, lasers, reverse cymbals, vinyl/tape stops, sparkles, sirens, air horns and more. One frill per step.
- **Clip matrix** — each section (drums, bass, lead, chords, vocal, frills) has four independent patterns (A–D), Ableton Session View style.
- **Song mode** — an arrangement grid of 6 sections by up to 128 bars. Tap cells to cycle A→B→C→D→off; empty cells silence that section for the bar, which is how intros, breakdowns, and drops are built.
- **FX rack** — drive (waveshaper), bipolar DJ filter (LP/HP sweep), tempo-synced feedback delay, convolution reverb, a kick-triggered sidechain (switch it per section with **SC**), and a glue compressor on the master. Per-section delay/reverb sends.
- **Timing** — lookahead scheduler on the audio clock (rock-solid on mobile), tempo 60–190 BPM, adjustable swing.
- **Key and scale** — 12 keys and seven scales. Patterns are stored as scale steps, so a change re-tunes the whole track.
- **Step detail** — pick a tool (LEVEL, LENGTH, ROLL, CHANCE, CHORD, SLIDE) and tap a step: accents and soft hits, held notes, ×2–×4 rolls, 25–75% chance, 303 slides on the bass, and 7ths, 9ths, sus chords and major/minor swaps on the chords.
- **Genre presets** — each one sets tempo, swing, sounds and effects as well as notes. Switch to NOTES ONLY to keep your own settings.
- **Autosave, undo and share** — the track saves itself in the browser, undo goes back 100 steps, and SHARE makes a link that holds the whole track.
- **MIDI import** — bring in a 4/4 song, made for [The Progression Wheel](https://sebastiz.github.io/progression-wheel/): in the Wheel use Song settings → Export → Export MIDI. Each part keeps its four commonest bars as patterns A–D, in the song's own key.
- **WAV export** — renders the current pattern or the whole song arrangement offline at 44.1 kHz and downloads a 16-bit stereo WAV.

## Quick start

1. Press **PLAY** — it starts with a house groove.
2. Tap grid cells to toggle hits/notes. While stopped, tapping auditions the sound.
3. Open **SONG** mode and tap arrangement cells to build the track structure.
4. **EXPORT TRACK** to download the WAV.

## Tech notes

- Single-file, pre-compiled build (`index.html`) — the JSX is compiled ahead of time with Babel so nothing compiles in the browser.
- One `AudioContext`; per-section gain buses feed a master chain (drive → DJ filter → compressor), with delay and reverb as sends.
- The offline WAV export rebuilds the identical engine in an `OfflineAudioContext`.

## License

MIT
