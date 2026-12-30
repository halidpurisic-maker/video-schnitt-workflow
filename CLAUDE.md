# Mein Video-Stil

Diese Datei liest Claude zu Beginn jeder Sitzung. Hier steht, wie meine Videos geschnitten werden sollen.
Nach jedem Video ergänzen wir, was gut war und was nicht.

## Art der Videos
- Plattform: _(noch offen: TikTok / Reels / YouTube / …)_
- Format: _(noch offen: 9:16 hochkant / 16:9 quer)_
- Typische Länge: _(noch offen)_

## Schnitt
- Tempo: _(noch offen)_
- Pausen/Stille: _(noch offen, z. B. automatisch rausschneiden)_
- Anfang (Hook): _(noch offen)_
- Ende/Outro: _(noch offen)_

## Untertitel
- An/aus: _(noch offen)_
- Look (Schrift, Farbe, Größe, Position): _(noch offen)_
- Wörter pro Einblendung: _(noch offen)_

## Ton
- Musik: _(noch offen)_, Lautstärke unter Sprache: _(noch offen)_
- Soundeffekte: _(noch offen, z. B. Whoosh bei Schnitten)_
- Ordner für Sounds: `sounds/`

## Beispiele, die mir gefallen
_(Hier kommt rein, welche Videos ich gut finde und warum.)_

## Was ich NICHT will
_(noch offen)_

## Werkzeuge (für Claude)
- ffmpeg: Schnitt, Format, Musik, Lautstärke
- faster-whisper (Modell `small`, Deutsch): Untertitel
- auto-editor: Stille rausschneiden
- Einrichtung in einer Cloud-Sitzung (Linux): `pip install faster-whisper auto-editor` (ffmpeg ist meist schon da)
- Einrichtung lokal auf meinem Windows-PC: `winget install Gyan.FFmpeg` und `winget install Python.Python.3.12`,
  danach in einem neuen Terminal `pip install faster-whisper auto-editor`. Vorher prüfen, was schon installiert ist.

## Bisher geklärt (Stand aus der ersten Sitzung)
- Ich spreche Deutsch, locker, mit „du“. Ich bin kein Technik-Profi: Schritte bitte einfach und einzeln erklären.
- Ich habe Windows und die Claude-Desktop-App. Bei einem neuen Projekt kann ich „Lokal“ auswählen.
  Am liebsten arbeiten wir **lokal**, damit Claude direkt an meine Videos im Ordner kommt.
- Videos und Audio kommen **nicht** ins Repository (siehe `.gitignore`), nur dieser Leitfaden und Skripte.
- Das Repository ist öffentlich: nichts Privates hier reinschreiben.
- Soundeffekte/Musik kostenlos, z. B. Pixabay (ohne Namensnennung), Freesound (Lizenz prüfen), YouTube Audio Library.
  Ich lege sie in den Ordner `sounds/`.
- Plan: Ich schicke 1–2 Beispielvideos, die mir gefallen, und sage, was mir daran gefällt.
  Claude trägt das oben in diesen Leitfaden ein. Danach schneiden wir das erste Video.
- Noch offen: Art der Videos, Plattform und Format (siehe oben).
- Nach jedem Video: Claude fragt, was gut war und was nicht, und ergänzt diese Datei (dann committen und pushen).
