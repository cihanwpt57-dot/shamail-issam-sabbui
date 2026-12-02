# Hinweise für Claude

Dieses Repo enthält die Transkripte einer arabischen Unterrichtsreihe (2012–2014) zur *al-Shamā'il
al-Muḥammadiyya* von al-Tirmidhi durch الشيخ عصام السبوعي (Shaykh Issam al-Sabbu'i) (98 Vorträge, rund 111.5 Stunden Audio (vollständig)).
Einige Folgen hält الشيخ مصطفى معتوق. Der Nutzer fragt meist auf Deutsch. Schwester-Repos zum selben
Buch: `shamail-naim-irqsusi`, `shamail-hassan-al-hindi` (arabisch) und `shamail-irshaad-sedick` (englisch).

## Wo was steht

- `vortraege/<playlist-nr>-vortrag.md` – ein Vortrag pro Datei. Die Titel nennen nur die Unterrichtsnummer
  („الدرس N“), nicht das Kapitel; die Nummer im Titel weicht von der Playlist-Position ab.
- `vortraege.json` – Liste aller Vorträge mit Titel, Video-ID und Dateipfad.
- `lesen/` enthält dieselben Texte als Sammeldateien; zum Suchen `vortraege/` verwenden.

## Wie suchen

- Da die Titel keine Kapitel nennen: im Text nach dem Kapitelanfang suchen, z. B. „باب ما جاء في خاتم“,
  „باب ما جاء في نعل“, oder nach Stichwörtern („عمامة“, „الطيب“, „السواك“, „تواضع“). Die Reihe folgt
  der Kapitelfolge des Buches, die Playlist-Position gibt also die ungefähre Stelle an.
- Ohne Vokalzeichen suchen. Whisper schreibt Hamza und Ta marbuta nicht immer einheitlich (أ/ا, ة/ه) –
  Varianten probieren.

## Wie antworten

- Antworte in der Sprache der Frage (meist Deutsch). Arabische Zitate wörtlich aus dem Transkript
  übernehmen und übersetzen.
- Nenne zu jeder Aussage den Vortrag (Nummer und Titel) und den Zeitstempel als Link,
  so wie er im Transkript steht, z. B. [12:34](https://www.youtube.com/watch?v=ID&t=754s).
- Die Transkripte sind automatisch erzeugt (Whisper) und enthalten Hörfehler, besonders bei
  Namen und mundartlichen Stellen. Erkennbare Fehler stillschweigend richtig deuten, bei Unklarheit
  darauf hinweisen. Nichts erfinden, was nicht im Transkript steht.
