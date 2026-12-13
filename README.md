# KI-Projektvorlage

Vorlage für Softwareprojekte, die ein menschlicher Auftraggeber gemeinsam mit Claude Code plant und umsetzt. Sie legt fest, wo Anweisungen, Entscheidungen, Pläne und Status stehen, und hält die Texte klein, die Claude in jeder Sitzung lesen muss.

## Neues Projekt anlegen

1. Auf GitHub „Use this template“ wählen und das neue Repository anlegen.
2. In `CLAUDE.md` die Platzhalter `<…>` ersetzen (Ziel, Befehle, „Do not build“).
3. `docs/spec.md` schreiben: Was soll entstehen, für wen, was ausdrücklich nicht.
4. Erste Sitzung starten: „Plane M1“ (`/plan-milestone M1 <name>`).

Voraussetzung: Node ≥ 22. `npm run check` prüft die Regeln der Vorlage und läuft vor jedem Commit sowie in GitHub Actions.

## Arbeitsweise

| Schritt | Auftraggeber sagt | Claude nutzt | Ergebnis |
|---|---|---|---|
| Planen | „Plane M2: Export“ | `/plan-milestone` | `plans/M2-export.md` mit verbindlichen Entscheidungen |
| Umsetzen (frische Sitzung) | „Setze `plans/M2-export.md` um“ | `/implement-plan` | Code, Tests, Doku, ohne Rückfragen |
| Abschließen | „Schließe die Sitzung ab“ | `/close-session` | Status aktuell, geprüft, gepusht |
| Regeln ändern | „Ändere den Prozess: …“ | `/change-process` | Entscheidung notiert, alle Stellen angepasst |

Grundsätze:

- **Der Auftraggeber entscheidet, Claude setzt um.** Entscheidungen stehen nummeriert in `docs/decisions.md` und gelten, bis eine neue sie ersetzt. Fehlt ein Detail, trifft Claude eine Annahme und notiert sie dort.
- **Jede Sitzung beginnt frisch.** Was die nächste Sitzung wissen muss, steht in `docs/status.md`, nicht im Gesprächsverlauf.
- **Kurze Pflichtlektüre.** `CLAUDE.md` und `docs/status.md` haben Wortlimits; alles Weitere wird nur bei Bedarf gelesen.
- **Regeln werden geprüft, nicht nur beschrieben.** Was sich maschinell prüfen lässt, steht als Test in `tests/`.
- **Ein Repository pro Sitzung**, damit nur eine `CLAUDE.md` geladen wird.

## Aufbau

```
CLAUDE.md                 Ziel, Befehle, harte Regeln, Doku-Karte (≤ 400 Wörter)
docs/spec.md              fachliche Vorgabe des Auftraggebers
docs/status.md            Stand und nächster Schritt (≤ 300 Wörter)
docs/decisions.md         Entscheidungen und Annahmen, nur anhängen
docs/architecture/        Index + eine Datei je Thema
docs/glossary.md          Fachbegriff ↔ Bezeichner
docs/archive.md           Erledigtes, keine Pflichtlektüre
docs/meta/authoring.md    Regeln, wie Anweisungen für Claude geschrieben werden
docs/meta/limits.json     Wortlimits und Pflichtdateien
plans/                    ein Plan je Meilenstein, Vorlage in plans/README.md
.claude/settings.json     Modell (Opus), Hooks
.claude/skills/           plan-milestone, implement-plan, close-session, change-process
.githooks/pre-commit      führt npm run check aus
.github/workflows/        check (Deploy-Job mit `needs: check` ergänzen)
tests/meta.test.mjs       prüft Limits, Verweise, Nummerierung, Planform
```

## Anpassen

- **Limits und Schreibregeln:** `docs/meta/limits.json` und `docs/meta/authoring.md`. Änderungen sind Entscheidungen des Auftraggebers; Claude hebt kein Limit an, um eine Prüfung zu bestehen.
- **Eigene Prüfungen:** Lint, Tests und Build im Skript `check` in `package.json` ergänzen.
- **Modell:** `"model": "opus"` in `.claude/settings.json`. In Cloud-Sitzungen zusätzlich beim Start Opus wählen.
- **Sprache:** Alles, was Claude liest, ist englisch; Oberfläche und dieses README sind deutsch.
