# Tuner

A lean web app for tuning guitar, ukulele, bass, piano and similar instruments. Optimised for iPhone, runs entirely in the browser and works offline.

**Open the app:** https://p-stammer.github.io/music-tuner/

## Add to your iPhone home screen
1. Open the link in **Safari**.
2. Tap Share → **Add to Home Screen**.
3. Launch the app, tap **Enable microphone** and allow access.

## Features
- Automatic string detection with a needle meter, deviation in cents and a clear instruction ("tune up" / "tune down")
- Tap a string to lock it – useful when a string is far out of tune
- Green dot on each string once it is in tune
- Adjustable reference pitch A4 (415–466 Hz)
- Screen stays on while tuning
- Remembers your last selection

## Tunings
| Instrument | Tuning | Notes |
|---|---|---|
| Guitar | Standard | E2 A2 D3 G3 B3 E4 |
| Guitar | Drop D | D2 A2 D3 G3 B3 E4 |
| Guitar | Half step down | D♯2 G♯2 C♯3 F♯3 A♯3 D♯4 |
| Guitar | Drop C | C2 G2 C3 F3 A3 D4 |
| Guitar | DADGAD | D2 A2 D3 G3 A3 D4 |
| Guitar | Open G | D2 G2 D3 G3 B3 D4 |
| Guitar | Open D | D2 A2 D3 F♯3 A3 D4 |
| Guitar | 7-string | B1 E2 A2 D3 G3 B3 E4 |
| Ukulele | Soprano / Concert / Tenor – high G | G4 C4 E4 A4 |
| Ukulele | Tenor / Concert – low G | G3 C4 E4 A4 |
| Ukulele | Baritone | D3 G3 B3 E4 |
| Ukulele | Soprano – D tuning | A4 D4 F♯4 B4 |
| Ukulele | Bass ukulele | E1 A1 D2 G2 |
| Bass | 4-string | E1 A1 D2 G2 |
| Bass | 5-string | B0 E1 A1 D2 G2 |
| Mandolin / Violin | Standard | G3 D4 A4 E5 |
| Banjo 5-string | Open G | G4 D3 G3 B3 D4 |
| Piano | Equal temperament | all 88 keys, A0–C8 |
| Chromatic | – | any note |

Pianos are usually stretch-tuned, so the lowest and highest octaves of a well-tuned piano may intentionally read a few cents off equal temperament.

## Technical notes
A single `index.html` with no dependencies. Pitch detection uses the McLeod Pitch Method (autocorrelation via FFT), accurate to under 1 cent. Audio is analysed locally only. `sw.js` provides offline support.

New tunings can be added to the `TUNINGS` array in `index.html`.
