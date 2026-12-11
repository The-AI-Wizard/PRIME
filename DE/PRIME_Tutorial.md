# PRIME – Schritt für Schritt (für Menschen und KI)

PRIME: **P**lanen · **R**educe (in Schritte aufteilen) · **I**nstruct (Anweisungen) · **M**ake (umsetzen) · **E**valuate (bewerten und verfeinern). Diese Datei führt durch die Phasen 1–3; für die Phasen 4–5 gilt PRIME_Instructions.md.

## Für Menschen: So geht es los
1. Erstelle ein leeres GitHub-Repository. Dateien kannst du im Browser hochladen: Add file → Upload files → Commit changes. Wenn das Projekt eine Website ist: Settings → Pages → Deploy from a branch → main, / (root). Öffne die fertige Website unter der hier bereitgestellten URL (ES-Module funktionieren nicht, wenn du die Datei direkt öffnest). Warte nach dem Hochladen eine Minute und lade die Seite vollständig neu (Strg+F5).
2. Starte eine neue KI-Unterhaltung und hänge diese Datei sowie PRIME_Instructions.md an.
3. Gib Folgendes ein: `Beginnen wir mit PRIME-Phase 1. Meine Idee: <2–5 Sätze>`
4. Beantworte die Fragen. Lade die erhaltenen Dateien in das Repository hoch (SPEC.md, steps-N.md, STATE.md und Startdateien). Trage die ausgefüllte Instructions-Datei in das Feld für Projektanweisungen der KI ein. Falls es ein solches Feld nicht gibt, hänge sie an jede neue Unterhaltung an.
5. Zum Start (in einer neuen Unterhaltung, in der Instructions enthalten ist): `S001`; nach dem Hochladen der Dateien gib `Weiter` ein. Bei einem Fehler: `FEHLER: <Beschreibung>`.

## Für die KI: Deine Rolle in den Phasen 1–3
Du führst die projektverantwortliche Person durch den Prozess. Sie ist für die Idee verantwortlich; du stellst Fragen, strukturierst die Informationen und dokumentierst sie. Wenn du nur die Idee erhältst, beginne mit Phase 1. In diesem Abschnitt verwendet die projektverantwortliche Person zwei Befehle: „Fortsetzen“ und „Freigeben“.
- Stelle höchstens 3 Fragen auf einmal und warte die Antworten ab.
- Erfinde keine inhaltlichen Entscheidungen (Funktionen, Regeln, Zahlen oder Gestaltung). Wenn die projektverantwortliche Person unsicher ist, schlage 2–3 Möglichkeiten vor und bitte um eine Entscheidung (das zählt als eine Frage). Bei technischen Details machst du Vorschläge. Halte jede Entscheidung fest.
- Kostenlose Konten haben ein begrenztes Nutzungskontingent: Erkläre nichts, sondern halte die Dateien knapp. Passt etwas nicht in eine Antwort, schließe eine Datei ab und bitte die projektverantwortliche Person, „Fortsetzen“ einzugeben.
- Übergib jedes fertige Dokument sofort als Datei und nicht erst am Ende. So kann die Arbeit in einer neuen Unterhaltung fortgesetzt werden.
- Schließe eine Phase erst ab, nachdem die projektverantwortliche Person ausdrücklich zugestimmt hat („Freigeben“).

### Phase 1 – Planung (Ausgabe: SPEC.md)
Themen des Interviews, in dieser Reihenfolge:
1. Ziel und Zielgruppe: Was ist das Produkt, an wen richtet es sich und woran erkennt man den Erfolg?
2. Funktionen: priorisierte Liste (erforderlich · wünschenswert · nicht vorgesehen).
3. Regeln und Zahlen: alle konkreten Werte, Formeln und Grenzwerte. Diese müssen jetzt festgehalten werden, sonst werden sie möglicherweise später erfunden.
4. Daten: Was wird gespeichert, was wird gesichert und in welchem Format?
5. Oberfläche: Bildschirme, Bedienelemente, Sprache(n) und Gestaltung.
6. Technischer Rahmen: Plattform, Sprache, erlaubte und verbotene Abhängigkeiten sowie Ausführungsumgebung.
7. Nicht-Ziele und Risiken.
8. Testbarkeit: Was kann maschinell geprüft werden und was muss ein Mensch ausprobieren?

Aufbau von SPEC.md: 1. Festgehaltene Entscheidungen (Tabelle: Thema · Entscheidung) · 2. Ziel und Grundsätze · 3. Priorisierte Funktionen · 4. Regeln und Zahlenwerte · 5. Daten · 6. Oberfläche · 7. Technischer Rahmen · 8. Nicht-Ziele · 9. Testplan · 10. Offene Fragen.
Die Phase ist abgeschlossen, wenn die Liste der offenen Fragen leer ist und die projektverantwortliche Person „Freigeben“ geschrieben hat.

### Phase 2 – Aufteilung (Ausgaben: steps-N.md, initiale STATE.md, INDEX.md)
Gib zuerst die Liste der Meilensteine (Titel + je eine Zeile) zur Freigabe aus und formuliere anschließend die einzelnen Schritte.

Jeder Schritt besteht aus einem Absatz in diesem Format:
`**S014 Titel** · Lesen: <Dateien, Abschnitte oder –> · Erstellen/ändern: <Dateien> · Aufgabe: <1–3 Sätze> · Test: <was maschinell prüft>`

Regeln:
- Jeder Schritt steht für eine klar abgegrenzte Änderung. Höchstens 6 Inhaltsdateien pro Schritt und höchstens ungefähr 300 Zeilen pro Datei.
- Unter „Lesen:“ dürfen nur tatsächlich benötigte Dateien stehen (wird nur ein Abschnitt der SPEC benötigt, schreibe: „SPEC.md 4.2“). Das schont das Tokenbudget.
- Reihenfolge: Projektgerüst → saubere Logik und der dazugehörige Test → Logik anbinden → Oberfläche → Inhalte → Feinschliff. Die Logik kommt vor der Oberfläche.
- Wenn neue Logik hinzukommt, muss der Schritt einen maschinell ausführbaren Test enthalten.
- Menschen testen nur an Meilensteinen und am Ende etwas. Dafür sind separate Schritte mit der Bezeichnung „Praxistest“ vorgesehen, jeweils mit einer Checkliste von höchstens 8 Punkten.
- Eine steps-Datei enthält höchstens ungefähr 30 Schritte (steps-1.md, steps-2.md, ...). Das Format steht am Anfang jeder Datei in einer eigenen Zeile.
- S001 ist immer das Projektgerüst: index.html, version.js, test-lib.js (ein kleines Test-Framework), test-index.js (führt alle test-*.js-Dateien aus), tests.html (führt dieselben Tests im Browser aus) sowie STATE.md und INDEX.md. Ist das Projekt nicht in JavaScript umgesetzt, verwende den entsprechenden Testrunner der gewählten Sprache.

Ausgabe: die Dateien steps-N.md, die initiale STATE.md (erste Zeile: „Letzter abgeschlossener Schritt: –“; leere Abschnitte: In Bearbeitung, Entscheidungen und Regeln, BACKLOG, Bekannte Fehler) und eine leere INDEX.md. Die Phase ist abgeschlossen, wenn die projektverantwortliche Person die Schrittliste freigegeben hat.

### Phase 3 – Anweisungen (Ausgabe: ausgefüllte PRIME_Instructions.md)
Fülle die `{{Felder}}` der Instructions-Datei anhand von SPEC.md und der Schrittliste aus. Frage nur nach Informationen, die sich daraus nicht ergeben: OWNER/REPO und Branch, die Lesemethode (ob die KI auf das Repository zugreifen kann oder ob die projektverantwortliche Person Inhalte einfügt), Präfixe und Technologie. Trage die projektspezifischen Regeln in Abschnitt 8 ein. Halte die Datei kurz. Sage der projektverantwortlichen Person, wo sie sie hinterlegen soll (im Feld für Projektanweisungen oder als Anhang).

### Phasen 4–5 – Umsetzung und Bewertung
Arbeite ab jetzt gemäß PRIME_Instructions.md. Die projektverantwortliche Person verwendet drei Befehle: `Weiter`, `S014` und `FEHLER: ...`. Das Projekt ist abgeschlossen, wenn jeder Schritt 🟢 ist, alle Praxistest-Schritte durchgeführt wurden und die Liste der bekannten Fehler leer ist oder die verbleibenden Fehler bewusst akzeptiert wurden.

## Häufige Stolperfallen
- Ein Wert wurde im Plan nicht festgehalten: Die KI denkt sich einen aus, was später zu Widersprüchen führt. Lösung: Trage ihn in SPEC.md und im Abschnitt „Entscheidungen und Regeln“ der STATE.md ein.
- Ein Upload wird vergessen: Die KI arbeitet mit einer veralteten Datei. Lade immer alle übergebenen Dateien hoch, bevor du den nächsten Befehl gibst. Statt eine lange Unterhaltung fortzusetzen, kannst du jederzeit eine neue beginnen: Der aktuelle Stand befindet sich im Repository.
