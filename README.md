# الشمائل المحمدية – Shaykh Issam al-Sabbu'i – Transkripte

Automatische Transkripte der YouTube-Playlist
[الشمائل المحمدية](https://www.youtube.com/playlist?list=PLFC0F9A74409A3F0B) (Kanal الشيخ عصام السبوعي):
Erläuterung der *al-Shamā'il al-Muḥammadiyya* von Imam al-Tirmidhi durch الشيخ عصام السبوعي
(Shaykh Issam al-Sabbu'i), Unterrichtsreihe 2012–2014, auf Arabisch. Einige Folgen (laut Titel
z. B. Playlist-Nr. 8, 11, 12) hält الشيخ مصطفى معتوق (Shaykh Mustafa Ma'tuq).

- **98 Vorträge, rund 111.5 Stunden Audio (vollständig)**
- Transkribiert mit faster-whisper **large-v3** (Arabisch), November 2026
- Nur für den privaten Gebrauch. Die Rechte an den Vorträgen liegen beim Sprecher bzw. Kanal.

## Aufbau

| Pfad | Inhalt |
|---|---|
| [INHALT.md](INHALT.md) | Alle Vorträge in Playlist-Reihenfolge, mit Links zu Text und Video |
| [vortraege/](vortraege/) | **Eine Datei pro Vortrag**, `vortraege/<nr>-vortrag.md` (Nummer = Playlist-Position). Durchsuchbar mit der GitHub-Suche. |
| [lesen/](lesen/) | Dieselben Texte in Sammeldateien zu je 10 Vorträgen zum Durchlesen |
| [rohdaten/](rohdaten/) | Unveränderte Whisper-Ausgabe pro Vortrag (JSON) mit Segment- und Wortzeiten |
| [werkzeuge/](werkzeuge/) | `whisper_modal.py` (Transkriptionsskript für Modal) und `repo-reihe.py` (erzeugt das Repo aus den Rohdaten) |
| [vortraege.json](vortraege.json) | Maschinenlesbare Liste: Playlist-Nr., Titel, Video-ID, Dauer, Datei, Rohdaten |
| [CLAUDE.md](CLAUDE.md) | Hinweise für Claude, wie Fragen zur Reihe beantwortet werden sollen |

Jeder Absatz beginnt mit einem Zeitstempel, der direkt zur Stelle im YouTube-Video springt.

**Nummerierung:** Die Dateinummer ist die Playlist-Position. Die Unterrichtsnummer („الدرس N“) im Videotitel
weicht davon ab (die Playlist hat 98 Videos, die Reihe endet mit الدرس 111; einige Titel sind
offenbar falsch nummeriert, z. B. Position 9 „الدرس13“, Position 10 „الدرس20“). Position 6 ist ein
kurzer Einzelvortrag „الأدب مع النبي صلى الله عليه وسلم“.

## Entstehung

- Audio: yt-dlp 2026.11.23, `-x --audio-format mp3 --audio-quality 5`
- Transkription: faster-whisper, Modell large-v3, `compute_type="float16"`, auf Modal (modal.com) mit NVIDIA L4, bis zu 10 GPUs parallel
- Parameter: `language="ar"`, `beam_size=5`, `word_timestamps=True`, `condition_on_previous_text=False`,
  `vad_filter=False`, kein `initial_prompt`, `temperature` Standard
- Whisper setzt im Arabischen kaum Satzzeichen; die Absätze werden daher meist nach 120 s umbrochen.
  Die Zeitmarke ist der Start des ersten Segments.
- Entfernt (nur in `vortraege/` und `lesen/`, nicht in `rohdaten/`): typische Whisper-Erfindungen in Stille
  wie „ترجمة نانسي قنقر“ und „اشتركوا في القناة“.
- Zeitraum: November/Dezember 2026

## Hinweise zur Qualität

- Automatisch erzeugt, nicht korrekturgelesen, ohne Vokalzeichen (Tashkil). Hadithe sind meist richtig
  erkannt, Namen von Überlieferern gelegentlich fehlerhaft. Mundartliche (tunesische) Passagen und
  Zwischenfragen aus dem Publikum sind schlechter erkannt als der Fusha-Vortrag.
- Automatisch geprüft: Wörter pro Minute, Lücken, `avg_logprob`, erfundene Schlusszeilen, Wiederholungen.
  Es wurde nichts angehört.
