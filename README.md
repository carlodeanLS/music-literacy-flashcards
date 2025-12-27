# Music Literacy Flash Cards (Mandolin, Mandola, Guitar, Bass)

A compact, browser-based “play-to-answer” flashcard app for instrument-based music literacy practice.

## What it does
- Shows one large note on a staff (flashcard style)
- Play the note on your instrument
- If correct (within tolerance): note turns green + ding → next card in 1 second
- Instrument dropdown: Mandolin / Mandola / Guitar / Bass
- Multi-select string filters (pill buttons)
- Tally counter + reset
- Adjustable cents tolerance

## Run locally
Open `index.html` in Chrome.

> Mic access may require HTTPS or localhost. If your mic is blocked when opening as a file:
>
> `python3 -m http.server 8000`
>
> Then open `http://localhost:8000`

## Notes on pitch
- Mandolin/Mandola: sound as written
- Guitar/Bass: sound one octave lower than written (handled internally)

## Tech
- VexFlow (notation rendering via CDN)
- WebAudio + getUserMedia (real-time pitch detection)
