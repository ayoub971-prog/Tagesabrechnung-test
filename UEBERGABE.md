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

## Hilfe-Seite (v16, noch nicht veröffentlicht)

- Neuer Bereich **«11 · Hilfe»** in der Chip-Leiste, ganz am Ende nach «10 · Preise» (PAGES mit id 'hilfe', Abschnitt .pg[data-pg="hilfe"]). Er ist eingebettet auf der Tag-Seite wie die Bereiche 1 und 4–10, keine Vollseite. Warum dort: Die Hilfe gehört zum geöffneten Tag, und die Chip-Leiste ist der Ort, an dem Ayoub alle Bereiche sucht. Unter «Mehr» wäre sie zwischen Einstellungen und Sicherung versteckt.
- **«🔍 Tag prüfen»** (pruefeTag()) prüft den geöffneten Tag nur mit calc(day) und denselben Bedingungen, die recalc() und markInvalid() für die roten Markierungen benutzen. Es gibt keine neuen Rechenregeln. Geprüft wird:
  - ungültige Eingaben (rot, gleiche Regeln wie markInvalid(), doppelte Felder nur einmal gezählt) und Zähler-Differenz über 100'000
  - Programme, Waschzähler und Kassenzähler: Start fehlt, Ende fehlt, Ende kleiner als Start, Anzahl über 500
  - Kassenzähler passt nicht zur Summe der Programme (kasseCheck)
  - EC-Terminal fehlt (rot wie #ecTerminal), Differenz EC ≠ 0
  - Bon gezählt fehlt oder passt nicht zu Bon aus Programmen, Anzahl Bons gezählt passt nicht
  - Bargeld nicht gezählt, Differenz Bar ≠ 0
  - Reserve-Programm 10/11 ohne Preis benutzt (gleiche Bedingung wie die Warnung auf der Seite Programme)
  - Nur Hinweise (gelb, ℹ): Kassenzähler ganz leer, Anzahl Transaktionen fehlt, Bon Total gezählt fehlt obwohl es Bons gibt, Differenz Bar bis ±0.02 bei Rundung auf 5 Rappen.
- Ohne Auffälligkeiten und ohne Hinweise: grün «✓ Alles in Ordnung». Jeder Eintrag hat «Hingehen» (hilfeHingehen): springt zum Bereich (EC/Bon als Vollseite), scrollt zum Feld, markiert es orange für ca. 3.5 s und setzt den Fokus. Zurück von der EC-/Bon-Seite führt wieder zur Hilfe.
- Das Ergebnis wird beim Öffnen der Hilfe neu berechnet, wenn schon einmal geprüft wurde.
- **Häufige Probleme** (HILFE_FAQ): 9 aufklappbare Fragen mit kurzen Schritten. Die Wege wurden am Code geprüft (Preise, Neuer Tag, CSV, Export, Installation).
- **«📋 Für KI kopieren»** (kiText(), kopiereText()): erzeugt einen deutschen Text mit Einleitung, dem freiwilligen Problem aus #kiProblem, App-Version und Datum, allen Formeln, allen Eingaben des Tages, den Ergebnissen und den Prüf-Hinweisen. Der Name aus den Einstellungen wird nicht übernommen. Kopiert wird mit navigator.clipboard.writeText, bei Fehler mit einer unsichtbaren textarea und document.execCommand('copy'). Danach: «✓ Kopiert – jetzt bei Claude, Gemini oder ChatGPT einfügen».
- **«📤 Teilen»** nutzt navigator.share({ text }). Gibt es kein Teilen, wird der Text stattdessen kopiert. «Text ansehen» zeigt den Text aufklappbar.
- Die Hilfe speichert nichts. Speicherformat, Berechnungen, PDF, CSV und Export/Import sind unverändert (Summen, CSV und PDF-Text identisch mit v15).
- Version v16, Cache wsabr-v16. Nicht hochladen, bevor Ayoub nach den Screenshots zustimmt.

## KI-Chat auf der Hilfe-Seite (v16, noch nicht veröffentlicht)

- Freiwilliger Bereich **«🤖 KI-Chat»** ganz unten auf «11 · Hilfe». Ohne Code funktioniert alles wie bisher.
- Drei grosse Knöpfe: **Gemini** («gratis»), **Claude** und **ChatGPT** («kostet pro Frage ein paar Rappen»). Nach der Wahl erscheint «Zugangscode für …» mit kurzer Anleitung und Link:
  - Gemini: https://aistudio.google.com/apikey
  - Claude: https://console.anthropic.com
  - ChatGPT: https://platform.openai.com/api-keys
- Das Wort «Schlüssel» kommt in der Oberfläche nicht vor; es heisst «Zugangscode» bzw. «Code». Das Feld ist vom Typ password (verdeckt).
- **«Verbinden»** schickt eine kleine Testanfrage. Bei Erfolg wird der Code gespeichert, das Feld verschwindet ganz, und der Chat erscheint. Bei Fehler bleibt das Feld leer mit deutscher Meldung. Wird ein gespeicherter Code später abgelehnt (400/401/403), gilt der Anbieter als «Code ungültig oder abgelaufen», und das Feld erscheint wieder leer. Mehrere Anbieter sind möglich; ein Feld gibt es nur für den gewählten Anbieter, wenn sein Code fehlt oder abgelehnt wurde. Pro Anbieter gibt es «Verbindung entfernen».
- **Speicherung:** nur im localStorage unter `wsabr.ki.zugang` (JSON mit den Codes pro Anbieter). Dieser Eintrag wird von Export/Sicherung, Import, CSV, PDF und «Für KI kopieren» nicht gelesen. Der Code wird nie angezeigt, nie vorausgefüllt und steht nie im DOM, ausser während des Eintippens im verdeckten Feld.
- **Chat:** Verlauf mit Blasen (18 px), Eingabefeld und «Senden» sowie «Neuer Chat». Der Verlauf gilt nur für die Sitzung und wird nicht gespeichert. Jede Anfrage enthält als Systemkontext denselben Text wie «Für KI kopieren» (kiText(), ohne Namen) plus die Anweisung, auf Deutsch (Schweiz, «ss» statt «ß»), kurz und einfach zu antworten. Dazu kommt der bisherige Verlauf. Ladeanzeige «⏳ Die KI schreibt …». Fehler auf Deutsch: kein Internet / keine Verbindung, Code nicht akzeptiert, Limit erreicht (429), Modell nicht gefunden (404), Störung beim Anbieter (5xx).
- **Direkte Aufrufe aus dem Browser, ohne Server:**
  - Gemini: POST https://generativelanguage.googleapis.com/v1beta/models/<Modell>:generateContent, Code im Header `x-goog-api-key`, Systemkontext in `systemInstruction`.
  - Claude: POST https://api.anthropic.com/v1/messages mit `x-api-key`, `anthropic-version: 2023-06-01` und `anthropic-dangerous-direct-browser-access: true`.
  - ChatGPT: POST https://api.openai.com/v1/chat/completions mit `Authorization: Bearer …`.
- **Modelle** stehen zentral in `KI_MODELLE` in index.html (Stand 30.12.2026):
  - Gemini: `gemini-3.8-flash` (Gratis-Kontingent laut https://ai.google.dev/gemini-api/docs/pricing)
  - Claude: `claude-haiku-5-5` (günstiges Haiku laut https://docs.anthropic.com/en/docs/about-claude/models/overview)
  - ChatGPT: `gpt-6-luna` (günstigstes Modell, «most efficient», laut https://developers.openai.com/api/docs/pricing)
  - Wenn ein Anbieter ein Modell ablöst, nur diese drei Namen ändern.
- Die Content-Security-Policy erlaubt neu Verbindungen (`connect-src`) zu generativelanguage.googleapis.com, api.anthropic.com und api.openai.com. Der Service Worker behandelt nur Anfragen an die eigene Adresse und speichert API-Aufrufe nicht; zusätzlich wird mit `cache: 'no-store'` gefragt.
- Hinweis: Die Codes liegen unverschlüsselt im Browser-Speicher dieses Geräts. Wer das Gerät entsperrt benutzen kann, könnte sie auslesen. Deshalb nur eigene Codes verwenden und bei Bedarf «Verbindung entfernen».

## PIN-Schutz für den KI-Chat (v16, noch nicht veröffentlicht)

- Ziel: Nur wer die PIN kennt, kommt an den KI-Chat und an die gespeicherten Zugangscodes. Der Rest der App (Abrechnung, Tag prüfen, «Für KI kopieren», Teilen) bleibt ohne PIN nutzbar.
- **PIN anlegen:** Beim ersten erfolgreichen «Verbinden» eines Anbieters, oder wenn noch alte Codes ohne PIN vorhanden sind. 4 bis 8 Ziffern, zweimal eingeben. Grosse Felder (56 px hoch, 26 px Schrift, inputmode numeric, verdeckt). Vor dem Anlegen der PIN wird nichts gespeichert.
- **Speicherung:** weiter unter `wsabr.ki.zugang`, aber nur noch chiffriert:
  `{ v: 2, salt, iter: 310000, pruef, codes: { gemini: { iv, d }, … }, fehler, fehlversuche, sperreBis, sperrstufe }`
  - Aus der PIN wird mit PBKDF2 (SHA-256, 310'000 Iterationen, zufälliges Salz mit 16 Byte) ein AES-GCM-Geheimnis abgeleitet (WebCrypto).
  - Jeder Code wird mit AES-GCM und eigenem zufälligem IV (12 Byte) chiffriert. `pruef` ist ein chiffrierter Prüftext, mit dem die PIN kontrolliert wird.
  - Die PIN selbst wird nicht gespeichert. Dechiffrierte Codes liegen nur im Arbeitsspeicher, solange entsperrt ist.
- **Alte Klartext-Codes aus 183f128:** Beim Laden erkannt und im Speicher behalten, bis die PIN angelegt ist. Danach werden sie mit der PIN chiffriert und der Klartext wird überschrieben. Bis dahin ist der KI-Chat gesperrt und zeigt «PIN anlegen».
- **Sperren:** Nach dem Neuladen ist der KI-Chat gesperrt. Er sperrt auch mit «🔒 Sperren», beim Verlassen der Hilfe-Seite, beim Wechsel auf «Monat» oder «Mehr», beim Verstecken der App (anderer Tab, Bildschirm aus) und nach 10 Minuten ohne Bedienung (`KI_SPERRE_MS`).
- **Falsche PIN:** deutsche Meldung. Nach 5 Fehlversuchen 30 Sekunden Wartezeit, jede weitere Sperre doppelt so lang (60 s, 120 s …). Fehlversuche und Wartezeit bleiben beim Neuladen erhalten.
- **«PIN vergessen?»:** fragt nach und löscht alle KI-Zugänge und die PIN. Die Abrechnungen bleiben. Danach neu einrichten.
- **«PIN ändern»** (unter dem entsperrten KI-Chat): alte PIN, neue PIN zweimal. Neues Salz, alle Codes werden neu chiffriert.
- Unter der PIN steht: «Der Code ist nur auf diesem Gerät gespeichert; auf jedem Gerät einmal einrichten.»
- Bei Gemini gibt es den freiwilligen Tipp, den Code auf https://ayoub971-prog.github.io/* zu beschränken.
- PIN, Salz und chiffrierte Daten kommen nicht in Export, CSV, PDF oder den Text von «Für KI kopieren».
- Grenze: Der Schutz wirkt gegen andere Personen am selben Gerät. Wer den Browser-Speicher auslesen und sehr viele PINs durchprobieren kann, ist durch eine kurze PIN nur begrenzt aufgehalten. Die Wartezeit bremst das.
