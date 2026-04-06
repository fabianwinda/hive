<p align="center">
  <img width="100%" alt="Hive Banner" src="https://github.com/user-attachments/assets/a027429b-5d3c-4d34-88e4-0feaeaabbab3" />
</p>

<p align="center">
  <a href="../../README.md">English</a> |
  <a href="zh-CN.md">简体中文</a> |
  <a href="es.md">Español</a> |
  <a href="hi.md">हिन्दी</a> |
  <a href="pt.md">Português</a> |
  <a href="ja.md">日本語</a> |
  <a href="ru.md">Русский</a> |
  <a href="ko.md">한국어</a> |
  <a href="de.md">Deutsch</a>
</p>

<p align="center">
  <a href="https://github.com/aden-hive/hive/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" alt="Apache 2.0 Lizenz" /></a>
  <a href="https://www.ycombinator.com/companies/aden"><img src="https://img.shields.io/badge/Y%20Combinator-Aden-orange" alt="Y Combinator" /></a>
  <a href="https://discord.com/invite/MXE49hrKDk"><img src="https://img.shields.io/discord/1172610340073242735?logo=discord&labelColor=%235462eb&logoColor=%23f5f5f5&color=%235462eb" alt="Discord" /></a>
  <a href="https://x.com/aden_hq"><img src="https://img.shields.io/twitter/follow/teamaden?logo=X&color=%23f5f5f5" alt="Twitter Follow" /></a>
  <a href="https://www.linkedin.com/company/teamaden/"><img src="https://custom-icon-badges.demolab.com/badge/LinkedIn-0A66C2?logo=linkedin-white&logoColor=fff" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/MCP-102_Tools-00ADD8?style=flat-square" alt="MCP" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Agent_Harness-Runtime_Layer-ff6600?style=flat-square" alt="Agent Harness" />
  <img src="https://img.shields.io/badge/AI_Agents-Self--Improving-brightgreen?style=flat-square" alt="AI Agents" />
  <img src="https://img.shields.io/badge/Multi--Agent-Systems-blue?style=flat-square" alt="Multi-Agent" />
  <img src="https://img.shields.io/badge/Headless-Development-purple?style=flat-square" alt="Headless" />
  <img src="https://img.shields.io/badge/Human--in--the--Loop-orange?style=flat-square" alt="HITL" />
  <img src="https://img.shields.io/badge/Browser-Use-red?style=flat-square" alt="Browser Use" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/OpenAI-supported-412991?style=flat-square&logo=openai" alt="OpenAI" />
  <img src="https://img.shields.io/badge/Anthropic-supported-d4a574?style=flat-square" alt="Anthropic" />
  <img src="https://img.shields.io/badge/Google_Gemini-supported-4285F4?style=flat-square&logo=google" alt="Gemini" />
</p>

<p align="center"><em>Das Runtime-Framework für produktive Workloads – mit Zustandsverwaltung, Fehlerwiederherstellung, Observability und menschlicher Kontrolle, damit deine Agenten tatsächlich zuverlässig laufen.</em></p>

## Überblick

Hive ist ein Runtime-Framework für KI-Agenten im Produktiveinsatz. Du beschreibst dein Ziel in natürlicher Sprache; ein Coding-Agent (die Queen) generiert den Agenten-Graphen und den Verbindungscode, um es zu erreichen. Während der Ausführung übernimmt das Framework Zustandsisolierung, checkpointbasierte Wiederherstellung nach Abstürzen, Kostenkontrolle und Echtzeit-Observability. Wenn Agenten fehlschlagen, erfasst das Framework die Fehlerinformationen, entwickelt den Graphen über den Coding-Agenten weiter und deployed automatisch neu. Eingebaute Human-in-the-Loop-Knoten, Browser-Steuerung, Credential-Management und parallele Ausführung sorgen für Zuverlässigkeit im Produktiveinsatz, ohne die Anpassungsfähigkeit einzuschränken.

Besuche [adenhq.com](https://adenhq.com) für vollständige Dokumentation, Beispiele und Anleitungen.

Besuche [HoneyComb](http://honeycomb.open-hive.com/), um zu sehen, welche Jobs aktuell durch KI automatisiert werden. Es ist eine Art Aktienmarkt für Jobs, angetrieben vom Fortschritt der KI-Agenten-Community. Du kannst auf Jobs „long“ oder „short“ gehen – nicht mit echtem Geld, sondern mit Compute-Tokens – je nachdem, wie stark du glaubst, dass ein Job durch KI ersetzt wird.

https://github.com/user-attachments/assets/bf10edc3-06ba-48b6-98ba-d069b15fb69d

## Für wen ist Hive gedacht?

Hive ist für Teams gedacht, die KI-Agenten zuverlässig in Produktion betreiben wollen. Der Engpass liegt dabei meist nicht mehr im Modell, sondern in der Infrastruktur: Zustand verwalten, Fehler abfangen, Kosten kontrollieren und Abläufe nachvollziehbar machen.

Hive ist eine gute Wahl, wenn du:

- KI-Agenten willst, die **echte Geschäftsprozesse ausführen**, nicht nur Demos
- eine **Runtime brauchst, die Zustand, Wiederherstellung und parallele Ausführung** im großen Maßstab handhabt
- **selbstheilende und adaptive Agenten** brauchst, die sich mit der Zeit verbessern
- **Human-in-the-Loop-Steuerung**, Observability und Kostenlimits benötigst
- Agenten in **Produktionsumgebungen** betreiben willst, in denen Verfügbarkeit, Kosten und Nachvollziehbarkeit wichtig sind

Hive ist möglicherweise nicht die beste Wahl, wenn du nur mit einfachen Agenten-Ketten oder einmaligen Skripten experimentierst.

## Wann solltest du Hive einsetzen?

Nutze Hive, wenn nicht mehr das Modell der Engpass ist, sondern die Runtime darum herum:

- Lang laufende Agenten, die **persistenten Zustand und Crash-Recovery** benötigen
- Produktive Workloads, die **Kostenkontrolle, Observability und Audit-Trails** verlangen
- Agenten, die sich durch Fehlererfassung und Weiterentwicklung des Graphen **selbst heilen**
- Multi-Agenten-Koordination mit **Sitzungsisolierung und gemeinsam genutzten Puffern**
- Ein Framework, das **mit Modellverbesserungen skaliert**, statt gegen sie zu arbeiten

## Schnellzugriffe

- **[Dokumentation](https://docs.adenhq.com/)** - Vollständige Anleitungen und API-Referenz
- **[Self-Hosting Guide](https://docs.adenhq.com/getting-started/quickstart)** - Hive auf deiner eigenen Infrastruktur deployen
- **[Changelog](https://github.com/aden-hive/hive/releases)** - Neueste Updates und Releases
- **[Roadmap](../roadmap.md)** - Kommende Funktionen und Pläne
- **[Issues melden](https://github.com/aden-hive/hive/issues)** - Fehlerberichte und Feature-Wünsche
- **[Contributing](../../CONTRIBUTING.md)** - Wie du beitragen und PRs einreichen kannst

## Schnellstart

### Voraussetzungen

- Python 3.11+ für die Agentenentwicklung
- Einen LLM-Anbieter, der die Agenten antreibt
- **ripgrep (optional, empfohlen unter Windows):** Das `search_files`-Tool nutzt ripgrep für eine schnellere Dateisuche. Falls es nicht installiert ist, wird ein Python-Fallback verwendet. Unter Windows: `winget install BurntSushi.ripgrep` oder `scoop install ripgrep`

> **Hinweis für Windows-Nutzer:** Native Windows-Unterstützung ist über `quickstart.ps1` und `hive.ps1` vorhanden. Führe diese in PowerShell 5.1+ aus. WSL ist ebenfalls möglich, aber nicht erforderlich.

### Installation

> **Hinweis**
> Hive verwendet ein `uv`-Workspace-Layout und wird **nicht** mit `pip install` installiert.
> Das Ausführen von `pip install -e .` im Root-Verzeichnis des Repositories erzeugt nur ein Platzhalter-Paket, und Hive funktioniert dann nicht korrekt.
> Bitte nutze stattdessen das folgende Quickstart-Skript, um die Umgebung einzurichten.

```bash
# Repository klonen
git clone https://github.com/aden-hive/hive.git
cd hive

# Quickstart-Setup ausführen (macOS/Linux)
./quickstart.sh

# Windows (PowerShell)
.\quickstart.ps1
```

Dabei wird Folgendes eingerichtet:

- **framework** - Kern-Runtime für Agenten und Graph-Ausführung (in `core/.venv`)
- **aden_tools** - MCP-Tools für Agentenfähigkeiten (in `tools/.venv`)
- **credential store** - Verschlüsselte Speicherung von API-Schlüsseln (`~/.hive/credentials`)
- **LLM provider** - Interaktive Standardmodell-Konfiguration, inklusive Hive LLM und OpenRouter
- Alle benötigten Python-Abhängigkeiten mit `uv`

- Zum Schluss wird die Hive-Oberfläche in deinem Browser geöffnet

> **Tipp:** Um das Dashboard später erneut zu öffnen, führe `hive open` im Projektverzeichnis aus.

### Baue deinen ersten Agenten

Gib in das Eingabefeld auf der Startseite ein, welchen Agenten du bauen möchtest. Die Queen wird dir Fragen stellen und gemeinsam mit dir eine Lösung ausarbeiten.

<img width="2500" height="1214" alt="Image" src="https://github.com/user-attachments/assets/1ce19141-a78b-46f5-8d64-dbf987e048f4" />

### Vorlage-Agenten verwenden

Klicke auf **„Try a sample agent“** und schau dir die Vorlagen an. Du kannst eine Vorlage direkt ausführen oder deine eigene Variante darauf aufbauen.

### Agenten ausführen

Nun kannst du einen Agenten ausführen, indem du ihn auswählst – entweder einen bestehenden Agenten oder einen Beispiel-Agenten. Du kannst oben links auf **Run** klicken oder mit dem Queen-Agenten sprechen, damit dieser den Agenten für dich startet.

<img width="2549" height="1174" alt="Screenshot 2026-03-12 at 9 27 36 PM" src="https://github.com/user-attachments/assets/7c7d30fa-9ceb-4c23-95af-b1caa405547d" />

## Funktionen

- **Browser-Use** - Steuere den Browser auf deinem Computer, um anspruchsvolle Aufgaben zu erledigen
- **Parallele Ausführung** - Führe den erzeugten Graphen parallel aus, sodass mehrere Agenten gleichzeitig Aufgaben für dich übernehmen können
- **[Zielorientierte Generierung](../key_concepts/goals_outcome.md)** - Definiere Ziele in natürlicher Sprache; der Coding-Agent erzeugt den Agenten-Graphen und den Verbindungscode, um sie zu erreichen
- **[Adaptivität](../key_concepts/evolution.md)** - Das Framework erfasst Fehler, kalibriert sich anhand der Ziele und entwickelt den Agenten-Graphen weiter
- **[Dynamische Knotenverbindungen](../key_concepts/graph.md)** - Keine vordefinierten Kanten; der Verbindungscode wird von einem geeigneten LLM anhand deiner Ziele erzeugt
- **SDK-umhüllte Knoten** - Jeder Knoten erhält standardmäßig einen gemeinsamen Datenpuffer, lokalen RLM-Speicher, Monitoring, Tools und LLM-Zugriff
- **[Human-in-the-Loop](../key_concepts/graph.md#human-in-the-loop)** - Interventionsknoten pausieren die Ausführung für menschliche Eingaben mit konfigurierbaren Timeouts und Eskalation
- **Echtzeit-Observability** - WebSocket-Streaming für Live-Monitoring von Agentenausführung, Entscheidungen und Kommunikation zwischen Knoten

## Integration

<a href="https://github.com/aden-hive/hive/tree/main/tools/src/aden_tools/tools"><img width="100%" alt="Integration" src="https://github.com/user-attachments/assets/a1573f93-cf02-4bb8-b3d5-b305b05b1e51" /></a>

Hive ist modellagnostisch und systemagnostisch aufgebaut.

- **LLM-Flexibilität** - Hive Framework unterstützt Anthropic, OpenAI, OpenRouter, Hive LLM sowie weitere gehostete oder lokale Modelle über LiteLLM-kompatible Anbieter.
- **Anbindung von Geschäftssystemen** - Hive Framework ist darauf ausgelegt, verschiedenste Geschäftssysteme als Tools anzubinden, etwa CRM, Support, Messaging, Daten-, Datei- und interne APIs über MCP.

## Warum Hive?

Mit besseren Modellen steigt die Obergrenze dessen, was Agenten leisten können – aber ihre Zuverlässigkeit und ihr Nutzen in der Produktion werden durch die Runtime-Schicht bestimmt. Hive konzentriert sich darauf, Agenten zu erzeugen, die echte Geschäftsprozesse ausführen, statt generische Agenten bereitzustellen. Anstatt von dir zu verlangen, Workflows manuell zu entwerfen, Agenteninteraktionen festzulegen und Fehler reaktiv zu behandeln, dreht Hive das Prinzip um: **Du beschreibst Ergebnisse, und das System baut sich selbst** – für eine ergebnisorientierte, adaptive Erfahrung mit einfach nutzbaren Tools und Integrationen.

```mermaid
flowchart LR
    GOAL["Define Goal"] --> GEN["Auto-Generate Graph"]
    GEN --> EXEC["Execute Agents"]
    EXEC --> MON["Monitor & Observe"]
    MON --> CHECK{{"Pass?"}}
    CHECK -- "Yes" --> DONE["Deliver Result"]
    CHECK -- "No" --> EVOLVE["Evolve Graph"]
    EVOLVE --> EXEC

    GOAL -.- V1["Natural Language"]
    GEN -.- V2["Instant Architecture"]
    EXEC -.- V3["Easy Integrations"]
    MON -.- V4["Full visibility"]
    EVOLVE -.- V5["Adaptability"]
    DONE -.- V6["Reliable outcomes"]

    style GOAL fill:#ffbe42,stroke:#cc5d00,stroke-width:2px,color:#333
    style GEN fill:#ffb100,stroke:#cc5d00,stroke-width:2px,color:#333
    style EXEC fill:#ff9800,stroke:#cc5d00,stroke-width:2px,color:#fff
    style MON fill:#ff9800,stroke:#cc5d00,stroke-width:2px,color:#fff
    style CHECK fill:#fff59d,stroke:#ed8c00,stroke-width:2px,color:#333
    style DONE fill:#4caf50,stroke:#2e7d32,stroke-width:2px,color:#fff
    style EVOLVE fill:#e8763d,stroke:#cc5d00,stroke-width:2px,color:#fff
    style V1 fill:#fff,stroke:#ed8c00,stroke-width:1px,color:#cc5d00
    style V2 fill:#fff,stroke:#ed8c00,stroke-width:1px,color:#cc5d00
    style V3 fill:#fff,stroke:#ed8c00,stroke-width:1px,color:#cc5d00
    style V4 fill:#fff,stroke:#ed8c00,stroke-width:1px,color:#cc5d00
    style V5 fill:#fff,stroke:#ed8c00,stroke-width:1px,color:#cc5d00
    style V6 fill:#fff,stroke:#ed8c00,stroke-width:1px,color:#cc5d00
```

### Der Hive-Vorteil

| Typische Agent-Frameworks | Hive |
| ------------------------- | ---- |
| Fokus auf Modell-Orchestrierung | **Produktions-Framework**: Zustand, Wiederherstellung, Observability |
| Fest verdrahtete Agenten-Workflows | Ziele in natürlicher Sprache beschreiben |
| Manuelle Graph-Definition | Automatisch generierte Agenten-Graphen |
| Reaktive Fehlerbehandlung | Ergebnisbewertung und Adaptivität |
| Statische Tool-Konfigurationen | Dynamische, SDK-umhüllte Knoten |
| Separates Monitoring-Setup | Eingebaute Echtzeit-Observability |
| Eigenständiges Budgetmanagement | Integrierte Kostenkontrolle und Degradationsmechanismen |

### So funktioniert es

1. **[Ziel definieren](../key_concepts/goals_outcome.md)** → Beschreibe in klarem Englisch, was du erreichen möchtest
2. **Coding-Agent generiert** → Erstellt den [Agenten-Graphen](../key_concepts/graph.md), Verbindungscode und Testfälle
3. **[Worker führen aus](../key_concepts/worker_agent.md)** → SDK-umhüllte Knoten laufen mit vollständiger Observability und Tool-Zugriff
4. **Control Plane überwacht** → Echtzeitmetriken, Budgetdurchsetzung, Richtlinienverwaltung
5. **[Adaptivität](../key_concepts/evolution.md)** → Bei Fehlern entwickelt das System den Graphen weiter und deployed automatisch neu

## Dokumentation

- **[Developer Guide](../developer-guide.md)** - Umfassende Anleitung für Entwickler
- [Getting Started](../getting-started.md) - Schnelle Einrichtung
- [Configuration Guide](../configuration.md) - Alle Konfigurationsoptionen
- [Architecture Overview](../architecture/README.md) - Systemdesign und Struktur

## Roadmap

Das Aden Hive Agent Framework soll Entwicklern helfen, ergebnisorientierte, selbstadaptive Agenten zu erstellen. Details findest du in `roadmap.md`.

```mermaid
flowchart TB
    %% Main Entity
    User([User])

    %% =========================================
    %% EXTERNAL EVENT SOURCES
    %% =========================================
    subgraph ExtEventSource [External Event Source]
        E_Sch["Schedulers"]
        E_WH["Webhook"]
        E_SSE["SSE"]
    end

    %% =========================================
    %% SYSTEM NODES
    %% =========================================
    subgraph WorkerBees [Worker Bees]
        WB_C["Conversation"]
        WB_SP["System prompt"]

        subgraph Graph [Graph]
            direction TB
            N1["Node"] --> N2["Node"] --> N3["Node"]
            N1 -.-> AN["Active Node"]
            N2 -.-> AN
            N3 -.-> AN

            %% Nested Event Loop Node
            subgraph EventLoopNode [Event Loop Node]
                ELN_L["listener"]
                ELN_SP["System Prompt<br/>(Task)"]
                ELN_EL["Event loop"]
                ELN_C["Conversation"]
            end
        end
    end

    subgraph JudgeNode [Judge]
        J_C["Criteria"]
        J_P["Principles"]
        J_EL["Event loop"] <--> J_S["Scheduler"]
    end

    subgraph QueenBee [Queen Bee]
        QB_SP["System prompt"]
        QB_EL["Event loop"]
        QB_C["Conversation"]
    end

    subgraph Infra [Infra]
        SA["Sub Agent"]
        TR["Tool Registry"]
        WTM["Write through Conversation Memory<br/>(Logs/RAM/Harddrive)"]
        SM["Shared Memory<br/>(State/Harddrive)"]
        EB["Event Bus<br/>(RAM)"]
        CS["Credential Store<br/>(Harddrive/Cloud)"]
    end

    subgraph PC [PC]
        B["Browser"]
        CB["Codebase<br/>v 0.0.x ... v n.n.n"]
    end

    %% =========================================
    %% CONNECTIONS & DATA FLOW
    %% =========================================

    %% External Event Routing
    E_Sch --> ELN_L
    E_WH --> ELN_L
    E_SSE --> ELN_L
    ELN_L -->|"triggers"| ELN_EL

    %% User Interactions
    User -->|"Talk"| WB_C
    User -->|"Talk"| QB_C
    User -->|"Read/Write Access"| CS

    %% Inter-System Logic
    ELN_C <-->|"Mirror"| WB_C
    WB_C -->|"Focus"| AN

    WorkerBees -->|"Inquire"| JudgeNode
    JudgeNode -->|"Approve"| WorkerBees

    %% Judge Alignments
    J_C <-.->|"aligns"| WB_SP
    J_P <-.->|"aligns"| QB_SP

    %% Escalate path
    J_EL -->|"Report (Escalate)"| QB_EL

    %% Pub/Sub Logic
    AN -->|"publish"| EB
    EB -->|"subscribe"| QB_C

    %% Infra and Process Spawning
    ELN_EL -->|"Spawn"| SA
    SA -->|"Inform"| ELN_EL
    SA -->|"Starts"| B
    B -->|"Report"| ELN_EL
    TR -->|"Assigned"| ELN_EL
    CB -->|"Modify Worker Bee"| WB_C

    %% =========================================
    %% SHARED MEMORY & LOGS ACCESS
    %% =========================================

    %% Worker Bees Access (link to node inside Graph subgraph)
    AN <-->|"Read/Write"| WTM
    AN <-->|"Read/Write"| SM

    %% Queen Bee Access
    QB_C <-->|"Read/Write"| WTM
    QB_EL <-->|"Read/Write"| SM

    %% Credentials Access
    CS -->|"Read Access"| QB_C
```

## Beiträge

Wir freuen uns über Beiträge aus der Community! Besonders gesucht ist Unterstützung beim Aufbau von Tools, Integrationen und Beispiel-Agenten für das Framework ([siehe #2805](https://github.com/aden-hive/hive/issues/2805)). Wenn du die Funktionalität erweitern möchtest, ist das ein guter Einstiegspunkt. Sieh dir `CONTRIBUTING.md` für die Richtlinien an.

**Wichtig:** Bitte lass dir vor dem Einreichen eines PRs ein Issue zuweisen. Kommentiere ein Issue, um es zu übernehmen, und ein Maintainer wird es dir zuweisen. Issues mit reproduzierbaren Schritten und konkreten Vorschlägen werden bevorzugt. Das hilft, doppelte Arbeit zu vermeiden.

1. Ein Issue finden oder erstellen und es zugewiesen bekommen
2. Das Repository forken
3. Deinen Feature-Branch erstellen (`git checkout -b feature/amazing-feature`)
4. Änderungen committen (`git commit -m 'Add amazing feature'`)
5. Den Branch pushen (`git push origin feature/amazing-feature`)
6. Einen Pull Request öffnen

## Community & Support

Wir nutzen [Discord](https://discord.com/invite/MXE49hrKDk) für Support, Feature-Anfragen und Community-Diskussionen.

- Discord - [Tritt unserer Community bei](https://discord.com/invite/MXE49hrKDk)
- Twitter/X - [@adenhq](https://x.com/aden_hq)
- LinkedIn - [Unternehmensseite](https://www.linkedin.com/company/teamaden/)

## Komm in unser Team

**Wir stellen ein!** Unterstütze uns in Engineering-, Research- und Go-to-Market-Rollen.

[Offene Stellen ansehen](https://jobs.adenhq.com/a8cec478-cdbc-473c-bbd4-f4b7027ec193/applicant)

## Sicherheit

Bei Sicherheitsthemen siehe bitte [SECURITY.md](SECURITY.md).

## Lizenz

Dieses Projekt ist unter der **Apache License 2.0** lizenziert – siehe [LICENSE](LICENSE).

## Häufig gestellte Fragen (FAQ)

**F: Welche LLM-Anbieter unterstützt Hive?**

Hive unterstützt über 100 LLM-Anbieter durch die LiteLLM-Integration, darunter OpenAI (GPT-4, GPT-4o), Anthropic (Claude-Modelle), Google Gemini, DeepSeek, Mistral, Groq, OpenRouter und Hive LLM. Du musst lediglich die passende API-Key-Umgebungsvariable setzen und den Modellnamen angeben. Anbieter-spezifische Konfigurationsbeispiele findest du in [docs/configuration.md](docs/configuration.md).

**F: Kann ich Hive mit lokalen KI-Modellen wie Ollama verwenden?**

Ja. Hive unterstützt lokale Modelle über LiteLLM. Verwende einfach das Modellnamensformat `ollama/model-name` (z. B. `ollama/llama3`, `ollama/mistral`) und stelle sicher, dass Ollama lokal läuft.

**F: Was unterscheidet Hive von anderen Agent-Frameworks?**

Hive ist ein Agenten-Framework und nicht nur ein Orchestrierungs-Framework. Es liefert die Runtime-Schicht für den Produktiveinsatz – Sitzungsisolation, checkpointbasierte Wiederherstellung nach Abstürzen, Kostenkontrolle, Echtzeit-Observability und Human-in-the-Loop-Steuerung –, die Agenten zuverlässig genug macht, um echte Workloads auszuführen. Darüber hinaus generiert Hive dein komplettes Agentensystem aus natürlichsprachigen Zielen und entwickelt den Graphen bei Fehlern automatisch weiter. Die Kombination aus robuster Laufzeitumgebung und selbstverbessernder Generierung ist das, was Hive besonders macht.

**F: Ist Hive Open Source?**

Ja, Hive ist vollständig Open Source unter der Apache License 2.0. Beiträge aus der Community sind ausdrücklich erwünscht.

**F: Unterstützt Hive Human-in-the-Loop-Workflows?**

Ja. Hive unterstützt [Human-in-the-Loop](docs/key_concepts/graph.md#human-in-the-loop)-Workflows vollständig über Interventionsknoten, die die Ausführung für menschliche Eingaben pausieren. Dazu gehören konfigurierbare Timeouts und Eskalationsrichtlinien.

**F: Welche Programmiersprachen unterstützt Hive?**

Das Hive-Framework ist in Python geschrieben. Ein JavaScript-/TypeScript-SDK steht auf der Roadmap.

**F: Können Hive-Agenten mit externen Tools und APIs interagieren?**

Ja. Adens SDK-umhüllte Knoten bieten eingebauten Tool-Zugriff, und das Framework unterstützt flexible Tool-Ökosysteme. Agenten können sich über die Knotenarchitektur mit externen APIs, Datenbanken und Diensten integrieren.

**F: Wie funktioniert Kostenkontrolle in Hive?**

Hive bietet granulare Budgetkontrollen, darunter Ausgabenlimits, Drosselung und automatische Modell-Degradationsrichtlinien. Budgets lassen sich auf Team-, Agenten- oder Workflow-Ebene definieren, mit Echtzeit-Kostenverfolgung und Warnmeldungen.

**F: Wo finde ich Beispiele und Dokumentation?**

Unter [docs.adenhq.com](https://docs.adenhq.com/) findest du vollständige Anleitungen, die API-Referenz und Tutorials für den Einstieg. Das Repository enthält außerdem Dokumentation im Ordner `docs/` sowie einen umfassenden [Developer Guide](docs/developer-guide.md).

**F: Wie kann ich zu Aden beitragen?**

Beiträge sind willkommen. Forke das Repository, erstelle deinen Feature-Branch, implementiere deine Änderungen und reiche einen Pull Request ein. Weitere Details stehen in [CONTRIBUTING.md](CONTRIBUTING.md).

## Star History

<a href="https://star-history.com/#aden-hive/hive&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=aden-hive/hive&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=aden-hive/hive&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=aden-hive/hive&type=Date" />
 </picture>
</a>

---

<p align="center">
  Made with 🔥 Passion in San Francisco
</p>
