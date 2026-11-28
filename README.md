# Stimmgerät

Schlanke Web-App zum Stimmen von Gitarre, Ukulele, Bass und ähnlichen Saiteninstrumenten – optimiert fürs iPhone, läuft komplett im Browser und offline.

**App öffnen:** https://p-stammer.github.io/music-tuner/

## Auf den iPhone-Homescreen legen
1. Link in **Safari** öffnen.
2. Teilen-Symbol → **Zum Home-Bildschirm**.
3. App starten, **Mikrofon aktivieren** tippen und Zugriff erlauben.

## Funktionen
- Automatische Saitenerkennung mit Zeiger, Abweichung in Cent und klarer Anweisung („Saite spannen“ / „lockern“)
- Saite antippen, um sie festzulegen – hilfreich bei stark verstimmten Saiten
- Grüner Punkt pro Saite, sobald sie gestimmt ist
- Kammerton A4 einstellbar (415–466 Hz)
- Bildschirm bleibt beim Stimmen an
- Letzte Auswahl wird gespeichert

## Stimmungen
| Instrument | Stimmung | Töne |
|---|---|---|
| Gitarre | Standard | E2 A2 D3 G3 H3 E4 |
| Gitarre | Drop D | D2 A2 D3 G3 H3 E4 |
| Gitarre | Halbton tiefer | D♯2 G♯2 C♯3 F♯3 A♯3 D♯4 |
| Gitarre | Drop C | C2 G2 C3 F3 A3 D4 |
| Gitarre | DADGAD | D2 A2 D3 G3 A3 D4 |
| Gitarre | Open G | D2 G2 D3 G3 H3 D4 |
| Gitarre | Open D | D2 A2 D3 F♯3 A3 D4 |
| Gitarre | 7-saitig | H1 E2 A2 D3 G3 H3 E4 |
| Ukulele | Sopran / Konzert / Tenor – hohe G | G4 C4 E4 A4 |
| Ukulele | Tenor / Konzert – tiefe G | G3 C4 E4 A4 |
| Ukulele | Bariton | D3 G3 H3 E4 |
| Ukulele | Sopran – D-Stimmung | A4 D4 F♯4 H4 |
| Ukulele | Bass-Ukulele | E1 A1 D2 G2 |
| E-Bass | 4-saitig | E1 A1 D2 G2 |
| E-Bass | 5-saitig | H0 E1 A1 D2 G2 |
| Mandoline / Violine | Standard | G3 D4 A4 E5 |
| Banjo 5-saitig | Open G | G4 D3 G3 H3 D4 |
| Chromatisch | – | jeder Ton |

## Technik
Eine einzige `index.html` ohne Abhängigkeiten. Tonerkennung per McLeod Pitch Method (Autokorrelation über FFT), Genauigkeit unter 1 Cent. Der Ton wird ausschließlich lokal ausgewertet. `sw.js` sorgt für Offline-Betrieb.

Neue Stimmungen lassen sich im Array `TUNINGS` in `index.html` ergänzen.
