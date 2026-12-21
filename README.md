# Study Skills

Zwei Agent-Skills zum aktiven Lernen direkt auf eigenen Vorlesungsunterlagen (Folien, Übungen, Skripte, Transkripte). Sie funktionieren in Claude Code und anderen Coding-Agents, die `SKILL.md`-Dateien laden (z.B. Codex, Cursor, Gemini CLI).

## Die zwei Skills

- **[`skills/learn/SKILL.md`](skills/learn/SKILL.md)** für neuen Stoff und Übungen. Zieht zuerst die Lernziele aus den Unterlagen, geht Konzept für Konzept mit offenen Fragen durch und gibt bei Fehlern gezielte Denkfragen statt der fertigen Lösung.
- **[`skills/repetieren/SKILL.md`](skills/repetieren/SKILL.md)** für Wiederholungsrunden im Kalt-Abruf. Prüft alle Lernziele ohne vorherige Zusammenfassung, merkt sich Lücken für eine verzögerte Schlussrunde und trennt ehrlich zwischen `sitzt` und `wacklig`.

## Wie das Setup funktioniert

Pro Modul liegt ein eigener Ordner mit den Unterlagen und einer einfachen `lernstand.md`:

```text
mein-modul/
├── lernstand.md
├── SW01/
│   ├── folien.pdf
│   ├── uebung.pdf
│   └── transkript.txt   # optional
└── SW02/
    └── ...
```

Eine fertige Vorlage liegt unter [`templates/lernstand.md`](templates/lernstand.md). Der Skill `repetieren` liest diese Datei am Start, richtet seine Tiefe an Prüfungsform und Hilfsmitteln aus und aktualisiert den Stand am Ende der Session.

## Installation

### Über die Skills CLI

```bash
npx skills add aheeb/study-skills
```

### Manuell für Claude Code

Beide Ordner entweder global in `~/.claude/skills/` oder projektspezifisch in `.claude/skills/` kopieren:

```bash
git clone https://github.com/aheeb/study-skills.git
cp -r study-skills/skills/learn study-skills/skills/repetieren ~/.claude/skills/
```

## Verwendung

Den Coding-Agent im jeweiligen Modulordner starten und direkt loslegen:

- Neuer Stoff: `Nutze den Skill learn und geh mit mir die Folien aus SW04 durch.`
- Übung: `Wir lösen SW04/uebung.pdf im learn-Modus. Gib mir erst Hinweise statt fertige Lösungen.`
- Repetition: `Repetiere SW01 bis SW03 mit mir.`

## Lizenz und Herkunft

- `skills/repetieren/SKILL.md` und `templates/lernstand.md`: MIT, siehe [`LICENSE`](LICENSE).
- `skills/learn/SKILL.md`: basiert auf Claudes Learning-Mode-Skill, ergänzt um den Abschnitt zu expliziten Lernzielen (`Learning objectives as the finish line`).
