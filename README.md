# KI-Projektvorlage

Vorlage für Softwareprojekte, die ein Mensch (der **Auftraggeber**) gemeinsam mit [Claude Code](https://claude.com/claude-code) plant und umsetzt. Du arbeitest dabei **nur im Gespräch mit Claude**: Du beschreibst, entscheidest und prüfst das Ergebnis; Code, Dokumentation und Regeln schreibt Claude. Die Vorlage enthält keinen Anwendungscode, sondern einen erprobten Arbeitsablauf:

- feste Orte für Spezifikation, Entscheidungen, Pläne und Projektstand,
- Skills (`/start-project`, `/plan-milestone`, `/implement-plan`, `/close-session`, `/change-process`), die Claude durch jeden Schritt führen,
- automatische Prüfungen, die verhindern, dass die Anweisungen für Claude mit der Zeit ausufern oder veralten.

Gedacht ist die Vorlage für die Arbeit in einem **Claude-Projekt**: ein Projekt-Chat, in dem du mit Claude sprichst, und für jede Aufgabe ein eigener Thread, den Claude selbst anlegt. Jeder Thread startet ohne Vorwissen, findet aber im Repository in wenigen hundert Wörtern alles Nötige.

## Für wen?

- Du möchtest ein eigenes Softwareprojekt mit Claude umsetzen und dabei Ziel, Umfang und Oberfläche selbst bestimmen – ohne selbst zu programmieren.
- Du willst, dass Entscheidungen und Stand im Repository stehen und nicht im Chatverlauf verloren gehen.
- Du arbeitest auf Deutsch: Spezifikation, README und Oberfläche sind deutsch, alles, was Claude intern liest, ist englisch (anders gewünscht? siehe [Anpassen](#anpassen)).

## Voraussetzungen

- Ein Zugang zu [Claude](https://claude.ai) mit Claude Code im Web
- Ein GitHub-Konto, mit Claude verbunden

Node.js, Git und Tests laufen in Claudes eigener Umgebung; auf deinem Rechner brauchst du nichts zu installieren.

## Schnellstart

1. **Repository anlegen:** Auf GitHub bei dieser Vorlage „Use this template“ wählen und dem neuen Repository einen Namen geben.
2. **Claude-Projekt anlegen** und das neue Repository in den Projekteinstellungen hinzufügen.
3. **Im Projekt-Chat die Idee erzählen**, in eigenen Worten:
   > Ich möchte … bauen. Lass uns das Projekt mit `/start-project` aufsetzen.

   Claude geht mit dir Zweck, Funktionen, Abgrenzung, Plattform, Technik und Ausbaustufen durch – eine Runde nach der anderen, mit Vorschlägen, sodass kurze Antworten genügen. Dabei fragt es auch, ob das Projekt auf GitHub Pages veröffentlicht wird und ob Claude direkt auf `main` oder über Pull Requests arbeiten soll.
4. **Spezifikation lesen und freigeben.** Claude zeigt dir eine Zusammenfassung; Änderungswünsche sagst du einfach im Chat.
5. **Ersten Meilenstein planen:** „Plane M1“. Bei Oberflächen zeigt Claude zuerst Mockups, die du freigibst.
6. **Umsetzen lassen:** „Setze M1 um“. Claude startet dafür einen eigenen Thread, setzt den Plan ohne Rückfragen um und meldet sich mit dem Ergebnis.

Danach wiederholen sich Planen und Umsetzen für jeden weiteren Meilenstein.

## Arbeitsweise

| Schritt | Du sagst im Projekt-Chat | Claude nutzt | Ergebnis |
|---|---|---|---|
| Starten (einmalig) | „Ich möchte … bauen“ | `/start-project` | Spezifikation, Regeln für Claude, Meilensteine |
| Planen | „Plane M2: Export“ | `/plan-milestone` | Plan mit verbindlichen Entscheidungen, bei Oberflächen mit Mockups |
| Umsetzen | „Setze M2 um“ | `/implement-plan` in einem neuen Thread | Code, Tests, Doku – ohne Rückfragen, mit abschließendem Review |
| Abschließen | (macht Claude selbst) | `/close-session` | Status aktuell, geprüft, committet, gepusht |
| Ablauf ändern | „Ändere den Prozess: …“ | `/change-process` | Entscheidung notiert, alle Stellen angepasst |
| Idee festhalten | „Notiere als Idee: …“ | – | neue Zeile in der Meilensteinliste |
| Lessons Learned (immer zuletzt) | „Lass uns über Lessons Learned reden“ | Meilenstein `LL` | Ablauf mit der Vorlage verglichen, Verbesserungen zurückgeführt |

Wo das Projekt steht, fragst du einfach: „Wie ist der Stand?“ – Claude antwortet aus der Meilensteinliste.

Planen und Umsetzen laufen bewusst getrennt: Der Plan muss so vollständig sein, dass ein Thread ohne Vorwissen ihn umsetzen kann.

### Lessons Learned

Der letzte Meilenstein ist immer `LL`. Fällt während der Entwicklung auf, dass am Ablauf etwas hakt oder fehlt, notiert Claude es sofort als Punkt für diesen Meilenstein – du kannst auch selbst sagen: „Merk dir für Lessons Learned: …“. Im Meilenstein `LL` werden die Punkte besprochen und Verbesserungen in diese Vorlage übernommen.

### Projektgedächtnis und Projektdateien

Auch im Claude-Projekt gilt: Alles Verbindliche – Entscheidungen, Pläne, Mockups, Stand – steht im Repository, denn nur das erreicht jeden Thread. Das Projektgedächtnis enthält höchstens Verweise dorthin, Projektdateien dienen nur dem Austausch (Entwürfe, Screenshots zum Anschauen).

### Ohne Claude-Projekt

Die Vorlage funktioniert auch mit einzelnen Sitzungen (CLI, Desktop, IDE). Dann startest du für jeden Meilenstein selbst eine neue Sitzung und sagst dort „Setze `plans/M1-….md` um“; ein Hook aktiviert beim ersten Start die Prüfung vor jedem Commit.

## Grundsätze

- **Der Auftraggeber entscheidet, Claude setzt um.** Jede Entscheidung steht als eigene Datei mit Kontext, Begründung und verworfenen Alternativen im Repository und gilt, bis eine neue sie ersetzt. Fehlt ein Detail, trifft Claude eine Annahme und hält sie fest – du kannst sie später kippen: „Ändere Annahme 0023: …“.
- **Du arbeitest nur mit Claude.** Änderungen an Code, Doku oder Regeln wünschst du dir im Chat; Claude hält dabei alle betroffenen Stellen konsistent.
- **Jeder Thread beginnt frisch.** Was der nächste wissen muss, steht im Repository, nicht im Gesprächsverlauf.
- **Eine Arbeitsliste.** Die Meilensteintabelle ist die einzige Liste; jede Idee bekommt eine Zeile.
- **Kurze Pflichtlektüre.** Was Claude immer liest, hat Wortlimits; alles Weitere liest Claude nur bei Bedarf.
- **Regeln werden geprüft, nicht nur beschrieben.** Was sich maschinell prüfen lässt, ist ein Test.
- **Ein Repository je Projekt**, damit Claude nur eine `CLAUDE.md` lädt.

## Aufbau

Zum Nachschlagen – bearbeiten musst du keine dieser Dateien selbst.

```
CLAUDE.md                 Ziel, Befehle, harte Regeln, Doku-Karte (≤ 400 Wörter)
docs/spec.md              fachliche Vorgabe des Auftraggebers (deutsch)
docs/status.md            Meilensteine (einzige Arbeitsliste) und Stand (≤ 300 Wörter)
docs/lessons-learned.md   Agenda für den letzten Meilenstein LL
docs/decisions/           eine Datei je Entscheidung/Annahme + Index (README.md)
docs/architecture/        Index + eine Datei je Thema
docs/glossary.md          Fachbegriff ↔ Bezeichner ↔ Oberflächentext
docs/archive.md           Erledigtes, keine Pflichtlektüre
docs/meta/authoring.md    Regeln, wie Anweisungen für Claude geschrieben werden
docs/meta/limits.json     Wortlimits und Pflichtdateien
docs/meta/github-pages.md Deploy-Job für GitHub-Pages-Projekte
plans/                    ein Plan je Meilenstein (+ Mx-mockups/), Vorlage in plans/README.md
.claude/settings.json     Modell (Opus), SessionStart-Hook
.claude/skills/           start-project, plan-milestone, implement-plan, close-session, change-process
.githooks/pre-commit      führt npm run check aus
.github/workflows/        CI: check (Pages-Projekte: Deploy-Job ergänzen)
tests/meta.test.mjs       prüft Limits, Verweise, Nummerierung, Planform, Platzhalter
```

## Was `npm run check` prüft

- Pflichtdateien sind vorhanden, Wortlimits werden eingehalten.
- Alle in `CLAUDE.md` genannten Pfade und Skills existieren.
- `CLAUDE.md` enthält keinen Projektstand.
- Entscheidungen sind lückenlos nummeriert, vollständig gegliedert und stehen mit aktuellem Status im Index.
- Meilensteine stehen genau einmal in `docs/status.md`, `LL` steht zuletzt, verlinkte Pläne existieren und folgen der Vorlage.
- `docs/status.md` hat nur die Abschnitte „Milestones“ und „Now“, `CLAUDE.md` behält seine Abschnitte.
- Skills haben Namen und Beschreibung.
- Nach dem Projektstart sind keine `<Platzhalter>` mehr in `CLAUDE.md`.

Eigene Prüfungen (Lint, Tests, Build) nimmt Claude beim Aufsetzen des Projekts in `npm run check` auf.

## Anpassen

Auch Anpassungen sagst du Claude im Projekt-Chat; es ändert alle betroffenen Stellen über `/change-process` und notiert die Entscheidung. Beispiele:

- **Sprache:**
  > Ändere den Prozess: Oberfläche, README und Spezifikation sollen ab jetzt Englisch sein.
- **Wortlimits:**
  > Ändere den Prozess: `CLAUDE.md` darf 500 Wörter haben.

  Claude hebt ein Limit nie von sich aus an, um eine Prüfung zu bestehen.
- **Modell:** Die Vorlage ist auf Claude Opus eingestellt. Ein anderes Modell? „Ändere den Prozess: Entwickle mit Sonnet.“
- **Ablauf:**
  > Ändere den Prozess: Nach jedem Meilenstein soll Claude mir drei Screenshots zeigen.

## Lizenz

[0BSD](LICENSE) – frei nutzbar, ohne Namensnennung. Für dein eigenes Projekt sagst du Claude, welche Lizenz gelten soll, zum Beispiel: „Stelle die Lizenz auf MIT um.“
