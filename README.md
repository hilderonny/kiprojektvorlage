# KI-Projektvorlage

Vorlage für Softwareprojekte, die ein menschlicher Auftraggeber gemeinsam mit Claude Code plant und umsetzt. Sie legt fest, wo Anweisungen, Entscheidungen, Pläne und Status stehen, und hält die Texte klein, die Claude in jeder Sitzung lesen muss.

## Neues Projekt anlegen

1. Auf GitHub „Use this template“ wählen und das neue Repository anlegen.
2. Erste Sitzung starten und die Idee in eigenen Worten beschreiben („Ich möchte … bauen“). Claude fragt nach, macht Vorschläge, strukturiert das Vorhaben und schreibt daraus `docs/spec.md` sowie die Platzhalter in `CLAUDE.md` (`/start-project`).
3. Spezifikation lesen und freigeben, dann: „Plane M1“ (`/plan-milestone M1 <name>`).

Voraussetzung: Node ≥ 22. `npm run check` prüft die Regeln der Vorlage und läuft vor jedem Commit sowie in GitHub Actions.

## Arbeitsweise

| Schritt | Auftraggeber sagt | Claude nutzt | Ergebnis |
|---|---|---|---|
| Starten (einmalig) | „Ich möchte … bauen“ | `/start-project` | `docs/spec.md`, ausgefüllte `CLAUDE.md`, Meilensteine |
| Planen | „Plane M2: Export“ | `/plan-milestone` | `plans/M2-export.md` mit verbindlichen Entscheidungen |
| Umsetzen (frische Sitzung) | „Setze `plans/M2-export.md` um“ | `/implement-plan` | Code, Tests, Doku, ohne Rückfragen |
| Abschließen | „Schließe die Sitzung ab“ | `/close-session` | Status aktuell, geprüft, gepusht |
| Regeln ändern | „Ändere den Prozess: …“ | `/change-process` | Entscheidung notiert, alle Stellen angepasst |

Grundsätze:

- **Der Auftraggeber entscheidet, Claude setzt um.** Jede Entscheidung steht als eigene Datei mit Kontext, Begründung und verworfenen Alternativen in `docs/decisions/` und gilt, bis eine neue sie ersetzt. Fehlt ein Detail, trifft Claude eine Annahme und legt sie dort mit Status `assumption` ab.
- **Jede Sitzung beginnt frisch.** Was die nächste Sitzung wissen muss, steht in `docs/status.md`, nicht im Gesprächsverlauf.
- **Kurze Pflichtlektüre.** `CLAUDE.md` und `docs/status.md` haben Wortlimits; alles Weitere wird nur bei Bedarf gelesen.
- **Regeln werden geprüft, nicht nur beschrieben.** Was sich maschinell prüfen lässt, steht als Test in `tests/`.
- **Ein Repository pro Sitzung**, damit nur eine `CLAUDE.md` geladen wird.

## Aufbau

```
CLAUDE.md                 Ziel, Befehle, harte Regeln, Doku-Karte (≤ 400 Wörter)
docs/spec.md              fachliche Vorgabe des Auftraggebers
docs/status.md            Stand und nächster Schritt (≤ 300 Wörter)
docs/decisions/           eine Datei je Entscheidung/Annahme + Index (README.md)
docs/architecture/        Index + eine Datei je Thema
docs/glossary.md          Fachbegriff ↔ Bezeichner
docs/archive.md           Erledigtes, keine Pflichtlektüre
docs/meta/authoring.md    Regeln, wie Anweisungen für Claude geschrieben werden
docs/meta/limits.json     Wortlimits und Pflichtdateien
plans/                    ein Plan je Meilenstein, Vorlage in plans/README.md
.claude/settings.json     Modell (Opus), Hooks
.claude/skills/           start-project, plan-milestone, implement-plan, close-session, change-process
.githooks/pre-commit      führt npm run check aus
.github/workflows/        check (Deploy-Job mit `needs: check` ergänzen)
tests/meta.test.mjs       prüft Limits, Verweise, Nummerierung, Planform
```

## Anpassen

- **Limits und Schreibregeln:** `docs/meta/limits.json` und `docs/meta/authoring.md`. Änderungen sind Entscheidungen des Auftraggebers; Claude hebt kein Limit an, um eine Prüfung zu bestehen.
- **Eigene Prüfungen:** Lint, Tests und Build im Skript `check` in `package.json` ergänzen.
- **Modell:** `"model": "opus"` in `.claude/settings.json`. In Cloud-Sitzungen zusätzlich beim Start Opus wählen.
- **Sprache:** Alles, was Claude liest, ist englisch; Oberfläche und dieses README sind deutsch.
