# Note Dojo

Piano note-reading flashcards: treble and bass clef, hints, finger numbers, and sight-reading
(the classic 5-note lines, made-up melodies, or real tunes like Ode to Joy, with any bar looped).
Listens to a real piano through the microphone (or a MIDI piano on a computer).
Settings › Your piano tunes the mic to your own piano: play seven C's and it learns how your piano sounds.
If it still hears a key wrong (an octave off, say), teach it that key, or every key. Got more than one piano?
Tune each; Note Dojo tells them apart by ear and switches by itself.
Levels can be played again, and in parts: only the new notes, the ones you don't know yet, or one hand.

Open it: https://papersoup1.github.io/note-dojo/

## Privacy and safety

- The whole app is this one `index.html` file. GitHub Pages hosts it for free; nothing runs on anyone's own computer except the open page.
- No accounts, no ads, no tracking, no cookies. Your progress (and your pianos' tuning) is saved only in your own browser.
- Settings › Save data gives you a short code with your progress and settings. Keep it in Notes, or paste it on another device: Combine adds the two devices' practice together (as often as you like, nothing counted twice), Replace swaps it in, and Undo/Redo takes either back.
- The microphone audio is analysed on your device and never leaves it.
- A strict Content Security Policy in the page blocks it from loading or sending anything over the network.
- Only the repository owner can change the site. Anyone can read the code.

## Battery

- The microphone pauses itself after 10 quiet minutes. Tap anywhere to resume.
- While the page is in the background, it stops analysing sound.
- With the mic off, audio goes to sleep after 30 seconds of silence.
- The screen is kept awake only while the mic (or a MIDI piano) is in use.
