# Game Framework (GFW) – v1.0.0

Prozess-Boilerplate für KI-gestützte Spieleentwicklung mit GitHub, ChatGPT Chat und ChatGPT Work. Kein Game Engine, kein vorgegebener Techstack.

## Neues Projekt starten
1. Leeres oder bereits initialisiertes Zielrepository bereitstellen und beiden ChatGPT-Umgebungen Zugriff geben.
2. In einem Chat folgenden Auftrag erteilen: „Initialisiere https://github.com/OWNER/PROJECT auf Basis von https://github.com/Kevni92/game-fw. Befolge BOOTSTRAP.md und gib mir die fertige Markdown-Quelldatei für ein neues ChatGPT-Projekt.“
3. Die erzeugte projektspezifische `CHATGPT-PROJECT.md` als Quelle im ChatGPT-Projekt hinzufügen. Optional den kurzen Einstieg daraus zusätzlich in die Projektanweisungen übernehmen.
4. Neue Chats lesen beim Einstieg den aktuellen Stand im Zielrepository; Work erhält Repository-Link und Rolle/Feature-ID als Auftrag.

## Einstiegspunkte
- [BOOTSTRAP.md](BOOTSTRAP.md): verbindlicher Initialisierungsprozess.
- [AGENTS.md](AGENTS.md): zentraler Einstieg und Rollen-/Skill-Routing.
- [Workflow](framework/workflow.md), [Entitäten](framework/entities.md), [Werkzeuge](framework/tools.md).
- [Agenten](framework/agents/README.md), [Skills](framework/skills/README.md), [Vorlagen](framework/templates/README.md).
- [Beispiel](framework/examples/trading.md).

```mermaid
flowchart TD
 A[Chat: Fachkonzept] --> B[Product Owner: Freigabe]
 B --> C[Work: Architect]
 C --> D[Work: Developer]
 D --> E[Work: Technical Review und CI]
 E --> F[Chat: Fachliche Abnahme]
 F -->|bestanden| G[Merge und Abschluss]
 F -->|Nachbesserung| D
 F -->|Anforderungsänderung| A
```

GitHub ist die dauerhafte Quelle für Entscheidungen und Übergaben. Die Agenten sind Rollenprofile, keine automatisch gestarteten Prozesse. Modellwechsel, Work-Starts und Zugriffe müssen von der jeweiligen Umgebung unterstützt oder vom Nutzer angestoßen werden. Keine automatischen Scheduler, keine API-Schlüssel erforderlich.

