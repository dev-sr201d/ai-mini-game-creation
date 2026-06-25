# KI-Mini-Game-Werkstatt

Dieses Repository enthält zwei Copilot-Prompts, mit denen Schülerinnen und Schüler in einem rund 30-minütigen Workshop gemeinsam mit der KI ein kleines, lustiges Browser-Spiel erfinden und bauen.

## Idee

Der Workshop führt in zwei Schritten von der Idee zum spielbaren Spiel:

1. **Spiel planen** – Aus einfachen Beispielen (Tier, Hobby, Sport, Farbe, Werkzeug) entsteht ein witziges Spielkonzept mit genau einer Spielszene.
2. **Spiel bauen** – Die KI setzt die geplanten Aufgaben um und erzeugt ein spielbares Browser-Spiel.

Alle Spiele laufen vollständig im Browser (HTML/CSS/JavaScript), ohne Server oder Datenbank, sind einspielerbasiert und schulgerecht.

## Die Prompts

- [`.github/prompts/create-game-plan.prompt.md`](.github/prompts/create-game-plan.prompt.md)
  Führt Schritt für Schritt durch die Spielidee und erstellt die Planungsdokumente:
  - `concept.md` – das lustige Spielkonzept (auf Deutsch)
  - `design.md` – das detaillierte Design (auf Englisch)
  - `development.md` – der Entwicklungsplan (auf Englisch)
  - `./backlog` – die nummerierten Aufgaben für den Bau (auf Englisch)

- [`.github/prompts/build-game.prompt.md`](.github/prompts/build-game.prompt.md)
  Baut auf Basis der Planungsdokumente und der Backlog-Aufgaben das eigentliche Spiel.

## Verwendung

1. **Planen:** Den Prompt `create-game-plan` im Copilot-Chat starten (z. B. über `/create-game-plan`). Die Fragen beantworten und die erzeugten Dokumente bestätigen. Die KI macht jeweils nur einen Schritt und wartet auf eure Rückmeldung.
2. **Bauen:** Anschließend den Prompt `build-game` starten (z. B. über `/build-game`). Die KI arbeitet die Backlog-Aufgaben der Reihe nach ab.
3. **Testen:** Nach der ersten Aufgabe das Spiel im Browser öffnen und ausprobieren. Danach werden – soweit die Zeit reicht – kleine Verbesserungen ergänzt.

## Empfohlenes Modell

Für beste Ergebnisse wird **GPT 5.4 oder neuer** empfohlen. Leistungsstärkere Modelle liefern zuverlässiger spielbaren Code in einem einzigen Durchlauf und reduzieren Nachkorrekturen.

## Wichtige Regeln

- Ziel ist ein kleines, spielbares Spiel mit **einer** Szene – lieber fertig als umfangreich.
- Steuerung nur über Tastatur und/oder Maus.
- Inhalte bleiben schulgerecht (keine Gewalt, keine unangemessenen Themen).
- Die Kommunikation mit den Teilnehmenden erfolgt auf Deutsch, der Code bleibt auf Englisch.
