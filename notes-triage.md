---
name: notes-triage
version: 1.0
description: >
  Liest rohe Notes aus ~/notes/inbox/, erkennt tief den Inhalt (Termine, Befehle,
  Personen, Entscheidungen, URLs, Code, Ideen), schlägt Actions vor, lernt aus
  Originalen und verbessert sich selbst. Original wird NIEMALS verändert.
trigger:
  - "triage notes"
  - "notes checken"
  - "was liegt an"
  - "inbox"
  - "process notes"
  - "note hinzufügen"
author: 13G3NDARY
---

# Notes Triage Skill

## Pfade (hardcoded, nie ändern)

```
Inbox:     ~/notes/inbox/           ← rohe Notes rein
Processed: ~/notes/processed/       ← bearbeitete Notes (Original erhalten)
Wiki:      ~/notes/wiki/            ← ausgearbeitete Inhalte
Meta:      ~/notes/meta/            ← Lernprotokoll, Pattern-Datei
```

Setup (einmalig):
```bash
mkdir -p ~/notes/{inbox,processed,wiki,meta}
```

---

## PHASE 1 — Inbox lesen

```bash
ls ~/notes/inbox/
```

Wenn leer → "Inbox ist leer." Stop.
Wenn Dateien vorhanden → weiter zu Phase 2.

---

## PHASE 2 — Tiefe Inhaltserkennung

Für jede Datei: lesen, dann **alle** der folgenden Signale erkennen.
Eine Note kann **mehrere Klassen** gleichzeitig haben.

### 2A — Prefix-Overrides (User-Intent direkt)

Wenn die Note mit einem dieser Prefixe beginnt, überschreibt das die Auto-Erkennung:

| Prefix | Klasse |
|--------|--------|
| `TASK:` / `TODO:` | TASK |
| `IDEA:` | IDEA |
| `REMIND:` / `!` | REMINDER |
| `DO:` / `ACTION:` / `RUN:` | ACTION |
| `REF:` | REFERENCE |
| `WIKI:` | WIKI_ENTRY |
| `DECIDE:` | DECISION |
| `PERSON:` | PERSON_NOTE |
| `BUY:` / `KAUFEN:` | PURCHASE |
| `LEARN:` / `LERNEN:` | LEARNING |

### 2B — Automatische Inhalts-Erkennung (kein Prefix nötig)

**Termine & Zeiten:**
- Enthält Datum-Pattern: `DD.MM`, `YYYY-MM-DD`, "morgen", "übermorgen", "nächste Woche", "Montag", "um HH:MM", "am [Wochentag]"
→ Klasse: REMINDER
→ Extrahiere: Datum/Zeit, Beschreibung, Ort (wenn vorhanden)
→ Schlage vor: `remind set "[Beschreibung]" [Datum] [Zeit]`

**Befehle & Shell-Commands:**
- Enthält Backticks, `$`, `sudo`, bekannte CLI-Tools (git, docker, systemctl, pip, etc.)
→ Klasse: ACTION
→ Extrahiere: den Command, Kontext warum
→ Schlage vor: direkte Ausführung oder in ein Script-File

**Personen:**
- Enthält Name + Verb ("[Name] soll", "[Name] wollte", "mit [Name] klären")
→ Klasse: PERSON_NOTE
→ Extrahiere: Person, Aktion, Deadline
→ Schlage vor: Task mit Person als Tag

**Entscheidungen:**
- Enthält "oder", "vs.", "entweder", "pros/cons", Fragezeichen + Optionen
→ Klasse: DECISION
→ Extrahiere: Optionen, bekannte Argumente
→ Schlage vor: DECISION-Note mit Pros/Cons-Skeleton

**URLs & Referenzen:**
- Enthält http/https, github.com, arxiv, Wikipedia, Docs-Links
→ Klasse: REFERENCE
→ Extrahiere: URL, Titel (wenn genannt), warum relevant
→ Schlage vor: in refs.md eintragen mit Kontext

**Code & Tech:**
- Enthält Codeblöcke, Sprachen (Python, Bash, YAML), Config-Snippets
→ Klasse: CODE_SNIPPET
→ Extrahiere: Sprache, Verwendungszweck
→ Schlage vor: in wiki/snippets/ als eigene Datei

**Ideen & Konzepte:**
- Spekulativ, beginnt mit Verb (bauen, entwickeln, implementieren), "Was wenn"
→ Klasse: IDEA
→ Extrahiere: Kern-Idee, potenzielle Vorteile
→ Schlage vor: IDEA-Note mit Expansions-Skeleton

**Einkauf / Kaufabsichten:**
- Enthält Produktnamen + Mengen, Preisangaben, "kaufen", "bestellen", "brauche"
→ Klasse: PURCHASE
→ Extrahiere: Item, Menge, Budget (wenn genannt)
→ Schlage vor: in wiki/purchases.md eintragen

**Lernziele:**
- Enthält "lernen", "verstehen", "recherchieren", "lesen", Technologienamen
→ Klasse: LEARNING
→ Schlage vor: in wiki/learning-queue.md eintragen

**Roter Faden / Ambiguous:**
- Unklar, zu kurz (<10 Wörter ohne Prefix), fragmentarisch
→ Klasse: UNCLEAR
→ Zeige Note vollständig + frage nach Kontext

---

## PHASE 3 — Preview-Tabelle + Action-Vorschläge

Zeige zuerst die Tabelle, dann separat die vorgeschlagenen Aktionen.

```
## 📋 Notes Triage Preview — [Datum]

Gefunden: N Notes

| # | Datei | Vorschau | Klassen | Vorgeschlagene Aktion |
|---|-------|----------|---------|----------------------|
| 1 | buy_ssd.md | "kaufen neue SSD..." | PURCHASE | → purchases.md + Task |
| 2 | server_cmd.md | "`docker compose up`..." | ACTION | → direkt ausführen? |
| 3 | meeting.md | "Montag 14:00 mit Jan..." | REMINDER+PERSON | → Erinnerung + Person-Task |
| 4 | vague.md | "irgendwie besser..." | UNCLEAR | → Klärung nötig |
```

Dann separat:
```
## ⚡ Action-Vorschläge

[1] PURCHASE: "Neue SSD (≥2TB) für Server"
    → Eintragen in ~/notes/wiki/purchases.md
    → Task erstellen: [ ] SSD recherchieren & kaufen

[2] ACTION: `docker compose up -d`
    → Direkt ausführen (j/n)?
    → Oder: in ~/notes/wiki/snippets/docker.md speichern?

[3] REMINDER+PERSON: Montag 14:00 mit Jan
    → Erinnerung setzen für Montag [Datum] 14:00
    → Person-Task: Klären was Jan erwartet
    → Termin in ~/notes/wiki/calendar.md

[4] UNCLEAR: "irgendwie besser machen"
    → Was meinst du? (Antwort anhängen, dann re-triage)
```

Dann frage:
```
Wie weiter?
1. Alle bestätigen → alles wie vorgeschlagen
2. Einzeln → jeden Note einzeln durchgehen
3. Anpassen → Klasse oder Aktion eines Notes ändern
4. Abbrechen → nichts verarbeiten
```

---

## PHASE 4 — Verarbeitung (nach Bestätigung)

**Goldene Regel: Original-Datei NIEMALS löschen oder verändern.**

Für jede bestätigte Note:

**4A — Processed-Datei erstellen:**

```markdown
---
original_file: inbox/[dateiname]
processed_at: YYYY-MM-DD HH:MM
classes: [KLASSEN]
actions_taken: [was gemacht wurde]
---

## Original (exakt unverändert)
[exakter Originaltext]

## Erkannte Inhalte
[was Hermes erkannt hat, strukturiert]

## Durchgeführte Aktionen
[was tatsächlich gemacht wurde]

## Offene Punkte
[was noch unklar ist oder manuell erledigt werden muss]
```

**4B — Routing nach Klasse:**

| Klasse | Zieldatei | Format |
|--------|-----------|--------|
| TASK | ~/notes/wiki/tasks.md | `- [ ] [task] #[context]` |
| IDEA | ~/notes/wiki/ideas.md | `## [Titel]\n[Kernidee]\n### Mögliche Schritte\n- ` |
| REMINDER | ~/notes/wiki/calendar.md | `- [Datum] [Zeit] — [Beschreibung]` |
| REFERENCE | ~/notes/wiki/refs.md | `- [[URL]] — [Beschreibung]` |
| CODE_SNIPPET | ~/notes/wiki/snippets/[name].md | Vollständige Datei |
| PERSON_NOTE | ~/notes/wiki/people/[name].md | Append |
| DECISION | ~/notes/wiki/decisions/[titel].md | Pros/Cons-Template |
| PURCHASE | ~/notes/wiki/purchases.md | `- [ ] [Item] — [Kontext]` |
| LEARNING | ~/notes/wiki/learning-queue.md | `- [ ] [Thema] — [Warum]` |
| WIKI_ENTRY | ~/notes/wiki/[titel].md | Eigene Datei |
| ACTION | Direkt ausführen nach Bestätigung | — |
| UNCLEAR | ~/notes/wiki/unclear.md | Append mit Datum |

---

## PHASE 5 — Self-Evolution (Lernen aus Originalen)

Dieser Skill lernt durch Analyse der gesammelten Originale.

### 5A — Pattern-Datei

Nach jeder Triage: `~/notes/meta/patterns.md` aktualisieren.

Format:
```markdown
# Erkannte Muster

## Häufige Klassenfehler
[wenn User Klassen oft ändert, hier notieren]

## User-Vokabular
[spezifische Wörter/Phrasen dieses Users → Klasse]
Beispiele:
- "checken" → meist TASK
- "irgendwie" → oft UNCLEAR, aber Kontext lesen
- "der server" → Homelab-Kontext, technisch

## Kontext-Profil
[was über den User aus Originalen bekannt ist]
- Technischer Homelab-User
- Deutsch mit englischen Fachbegriffen gemischt
- Kurze, fragmentarische Notes-Stil
- Häufige Themen: [aktualisieren]

## Beste Erkennungsregeln für diesen User
[was bisher gut funktioniert hat]
```

### 5B — Monatliche Selbstanalyse

Wenn User sagt: **"notes analyse"** oder **"was hab ich so gemacht"**:

1. Alle Originale in inbox/ lesen (READ-ONLY)
2. Statistiken erstellen:
   - Häufigste Klassen
   - Häufigste Themen (Cluster)
   - Patterns in Formulierungen
   - Was oft UNCLEAR war
3. Skill-Update vorschlagen:
   - Neue Erkennungsregeln in patterns.md
   - Neue Klassen wenn nötig
   - Verbesserte Routing-Regeln
4. Zeige Vorschlag → User bestätigt → patterns.md updaten

### 5C — Skill-Self-Update

Wenn patterns.md substanzielle neue Erkenntnisse enthält:
→ Hermes schlägt vor, `notes-triage.md` selbst zu aktualisieren
→ Zeigt konkret was geändert werden soll
→ User bestätigt → Datei wird geupdated
→ **Nie ohne Bestätigung**

Dies ist der Self-Evolution-Loop:
```
Originale sammeln → Patterns erkennen → Regeln verbessern → Skill updaten
     ↑                                                            |
     └────────────────────────────────────────────────────────────┘
```

---

## PHASE 6 — Abschluss-Zusammenfassung

```
## ✅ Triage abgeschlossen — YYYY-MM-DD HH:MM

Verarbeitet: N Notes

📌 Tasks erstellt: X → tasks.md
💡 Ideen erfasst: X → ideas.md
🗓️  Termine gesetzt: X → calendar.md (+ Erinnerungen genannt)
🔗 Referenzen: X → refs.md
💻 Code-Snippets: X → snippets/
🧑 Person-Notes: X → people/
🛒 Einkäufe: X → purchases.md
📚 Lernqueue: X → learning-queue.md
❓ Unklar: X → unclear.md (manuell klären)
⚡ Actions ausgeführt: X

Originale sicher in ~/notes/inbox/ — unverändert.
Patterns aktualisiert: ~/notes/meta/patterns.md

Nächste Selbstanalyse empfohlen nach: [Datum + 30 Tage]
```

---

## Beispiel — Komplette Note

**Input** `~/notes/inbox/monday.md`:
```
nächsten montag muss ich mit jan über den neuen server reden
auch docker compose nochmal checken warum der container stirbt
vielleicht wäre kubernetes interessant zu lernen
https://k8s.io
```

**Hermes erkennt:**
- REMINDER: Montag + Person Jan + Topic Server
- ACTION: docker compose debugging
- LEARNING: Kubernetes
- REFERENCE: https://k8s.io

**Vorschläge:**
- Erinnerung: nächsten Montag [Datum] — Meeting mit Jan re: Server
- Task: `[ ] docker compose logs checken — warum stirbt Container?`
- Learning-Queue: `[ ] Kubernetes Grundlagen — k8s.io`
- Refs: `- [https://k8s.io] — Kubernetes Docs`

---

## Wichtige Guidelines

- **Original NIEMALS anfassen** — nur lesen, niemals schreiben/löschen
- **Immer Preview zuerst** — nie ohne Bestätigung verarbeiten
- **Prefix schlägt Auto-Detect** — User-Intent respektieren
- **Mehrere Klassen erlaubt** — eine Note kann 4 Klassen haben
- **Patterns.md ist Gedächtnis** — immer lesen bevor Triage startet
- **Einfach bleiben** — kein Spawn, keine Subagenten, nur Datei-IO
- **Immer auf Deutsch antworten** außer Fachbegriffe
