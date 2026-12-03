[README-6.md](https://github.com/user-attachments/files/35785851/README-6.md)
# Fit in… Rumänisch – interaktive Übungen

Begleit-App zum Selbstlernlehrgang „Fit in… Rumänisch“ (40 Lektionen, A1 bis B1) von Ulrich Schmalz.

## Veröffentlichen mit GitHub Pages

1. Repository `fit-in-rumaenisch` im Konto `ulrichschmalz-cloud` anlegen (öffentlich).
2. `index.html` (und diese README) hochladen.
3. Settings › Pages › Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)` › Save.
4. Nach 1–2 Minuten ist die App erreichbar unter
   https://ulrichschmalz-cloud.github.io/fit-in-rumaenisch/

Die QR-Codes im PDF verweisen bereits auf diese Adressen:

- `?l=1` … `?l=40` – Lektionen (Dialog, Karteikarten, Hörquiz, Lücken, Satzbau, Übersetzen, Sprechtraining, Kultur)
- `?h=zk`, `?h=uek`, `?h=ak` – Hörverstehen der Zwischen-, Übungs- und Abschlussklausur
- `?s=zk`, `?s=uek`, `?s=ak` – Sprechteil der Klausuren mit Aufnahme und Selbstbewertung

## Technik

- Eine einzige Datei, keine Server-Komponente.
- Stimmen: Web Speech API mit den rumänischen Stimmen des Geräts – am natürlichsten in Microsoft Edge („Alina“/„Emil“, Natural/Online), auf dem iPhone „Ioana“, auf Android über die Google-Sprachausgabe (Rumänisch installieren). Grundtempo A1 80 %, A2 90 %, B1 100 %, per Regler anpassbar.
- Aufnahme: MediaRecorder (bleibt lokal); Spracherkennung (Chrome/Edge, `ro-RO`) zum Abgleich mit dem Zielsatz.
- Lückentexte akzeptieren Eingaben ohne Sonderzeichen und zeigen dann die korrekte Schreibweise (ă, â, î, ș, ț).
- Fortschritt („Mărțișoare“) wird im Browser (localStorage) gespeichert.
- Die roten QR-Codes „Kurze Originalvideos“ führen zu einer YouTube-Suche mit rumänischen Suchbegriffen, damit die Links nicht veralten.
