# Bootstrap – verbindlicher Auftrag an den initialisierenden Agenten

## Eingaben
Framework-Repository (dieses Repository), Zielrepository (bereits angelegt), optional Projektname, Vision und technische Vorgaben. Ohne Vision nicht erfinden: als OFFEN kennzeichnen. Standardbranch und Schreibrechte aus GitHub ermitteln, nicht raten.

## Ablauf
1. Quelle und Ziel eindeutig identifizieren; gleiches Repo ablehnen. Framework-Commit und VERSION ermitteln. Zielinhalt, Branch, AGENTS.md, bestehende Dokumentation und offene Issues prüfen. Fehlender Zugriff: konkret melden, nicht behaupten, Änderungen seien gespeichert.
2. Die Dateien `AGENTS.md`, `VERSION`, `framework/**` und `.github/ISSUE_TEMPLATE/gfw-*.md` sowie die PR-Vorlage übernehmen. `VERSION` ist Framework-Version; bei Kollision in einem bestehenden Projekt die Konflikte offenlegen und die Framework-Version stattdessen in project/config.md führen. `README.md` und `BOOTSTRAP.md` der Quelle nicht blind kopieren. Keine bestehende Projektdatei überschreiben; AGENTS.md und PR-Vorlage ggf. bewusst integrieren. Keine fremden Issues, Git-Historie, Secrets oder Spielcode kopieren.
3. `project/config.md`, `project/vision.md`, `project/roadmap.md`, `project/glossary.md`, `project/features/README.md`, `project/architecture/README.md`, `project/decisions/README.md` anhand der Startvorlagen in `framework/templates/project/` anlegen bzw. vorhandene Inhalte integrieren. Konfiguriere Repo-URL, tatsächlichen Default-Branch, Framework-Version, exakten Quell-Commit, Sprache, Modellpräferenzen und vorhandene Testbefehle; offene Punkte als OFFEN markieren. Keine Technologieentscheidung ohne Auftrag.
4. Erzeuge `CHATGPT-PROJECT.md` im Zielrepository aus `framework/templates/chatgpt-project.md`. Ersetze sämtliche Platzhalter, einschließlich der absoluten Links zum Zielrepository und zu AGENTS.md. Die Datei enthält eigenständig die Kernregeln und Startlogik, nicht nur einen Link. Keine Zugangsdaten oder flüchtigen Chat-Inhalte. Der Link auf AGENTS.md zeigt auf den Default-Branch für aktuelle Regeln.
5. Leeres Ziel: falls nötig initialen Commit über Contents API erstellen; danach möglichst atomar committen. Bestehendes Ziel: separater Branch, PR, Konflikte prüfen; Merge nur gemäß Auftrag und geltenden Regeln. Keine Force-Pushes. Framework-Dateien dürfen bei bestehendem Ziel erst als verfügbar bezeichnet werden, wenn sie im vorgesehenen Branch vorhanden sind; Status des PR offenlegen.
6. Verifiziere durch erneutes Lesen: AGENTS.md, config.md, CHATGPT-PROJECT.md, Skill-Index, Rollen, Vorlagen und alle Bootstrap-Pfade. Prüfe, dass keine Platzhalter in der generierten Quelldatei übrig sind. Bestätige tatsächliche Commit-/PR-URL und Zielbranch.
7. Gib dem Nutzer die **vollständige projektspezifische CHATGPT-PROJECT.md als herunterladbare Markdown-Datei** zurück (identisch zum Repository; wenn Dateierzeugung nicht verfügbar, vollständigen Markdown-Inhalt und direkten GitHub-Dateilink liefern). Nicht behaupten, das ChatGPT-Projekt selbst angelegt oder die Datei hochgeladen zu haben. Anleitung: neues Projekt in ChatGPT erstellen, Datei als Quelle hinzufügen, GitHub-Zugriff prüfen. Work-Auftrag mit Repository-Link und Rolle separat erteilen.

## Initialisierungs-Abnahme
- [ ] Quelle und Ziel getrennt, Version und Commit dokumentiert
- [ ] Rollen, Skills, Vorlagen und zentrale Regeln im Ziel
- [ ] Keine vorhandenen Inhalte unbemerkt überschrieben
- [ ] Projekt-Quelldatei ohne Platzhalter, tatsächlich lesbar
- [ ] Datei als Download oder vollständiger Markdown-Text übergeben
- [ ] Offene Entscheidungen, Zugriffs-/CI-Einschränkungen benannt

Wiederholte Initialisierung ist idempotent: vorhandene passende Dateien nicht erneut schreiben; Updates als eigenständige Migration behandeln. Bei Framework-Updates Änderungen und projektspezifische Überschreibungen vergleichen; niemals stillschweigend aktualisieren.
