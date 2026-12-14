# Changelog

Note Dojo uses [semantic versioning](https://semver.org). The version is shown at the bottom of Settings.

## 1.9.0 (2026-12-12)

New
- **Tune to my piano** (Settings › Your piano). Play 7 C's, one at a time, from Middle C outwards, and the mic
  learns how your piano sounds through it: where it's tuned (an older piano is often 20–40 cents flat), how its
  strings ring, and how quiet your room is.
  - A small keyboard shows which key to play. A meter shows what the mic hears. A wrong key, the wrong octave, a
    note too soft to measure or a pitch blurred by the pedal is caught at once and you're told what to do.
  - Skip any key your piano doesn't have. Back redoes the one before.
  - At the end you see how far your piano is from concert pitch and how quiet the room is. "Try it" lets you play
    any key and see what the mic hears now.
  - The tuning is kept on this device. It stays out of save codes, because it belongs to this piano, room and mic.
    Settings shows when you tuned. Reset goes back to standard tuning, with undo. If you switch to another
    microphone, Settings says the tuning was made with a different one.
- A one-time tip offers tuning the first time the mic runs on a device that isn't tuned.

Better
- Very low and very high notes through the mic, even without tuning. Measured on 8 test pianos (grand, upright and
  spinet models plus the Mac's sampled piano; flat, in tune and sharp; phone and laptop mics; quiet and noisy rooms),
  all 88 keys each, at random loudness. The share of keys heard right:

  | Keys | 1.8 | 1.9 | 1.9, tuned |
  |---|---|---|---|
  | A0–B1, the lowest | 31% | 72% | 76% |
  | C2–B2 | 90% | 95% | 99% |
  | C3–B5, the middle | 97% | 99% | 99.7% |
  | C6–B6 | 90% | 98% | 100% |
  | C7–C8, the highest | 44% | 92% | 99% |
  | Wrong notes heard (out of 704) | 5 | 0 | 0 |

  When it isn't sure of a note it now stays quiet rather than guess: no wrong notes in these tests, untuned or tuned.
- In Sight-read, a few more notes of tunes played high or low are caught: 314 of 318 test-tune notes, up from 309.
- Fewer phantom notes from talking, knocks, a whistle or humming near the mic: 17 on a 48-second test recording,
  down from 33 (16 to 24 after tuning, depending on the room).
- The mic sensitivity slider shows its value, and a line under it says which way to move it.
- Esc closes the tuner as well as Settings.

Fixed
- When the browser had no audio engine, the mic was left switched on and the browser kept showing it as in use.

Under the hood
- The mic hears a longer stretch of sound (a third of a second) for the lowest notes, and listens for a piano's
  stretched tuning and stiff bass strings.
- Tested on synthetic and sampled test pianos, with a live-tuner test, a side-by-side comparison with 1.8, and a
  hidden run of the whole page with a fake mic, under this site's own security policy. (The test kit stays on the
  developer's Mac; it isn't part of this repository.)

## 1.8 and earlier

Not recorded here: see this repository's commit history (v1.5 to v1.8).
