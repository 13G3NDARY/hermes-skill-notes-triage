# hermes-skill-notes-triage

> Smart Notes Triage Skill für [Hermes Agent](https://github.com/NousResearch/hermes) / OpenClaw

Ein Hermes-Skill der rohe Notes liest, den Inhalt tief erkennt, Aktionen vorschlägt, und aus den Originalen lernt.

## Features

- **Tiefe Inhaltserkennung**: Termine, Befehle, Personen, URLs, Code, Entscheidungen, Ideen, Einkäufe
- **Original-Schutz**: Roh-Notes werden niemals verändert oder gelöscht
- **Action-Vorschläge**: Reminder, direkte Befehle, Tasks — alles wird zur Bestätigung angeboten
- **Self-Evolution**: Lernt aus gesammelten Originalen und verbessert eigene Erkennungsregeln
- **1 Datei**: Kein Python-Setup, keine Pfadprobleme, nur Markdown

## Setup

```bash
# Einmalig:
mkdir -p ~/notes/{inbox,processed,wiki,meta}

# Skill in Hermes installieren:
# Kopiere notes-triage.md in deinen Hermes Skills-Ordner
```

## Benutzung

```bash
# Note reinwerfen:
echo "TASK: deploy neuen hermes config" > ~/notes/inbox/deploy.md
nano ~/notes/inbox/random.md   # oder einfach Datei anlegen

# Hermes triggern:
# → "triage notes"
# → "notes checken"
# → "was liegt an"
# → "inbox"
```

## Trigger-Phrasen

| Phrase | Aktion |
|--------|--------|
| `triage notes` | Alle Notes im Inbox verarbeiten |
| `notes checken` | Wie oben |
| `was liegt an` | Wie oben |
| `inbox` | Zeigt nur Inbox-Inhalt ohne Verarbeitung |
| `notes analyse` | Monatliche Selbstanalyse + Pattern-Update |
| `was hab ich so gemacht` | Rückblick auf verarbeitete Notes |

## Ordnerstruktur

```
~/notes/
├── inbox/          ← rohe Notes rein (niemals angefasst)
├── processed/      ← bearbeitete Notes (Original + Verarbeitung)
├── wiki/           ← ausgearbeitete Inhalte
│   ├── tasks.md
│   ├── ideas.md
│   ├── calendar.md
│   ├── refs.md
│   ├── purchases.md
│   ├── learning-queue.md
│   ├── unclear.md
│   ├── snippets/
│   ├── people/
│   └── decisions/
└── meta/
    └── patterns.md  ← Self-Evolution Gedächtnis
```

## Self-Evolution Loop

```
Originale sammeln → Patterns erkennen → Regeln verbessern → Skill updaten
     ↑                                                            |
     └────────────────────────────────────────────────────────────┘
```

Nach jeder Triage aktualisiert Hermes `meta/patterns.md` mit neu erkannten Mustern.
Bei genug Daten schlägt Hermes vor, den Skill selbst zu verbessern — immer mit Bestätigung.

## Lizenz

MIT
