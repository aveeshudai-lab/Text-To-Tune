# Text to Tune 🎵

Turn any sentence into a little song.

Type a wish, a message or a line about your day, and **Text to Tune** turns it into music. It reads the mood of your words, picks a fitting raag, and composes a short song with a melody hook, chords and a soft backing, with animated visuals that light up as each note plays.

Everything runs in your browser. There's no sign-up, no server and nothing to install.

## Features

### Auto mode
- **Reads the mood** of your words: bright, calm, tender, energetic, romantic or intense. It understands emoji, CAPITALS (as shouting), `!!!`, Hinglish words like *pyaar* and *yaad*, and negation like "not happy".
- **A unique song for every text:** your words become a **Song ID** that picks the raag, key, rhythm style, chord progression and backing. Different texts never sound alike, and the same text always plays the same song.
- **Sounds like a song:** words are split into syllables, and the melody follows a hook that repeats with variations (AABA, ABAB…). Strong beats land on chord notes, and sentences end on the home note.
- **Raags:** Bilawal, Yaman, Khamaj, Kafi, Kirwani, Bhupali and Dhani.

### Expert mode
- Every letter is a note. You choose the scale or raag, sound, speed, key, octave, rhythm and letter mapping.
- Extras: a tanpura drone, a soft beat, echo and loop.
- A letter chart shows which note every letter plays.

### Visuals
- Coloured note bars, a piano keyboard that lights up, star bursts, a smooth sound wave and confetti.
- Cartoon-style design with a calm, colour-shifting background.
- A guided tour, short ⓘ explanations, and a word gallery of examples.
- Respects your device's "reduce motion" setting.

## How to use

1. Open the app, or open `index.html` in any modern browser.
2. Type something meaningful and press **Play**.
3. Try **Surprise me**, the word gallery, or switch to **Expert** mode to adjust everything yourself.

## How it's built

- One HTML file: plain HTML, CSS and JavaScript, with no frameworks.
- All sounds are made live with the **Web Audio API**. There are no recordings. Instruments include a plucked string, piano, flute, bell, music box and synth.
- Mood detection uses a built-in word list with emoji, caps and negation handling.
- The song composer seeds a random number generator from your text, so each text produces its own deterministic song.

Built with [Claude](https://claude.ai) (Claude.ai chat and Artifacts).

## Author

Aveesh Mutatkar, BITS Pilani
