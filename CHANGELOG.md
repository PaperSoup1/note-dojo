# Changelog

Note Dojo uses [semantic versioning](https://semver.org). The version is shown at the bottom of Settings.

## 1.10.0 (2026-12-13)

New
- **Teach keys** (Settings › Your piano), for a piano that fools the mic on some keys, e.g. you play C3 and it shows
  C4. Two ways:
  - **Fix a key it gets wrong**: play the key, then tap which key it really was. It offers the key it heard and the
    octaves and twelfths around it. The mic measures how that key sounds on your piano and remembers it.
  - **Teach every key**, A0 to C8, one at a time: about 5 minutes, stop any time, and next time it carries on from
    the first key not taught yet. Tap a key on the small keyboard to jump to it; Skip and Back. If the mic hears a key
    an octave off, you confirm which key it was.
  - Each key is used at once and kept on this device, with the piano it belongs to. Teach a key again to replace it.
- **More than one piano.** Each tuning and its taught keys belong to a piano (Piano 1, Piano 2, …). Note Dojo tells
  your pianos apart by ear, from how each is tuned: after about 5 to 8 notes it knows which one you're playing,
  switches to its tuning and taught keys, and says so. Settings › Which piano: Auto (the default), or always one
  of them. "+ Add a piano" tunes another one. Forget removes the one in use, with undo.
  - A piano you haven't tuned gets standard tuning. Two pianos tuned alike sound the same to it: pick one by hand.
  - A tuning made with 1.9 becomes Piano 1.
- **Levels: go back, play again, practise a part** (Range › Levels). Pick any level you've opened ("My level" keeps
  following your progress) and which part of it: the whole level, only the notes it adds, the ones you don't know
  yet, treble only or bass only. A run ends when every note in it was right twice, and offers the next level. The
  Progress page lists the levels: tap one to practise it again.
- A one-time tip about Teach keys for anyone who tuned with 1.9.

Better
- **Soft playing.** The mic used to ignore anything below a fixed loudness, set well above a quiet room, and after
  tuning, below the room's level at the time you tuned. It now listens down to the quiet level of your room as it is
  right now. Tested on 3 test pianos played very softly (velocity 14–46, and 14 dB quieter on top, in a quiet room),
  all 88 keys each. Share of keys heard right, never a wrong note:

  | Mic sensitivity | 1.9 | 1.9, tuned | 1.10 | 1.10, tuned |
  |---|---|---|---|---|
  | Normal | 0% | 26% | 52% | 52% |
  | Highest | 2% | 56% | 57% | 58% |

- Keys heard an octave off. On 4 test pianos with 18 "finicky" keys each (odd overtones 20 dB down, the usual reason
  a key is heard an octave up), keys heard as the wrong key, of 352: 24 untuned, 15 tuned with 7 C's, 4 with every
  key taught, 5 when only the keys still wrong were fixed. On the two uprights: 0.
- The octave check now also runs above C6 for keys you taught, where a real high note used to win every time.
- A key a piano is known to fake (heard during teaching as an octave above the one you played) waits a moment longer
  before it's named, so the octave check can see the key below.
- Without tuning, very low and very high notes are now heard as well as 1.9 heard them after tuning: 673 of 704 keys
  on the 8 normal test pianos (1.9: 652). Tuned: 672, as in 1.9. Still no wrong notes.
- The cost: on 48 s of speech, knocks, a whistle and hum, the mic now "hears" 21 notes (1.9: 17), 18 to 29 when tuned
  (1.9: 16 to 24).

Under the hood
- Piano measurements are kept per key (`noteDojo.pianos`), and each piano's tuning is rebuilt from them; the tuning in
  use is also written where 1.9 kept it, so an older copy on the same device still works.
- The octave thresholds come from the same measure the detector uses while you play, taken over the first 0.4 s.
- Test kit (kept outside the repo): soft and finicky test pianos, a Teach keys simulation, and a page test that
  teaches keys, switches between two pianos by ear and plays a level part through.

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
