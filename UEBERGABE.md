# Übergabe – Tagesabrechnung

Web-App (PWA) für die Tagesabrechnung der Waschstrasse. Alles steckt in `index.html` (HTML, CSS, JS), dazu `sw.js` (Offline-Cache), `manifest.webmanifest`, `jspdf.umd.min.js` und `ocr/` (Beleg-Texterkennung, lokal).

- Live: https://ayoub971-prog.github.io/Tagesabrechnung/
- Daten: nur im Browser (`localStorage`). Schlüssel: `wsabr.day.<JJJJ-MM-TT>`, `wsabr.settings`, `wsabr.meta`. Sicherung über «Mehr» → Export/Import (JSON).
- Version: `APP_VERSION` in `index.html` und `CACHE` in `sw.js` (z. B. `v15` / `wsabr-v15`) bei jeder Veröffentlichung gemeinsam erhöhen.

## Eigene Seiten für EC und Bon (ab v15)

- Die Tag-Seite bleibt wie in v14: Datumskarte (Pfeile, «Neuer Tag», «Gespeichert»), waagrechte Chip-Leiste («1 · Programme» … «10 · Preise») und der gewählte Bereich eingebettet darunter.
- **Nur** «2 · EC / Kreditkarte» und «3 · Bon» öffnen sich als **eigene Vollseite** (`EIGENE_SEITEN = ['ec', 'bon']`, `oeffneSeite(i)`). Dort gibt es nur die schmale Kopfzeile (`#seitenKopf`: «← Zurück», Titel «2 · EC / Kreditkarte» bzw. «3 · Bon», Datum des Tages) und darunter den ganzen Inhalt des Bereichs. Datumskarte, Chip-Leiste, App-Kopf und Reiter sind ausgeblendet (`body.seite-offen`).
- Alle anderen Bereiche (1 und 4–10) verhalten sich genau wie in v14 und erscheinen eingebettet auf der Tag-Seite.
- Zurück zur Tag-Seite: Knopf «← Zurück» (`schliesseSeite`), Android-Zurück-Taste oder Wischgeste. Jede Vollseite bekommt einen History-Eintrag mit Hash `#seite/ec` oder `#seite/bon`. Danach ist wieder der eingebettete Bereich sichtbar, der vor dem Öffnen gewählt war (`tagSeite`).
- «‹ Zurück» / «Weiter ›» unten folgen weiter der Reihenfolge der Bereiche (`geheZuSeite`):
  - «Weiter ›» auf Programme (1) öffnet die EC-Vollseite, «‹ Zurück» auf Waschkarten (4) öffnet die Bon-Vollseite.
  - Auf der EC-Seite führt «Weiter ›» zur Bon-Seite (per `replaceState`), «‹ Zurück» zurück zu Programme auf der Tag-Seite.
  - Auf der Bon-Seite führt «‹ Zurück» zur EC-Seite, «Weiter ›» zu Waschkarten auf der Tag-Seite.
  - Weil der Wechsel zwischen EC und Bon `replaceState` nutzt, führt Zurück immer direkt zur Tag-Seite.
- Wird die App auf der EC- oder Bon-Seite neu geladen, bleibt diese Seite offen. Beim Start wird dafür ein Eintrag der Tag-Seite unter die Seite gelegt, damit Zurück nicht die App schliesst. Ein fremder Hash (z. B. `#seite/prog`) wird entfernt.
- Ein Wechsel auf «Monat» oder «Mehr» schliesst eine offene Vollseite.
- Die Summenleiste unten (Tagesumsatz, Differenz Bar, Differenz EC) bleibt auf der Tag-Seite und auf den Vollseiten sichtbar.
- Berechnungen, Speicherformat, Export/Import und PDF sind unverändert.

## Trinkgeld auf der EC-Seite (v15, noch nicht veröffentlicht)

- Die Karte «EC pro Programm» auf der Vollseite «2 · EC / Kreditkarte» hat eine neue Spalte «Trinkgeld CHF» je Programm (`data-ptr`, `aria-label="EC Trinkgeld P<n>"`, `inputmode="decimal"`, Komma und Punkt erlaubt).
- Es sind dieselben Daten `p.trink` wie im Feld «Trinkgeld CHF» auf «1 · Programme». `syncTrink(i, src)` gleicht beide Felder bei jeder Eingabe ab, ohne das gerade aktive Feld neu zu zeichnen (analog zu `syncEc`).
- «Gesamte Trinkgeld», die Fusszeile «Trinkgeld Programme» (`#ecProgTrinkTot`), Differenz EC und Differenz Bar aktualisieren sich sofort über `recalc()`.
- `markInvalid()` zählt ein ungültiges Trinkgeld nur einmal, auch wenn es in beiden Feldern steht.
- Layout: Auf Bildschirmen bis 600 px steht der Programmname in einer eigenen Zeile, darunter die drei Spalten «Anzahl EC», «Trinkgeld CHF» und «Total CHF» (Tabelle per CSS-Grid). Ab 601 px gibt es vier Spalten nebeneinander.
- Speicherformat und Berechnungen sind unverändert.

## Summen-Kästchen auf der EC-Seite (v15, noch nicht veröffentlicht)

- Die Summen-Fusszeile der Tabelle «EC pro Programm» ist ersetzt durch drei grosse, farbige Kästchen direkt nach Programm 9 (`#ecSumBox`):
  - «EC Total» (`#ecSumEc`) = `c.prog.ecTot` (Summe Anzahl EC × Preis), blau.
  - «Trinkgeld Total» (`#ecSumTrink`) = `c.prog.trink` (nur Trinkgeld der Programme), orange.
  - «EC + Trinkgeld» (`#ecSumAll`) = `c.prog.ecTot + c.prog.trink`, grün und hervorgehoben.
- Jedes Kästchen trägt den Zusatz «Programme». «Erwartet am Terminal» (`c.ecErwartet`) = Programm-EC + **gesamtes** Trinkgeld, also auch Trinkgeld von Waschkarten und Zusatzartikeln. Ohne solches Trinkgeld ist «EC + Trinkgeld» gleich «Erwartet am Terminal». Gibt es Trinkgeld bei Waschkarten oder Zusatzartikeln, nennt der Hinweis `#ecSumNote` darunter diesen Betrag und den Wert «Erwartet am Terminal».
- Die Kästchen werden in `recalc()` per `textContent` aktualisiert, das Eingabefeld behält den Fokus.
- Nur Anzeige: Speicherformat, Berechnungen und Version (v15 / `wsabr-v15`) sind unverändert.

## Zwei Reserve-Programme 10 und 11 (v15, noch nicht veröffentlicht)

- Auf Ayoubs Wunsch vom 29.12.2026 bereitet die App beim ersten Start einmalig die Programme 10 und 11 vor. Sie erscheinen unter «1 · Programme», «2 · EC / Kreditkarte» (mit Trinkgeld), «3 · Bon», «10 · Preise», im PDF und im CSV.
- Die Preise sind zunächst leer («offen»). Ayoub trägt sie später unter «Preise» → «Preise ändern» ein. Ein eigener Bon-Preis ist ebenfalls möglich; ohne ihn gilt der Programm-Preis. Eingetragene Preise bleiben für neue Tage gespeichert.
- Bereits vorhandene zusätzliche Programme und ihre Preise bleiben erhalten. Frühere gespeicherte Tage bleiben unverändert. Heute und künftige gespeicherte Tage werden beim Öffnen ergänzt.
- In den Einstellungen merkt `reserveAb` das Datum der Umstellung, `reserveOffen` enthält die noch offenen Preis-Indizes (auch am jeweiligen Tag). Beide Angaben werden mit Sicherungen exportiert und importiert. Die Rechenwerte offener Preise sind 0.
- Entfernte Reserve-Programme werden nicht automatisch wieder angelegt.
- Beim manuellen Hinzufügen eines Programms wird jetzt auch die EC-Seite sofort aktualisiert.
- Dieser Stand baut auf `feat/ec-bon-seiten` (3dd095f) auf. Nicht hochladen, bevor Ayoub zustimmt.
