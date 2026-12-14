# AB-620 Nachschlagewerk — AI Agent Builder Associate

Dieses Nachschlagewerk fasst die Lerninhalte zur AB-620 zu einem zusammenhängenden Text zusammen. Der Kurs AB-620T00 umfasst seit Herbst 2026 fünf Lernpfade für Agenten auf der **GitHub-Copilot-Harness** (Agenten entwerfen und konfigurieren, Workflows automatisieren, Unternehmenssysteme integrieren, Connected-Agent-Lösungen bauen, evaluieren/veröffentlichen/verwalten); dazu kommen die bisherigen Lernpfade zur **Standard-Harness** (Topics und Antworten, Multi-Agent-Lösungen, Integration mit Unternehmenssystemen) und die ergänzenden Module zu Agent Flows, Computer Use und klassischer Verwaltung. Der rote Faden: zuerst die Grundsatzentscheidung für eine Harness, dann der Aufbau eines Agenten auf der GitHub-Copilot-Harness (Anweisungen, Skills, Workflows, Tools, MCP, Wissen, Microsoft IQ), dann die Standard-Harness mit Topics, generativen Antworten, Adaptive Cards und ihrer Integrationsschicht (Connectors, REST, MCP, Agent Flows, Computer Use), das Wissen (Copilot Connectors, Real-time Connectors, Azure AI Search), die Multi-Agent-Architektur auf beiden Harnesses und zuletzt Betrieb und Lebenszyklus (Evaluation, Monitoring, Publishing, ALM, Governance, Responsible AI, Kosten). Am Ende stehen Entscheidungstabellen für die typischen „Welches Muster passt?“-Fragen.

Produktbegriffe bleiben englisch, Erklärungen sind deutsch. Alles stammt aus den Microsoft-Learn-Inhalten; wo etwas Preview ist, steht es dabei – das fragt die Prüfung gern.

## Harnesses: Die Grundsatzentscheidung

Drei Teile bestimmen, wie ein Copilot-Studio-Agent arbeitet: Der **Agent** definiert den Job (Zweck, Anweisungen, Wissen, Tools, Grenzen), das **Modell** erzeugt Sprache und Entscheidungen, die **Harness** koordiniert – wann das Modell aufgerufen wird, welche Anweisungen und Informationen es bekommt, wie die Antwort interpretiert wird, welche Features verfügbar sind und was als Nächstes passiert. Deshalb verhalten sich Agenten mit ähnlichen Modellen auf verschiedenen Harnesses unterschiedlich.

| | Standard harness | GitHub Copilot harness | Copilot Chat harness |
|---|---|---|---|
| Passt für | regelbasierte Agenten und Agent Flows, strukturierte, wiederholbare Gespräche mit vorhersehbarem Verhalten | komplexe, mehrstufige Arbeit: Ziel interpretieren, planen, mehrere Tools aufrufen, Ergebnisse beobachten, anpassen; dateiintensive Arbeit | Unternehmenswissen in Microsoft Copilot Chat – Mitarbeitende bleiben in ihrer gewohnten Oberfläche |
| Orchestrierung | classic oder generative | immer **Enhanced orchestration model** | – |
| Bausteine | Topics, Child Agents, Agent Flows, alle Connected-Agent-Typen | Anweisungen, Skills, Tools (Connectors, MCP, Workflows), Wissen, Microsoft IQ, Connected Copilot Studio Agents | Wissen |
| Abrechnung | pro Ereignis zur Laufzeit; B2E-Ausnahme | nutzungsbasiert (Tokens, Tools inkl. Knowledge/MCP, Harness-Runtime) – **ab Build-Zeit** | verbrauchsbasiert oder über die M365-Copilot-Lizenz; B2E-Ausnahme |

**Die Harness vor dem detaillierten Authoring wählen** – ein Agent lässt sich nicht zwischen GitHub-Copilot- und Standard-Harness verschieben. Kriterien: die Art der Arbeit, der nötige Kontrollgrad, wo Menschen den Agenten nutzen (Kanäle) und die Abrechnung. Die Standard-Harness bleibt neben der GitHub-Copilot-Harness voll unterstützt.

**Lebenszyklus auf der GitHub-Copilot-Harness:** Create → Build (Komponenten konfigurieren) → Test (**Preview** für ein einzelnes Beispiel, **Evaluate** für Qualität über definierte Testfälle) → Publish → Monitor (tatsächliche Aktivität). Den Agenten beschreibt man über Ziel, verfügbare Informationen und Tools sowie Grenzen; das Modell plant und passt seine Arbeit an.

**Kontrollmodell für Aktionen:** **Proceed** (risikoarm und reversibel, z. B. freigegebene Informationen abrufen), **Confirm** (Nachricht senden, Anfrage erstellen, Datensatz ändern) und **Escalate** (menschliches Urteil, formale Freigabe oder privilegierter Zugriff nötig). Anweisungen ersetzen keine Plattformsicherheit – Zugriff wird über Authentifizierung, Berechtigungen, Datenrichtlinien und Connector-Kontrollen durchgesetzt.

## Agenten auf der GitHub-Copilot-Harness bauen

### Zweck, Anweisungen und Gesprächserlebnis

- **Name zuerst richtig wählen:** Der Name beim ersten Speichern bestimmt den Schemanamen, der danach schreibgeschützt ist; wer Lösungen nutzt, wählt auch die Lösung vor dem ersten Speichern.
- **Zweck und Scope** klar abgrenzen. **Boundaries** nennen, was der Agent nicht tut *und* was er stattdessen tut („Don't determine an employee's eligibility. Explain the available criteria and direct the employee to Human Resources for a decision.“). Subjektive Vorgaben wie „be helpful“ sind nicht testbar.
- **Wissen:** Dateien und öffentliche Websites. Es gibt keinen Schalter für allgemeines Wissen; das Abschalten von **Search all websites** deaktiviert das Trainingswissen nicht – Anweisungen verlangen Antworten aus freigegebenen Quellen, und das wird getestet. Hochgeladene Dateien sind Kopien und übernehmen die ursprünglichen Berechtigungen nicht.
- **Gesprächserlebnis:** Begrüßung (auch Ort für KI-Offenlegung, Zweck und Grenzen) und **Suggested prompts**, die häufige Nutzerziele abbilden und keine nicht unterstützten Fähigkeiten implizieren; bei Scope-Änderungen überprüfen.
- **Preview-Baseline:** In-Scope, Paraphrase, mehrdeutige Anfrage (nachfragen), fehlende Informationen (nichts erfinden), Out-of-Scope, Eskalation – je Prompt eine neue Unterhaltung; das erwartete Ergebnis beschreibt Verhalten, nicht Wortlaut. Ein laufender Turn nutzt noch die alte Konfiguration, der nächste übernimmt Änderungen; sonst **New chat**.

### Skills

Ein **Skill** ist ein portables Verhaltensmodul: **Name** (Kleinbuchstaben, Ziffern, Bindestriche, eindeutig im Agenten), **Beschreibung** (modellseitig – das Routing-Signal) und **Markdown-Anweisungen**, die der Orchestrator aktiviert, wenn eine Anfrage zur Beschreibung passt. Ein Skill passt, wenn ähnliche Anleitungen in mehreren Agenten stehen und eine kanonische Version gewünscht ist; eine einzelne externe Aktion ist ein Tool, eine feste Sequenz ein Workflow, eine separat verantwortete Fähigkeit ein Connected Agent.

- **Format:** einzelne `SKILL.md` (YAML front matter mit `name` und `description`, dann Anweisungen) oder **ZIP** mit `SKILL.md` im Stammverzeichnis plus Skripten, Vorlagen oder Referenzdokumenten. Upload auf dem Build-Tab unter Skills; häufigste Upload-Fehler: ungültiges Front Matter, fehlender `name` oder `description`.
- **Verfeinern:** falsche oder ausbleibende Aktivierung → Beschreibung; richtige Aktivierung, falsche Antwort → Anweisungen. Vorgefertigte Skills in der Quelldatei ändern und per **Replace** hochladen.
- **Wiederverwendung:** Jeder Agent hält eine eigene Kopie; Updates per Download und Replace. Tools nach ihrer **Rolle** statt nach internem Namen referenzieren und Abhängigkeiten früh nennen. Für das Unternehmen eine Source of Truth (Skill-Bibliothek mit Ownern).

### Workflows und Human in the Loop

Agent Reasoning passt für kontextabhängige Fragen, Zusammenfassungen und die Wahl zwischen Tools; ein **Copilot Studio workflow** passt, wenn Felder, Format oder Reihenfolge fest sind, Nachrichten gesendet oder Datensätze geändert werden, Bestätigung oder Audit verlangt ist. Die meisten Agenten kombinieren beides.

- **Agent-aufrufbar:** Trigger **When an agent calls the flow**, Abschluss **Respond to the agent** mit **Asynchronous response = Off** und Antwort innerhalb von **100 Sekunden**; veröffentlicht mit Status **Ready** (Draft → Publishing → Ready, bei Fehler Error – ein Entwurf steht Agenten nicht zur Verfügung).
- **Vertrag:** wenige Eingaben mit präzisen Beschreibungen (Zweck, Format, „Do not guess or infer this value“); feste Vorlagen gehören in die Connector-Aktion. Für folgenreiche Aktionen **Ask the end user before running** = Yes.
- **Testen:** Node-Test führt nur die gewählte Aktion aus und veröffentlicht nichts; ein Whole-Workflow-Test kann vorher speichern und veröffentlichen – beide nutzen Live-Connectoren.
- **Request for information** (Add a step > Human review): pausiert den Workflow, bis die zugewiesene Person antwortet (Title, Message, Assigned to; Eingabetyp nach Bedeutung des Werts). Nur Personen im eigenen Tenant via Outlook; bei mehreren Zugewiesenen zählt die erste Antwort. Ohne Antwort erreicht der Lauf keinen Zweig. End-user confirmation klärt, *ob ein Tool läuft*, die In-Workflow-Entscheidung, *ob die Aktion ausgeführt werden darf* – sie gehört an den Entscheidungspunkt. Dauert eine Prüfung Stunden, darf sie nicht vor *Respond to the agent* stehen.

### Tools, MCP und Wissen

- **Kleinste passende Komponente:** Wissen beantwortet Fragen aus Inhalten, Tools lesen aktuelle Daten oder ändern Systeme, ein Connected Agent übernimmt Arbeit, die ein anderer verantwortet. Lesen und Schreiben getrennt planen. Eigene Tools auf dieser Harness sind derzeit MCP-Tools und Workflows.
- **Connector-Aktionen:** Die Aktion definiert, was das Tool tut, die Verbindung ist der authentifizierte Zugang. Nur benötigte Aktionen freigeben (z. B. *Get item* per SharePoint-ID, *Create item*). Durch Richtlinien gesperrte Tools erscheinen deaktiviert – das Kreuzsymbol nennt die Einschränkung; Admin fragen.
- **Beschreibungen steuern die Auswahl, nicht den Zugriff.** Fehlersuche schichtweise: Routing → Inputs → Results → Connection.
- **Anmeldedaten:** End-User-Credentials bei individuellen Berechtigungen und Protokollierung unter der Person; Maker-Credentials für Systeme ohne eigenen Nutzerzugriff – Rechte minimal halten.
- **MCP:** passt, wenn kein Connector existiert und ein Server die Fähigkeiten bereitstellt. Tool-Namen und -Beschreibungen schreibt der Server-Owner; der Maker steuert Server-Name/-Beschreibung, Tool-Schalter und Anweisungen. Die Zahl gleichzeitig laufender Server je Unterhaltung ist begrenzt – überzählige werden im Turn übersprungen. Bei geänderten Tools den Server-Eintrag bearbeiten (liest die Tool-Liste neu ein).
- **Wissen:** SharePoint-Änderungen kommen automatisch an, Uploads sind Kopien; der Dokumenttitel ist ein Auswahlsignal (Titel in der Sprache der Fragen). Synced Copilot Connectors indexieren in Graph, Federated Connectors holen live. Diagnose im **Activity trace** (Preview, Maker-Ansicht): Quellenauswahl, Inhalt, Anweisungen, Zielgruppenzugriff – je Test nur einen Faktor ändern.

### Microsoft IQ

| Fähigkeit | Kontext | Wichtig |
|---|---|---|
| **Foundry IQ** | kuratiertes Wissen aus Knowledge Bases in Microsoft Foundry | Search-Service-Endpunkt + einer von vier Auth-Typen (API key, Client certificate, Service principal, Entra ID Integrated); eine Verbindung je Agent; Tuning im Foundry mit dem Owner |
| **Fabric IQ** (Preview) | Geschäftsentitäten und Daten in Fabric über das Semantic Model | Beschreibungen gegen Foundry IQ abgrenzen („Don't use for questions about pricing …“) |
| **Work IQ** (Preview) | Arbeitskontext aus Dateien, Mails, Meetings, Chats | einmaliges Setup durch Global Administrator, eigene Spending Policy; standardmäßig schreibgeschützt, Schreiben schaltet ein Admin im M365 admin center frei |

Wissensquelle oder IQ? Bei einer Wissensquelle wählt der Maker die Inhalte in Copilot Studio; bei Microsoft IQ nutzt der Agent ein Setup, das ein anderes Team auf einer anderen Plattform pflegt.

## Die Architektur der Standard-Harness: Wie ein Copilot-Studio-Agent aufgebaut ist

Ein Agent auf der Standard-Harness besteht aus wenigen Bausteinen, die immer wieder auftauchen. Wer ihre Rollen sauber trennt, kann fast jede Prüfungsfrage einordnen.

```
        Nutzer (Teams, Microsoft Copilot, Web, Custom Website, Konversation oder autonom)
                                  │
   ┌──────────────────────────────┴───────────────────────────────┐
   │  Orchestrierung (generative orchestration)                    │
   │  liest Namen + BESCHREIBUNGEN und wählt zur Laufzeit:         │
   │  Topic · Tool · Wissensquelle · Child/Connected Agent         │
   └──────┬───────────────┬───────────────┬───────────────┬───────┘
          │               │               │               │
   ┌──────┴─────┐  ┌──────┴──────┐  ┌─────┴──────┐  ┌─────┴──────────┐
   │ Topics     │  │ Tools       │  │ Knowledge  │  │ Agents         │
   │ Canvas mit │  │ Connectors, │  │ SharePoint,│  │ Child Agents   │
   │ Knoten:    │  │ REST, MCP,  │  │ Dataverse, │  │ (im Agenten)   │
   │ Frage, Be- │  │ Agent Flows,│  │ Copilot    │  │ Connected      │
   │ dingung,   │  │ Prompts,    │  │ Connectors,│  │ Agents (extern:│
   │ Nachricht, │  │ Computer    │  │ Real-time, │  │ Copilot Studio,│
   │ Karte, Tool│  │ Use, Skills │  │ AI Search  │  │ Foundry, Fabric│
   │ HTTP, Redi-│  │             │  │            │  │ Agents SDK,A2A)│
   └────────────┘  └─────────────┘  └────────────┘  └────────────────┘
          │               │               │               │
   ┌──────┴───────────────┴───────────────┴───────────────┴───────┐
   │ Plattform: Power-Platform-Umgebung · Lösungen (ALM) · DLP ·    │
   │ Sicherheitsrollen · Authentifizierung · Copilot Credits        │
   └──────────────────────────────────────────────────────────────┘
```

Die Zusammenhänge, die man verinnerlicht haben sollte:

- **Drei Integrationskategorien, nach Zweck gewählt.** *Tools* lassen den Agenten etwas *tun* (Datensatz abrufen, Ticket aktualisieren, Nachricht senden). *Knowledge sources* lassen ihn *Fragen beantworten* aus autoritativen Inhalten. *Agents* lassen ihn *Reasoning delegieren*. Die Kategorien sind additiv – ein Agent nutzt typischerweise alle drei.
- **Beschreibungen sind das Routing-Signal.** Bei generativer Orchestrierung entscheidet der Orchestrator anhand von Name und Beschreibung, wann er ein Tool, eine Wissensquelle oder einen Agenten aufruft. Die häufigste Ursache für ausbleibende oder falsche Aufrufe ist eine vage Beschreibung. Gute Beschreibungen sind spezifisch (Domäne, Anfragetypen), abgrenzend (keine Begriffe angrenzender Domänen) und in der Sprache der Nutzer formuliert.
- **Agentenebene vs. Topic-Ebene.** Tools auf der Tools-Seite des Agenten kann der Orchestrator jederzeit automatisch aufrufen; Tools in einem Topic-Knoten laufen an einem definierten, kontrollierten Punkt. Dasselbe gilt für Agenten: automatisch per Beschreibung oder explizit per Redirect-Knoten.
- **Generativ vs. klassisch.** Generative Orchestrierung ist Standard und Voraussetzung für MCP. Der klassische Modus reagiert auf Trigger-Phrasen und ruft Aktionen nur aus Topics.
- **Governance ist eine Designentscheidung.** DLP-Richtlinien bestimmen je Umgebung, welche Connectors erlaubt sind; der Anmeldemodus (Nutzer- oder Maker-Anmeldedaten) bestimmt, auf welche Kanäle veröffentlicht werden kann; beim Anbinden weiterer Agenten gelten Least Privilege, minimaler Kontext und menschliche Freigabe für folgenreiche Aktionen. All das gehört an den Anfang, nicht ans Ende eines Projekts.
- **Lebenszyklus.** Agenten, Agent Flows und Prompts leben in Lösungen und wandern per Export/Import oder Pipelines zwischen Umgebungen; Environment variables und Connection references halten umgebungsspezifische Werte heraus. Child Agents teilen den Lebenszyklus ihres Parents, Connected Agents haben einen eigenen.
- **Kosten.** Copilot Credits sind die Abrechnungseinheit – auf der Standard-Harness für Laufzeitaktivitäten wie Gespräche, Wissensabruf, Agent-Flow-Aktionen, Prompt-Modelle, Computer-Use-Schritte, Evaluationsläufe. Modellwahl und Testfrequenz sind deshalb auch Kostenentscheidungen.

## Konversation: Topics, Antworten und Karten

### Topics und Knoten

Ein **Topic** ist ein diskreter Gesprächspfad, ohne Code auf dem **Authoring-Canvas** modelliert: Trigger, **Question**-Knoten (ein Wert je Turn, erzwingt eine erkannte Auswahl), **Condition**-Knoten (Verzweigung anhand von Variablen), **Message**-Knoten, Tool-Knoten, **Send HTTP request**, **Generative answers**, **Ask with Adaptive Card** und Agent-Redirects. Ein Agent startet mit sieben Custom- und neun System-Topics (Kernfunktionen wie *Conversational boosting*, *On Error*, *Require user to sign in* – nicht abschaltbar). Topics sind je Agent isoliert; migriert wird nur der ganze Agent über eine Lösung. Der **Topic checker** zeigt Fehler direkt auf dem Canvas; die Topics-Liste zeigt Status, Fehlerzahl und wer gerade bearbeitet.

**Variablen:** Topic-Variablen (`Topic.OrderNumber`) gelten im Topic und nehmen Tool-Outputs, HTTP-Antworten, Karteneingaben und Child-Agent-Outputs auf; globale Variablen gelten über Topics hinweg; Systemvariablen wie `System.User.DisplayName`, `User.Id`, `User.IsLoggedIn` liefert die Plattform. Eingefügt per `{x}`, geprüft in Bedingungen, transformiert mit Power Fx.

### Zwei Wege zu KI-Antworten: Generative answers und Custom prompts

| | Generative answers node | Custom prompt (Prompt builder) |
|---|---|---|
| Frage | „Was sagen unsere Inhalte dazu?“ | „Welche Aufgabe soll die KI auf diesen Daten ausführen?“ |
| Arbeitsweise | durchsucht Wissensquellen, synthetisiert geerdete Antwort mit Zitaten | führt Instruktionen auf Eingaben aus: klassifizieren, extrahieren, zusammenfassen – sucht nichts |
| Ort | Knoten im Topic (Add node > Advanced) | Tool (Tools > Add a tool > New tool > Prompt), im Topic als Tool-Knoten |
| Steuerung | Custom instructions (Ton, Format, Umfang) | Instructions + Input-Variablen + Modellwahl |
| Modell | vorgegeben | Mini / General / Deep oder Foundry-Modell |

**Generative answers node:** Er läuft dort, wo Wissensabruf im bekannten Ablauf stattfinden soll – anders als *Conversational boosting*, das agentenweit feuert, wenn kein Topic passt (generative Antworten als Fallback). Quellen am Knoten (**Data sources > Edit**) haben Vorrang vor den Agentenquellen, die nur Fallback sind, wenn der Knoten keine eigenen hat; zu viele Knotenquellen verwässern die Relevanz. Quellentypen: AI general knowledge, SharePoint (Graph Search, Entra-Auth), Documents (Dataverse-Uploads) und – hinter **Classic data** – Azure OpenAI on your data, Bing Web Search, Bing Custom Search, **Custom data**. Findet der Knoten nichts, antwortet er „keine Information gefunden“ statt auf allgemeines Wissen zurückzufallen (außer AI general knowledge ist Quelle); für Topics, die immer weiterhelfen müssen, folgt ein Condition-Knoten mit Fallback oder Eskalation.

**Custom data** ist der Weg zu proprietären APIs und Legacy-Systemen: Daten selbst abrufen (HTTP-Request-Knoten oder Power-Automate-Flow) und als Power-Fx-Tabelle mit den Spalten `Content` (Pflicht), `ContentLocation` (Zitat-URL) und `Title` übergeben – andere Strukturen akzeptiert der Knoten nicht. Ein Set-variable-Knoten mit `ForAll` mappt die JSON-Felder. **Nur die ersten drei Datensätze werden verwendet, positionsbasiert** – die Abfrage muss vorher filtern und ranken (z. B. Nutzerfrage als Query-Parameter). Faustregel: HTTP-Request bei einem einfachen Aufruf mit einer ForAll-Formel; Flow bei Aggregation über mehrere Quellen, Pagination oder Geschäftsregeln.

**Custom instructions** stehen im Data-source-Panel des Knotens (bis 8.000 Zeichen, mit Topic-Variablen und Power Fx) und steuern **Ton**, **Format** und **Umfang** – etwa „formal, Aufzählungspunkte bei mehreren Schritten, nicht über die Quellen hinaus spekulieren“. Sie gelten nur für diesen Knoten, nicht für andere Knoten, Topics oder Conversational boosting. Wirksam sind nur beobachtbare, messbare Verhaltensvorgaben: „Be helpful and professional“ ändert nichts; inkonsistente Formate bedeuten, dass das Format nicht spezifiziert ist. Immer mit *Test your agent* über die Bandbreite der Fragen prüfen.

**Custom prompts** brauchen drei Signale: eine feste Ausgabestruktur (Label, Anzahl Stichpunkte, extrahierte Felder), Reasoning getrennt vom Wissensabruf, ggf. ein besonderes Modell. Im **Prompt builder**: Instructions mit Platzhaltern (`{clauseText}`), *Add input*, *Test your prompt* mit Beispielen und Randfällen, *Save*. Im Topic als Tool-Knoten Eingaben aus Topic-Variablen mappen, Ausgabe benennen (`Topic.ClassificationResult`) und mit einem Condition-Knoten verzweigen. Modellkategorien: **Mini** (GPT-4.1 mini, Standard, Basisrate – schnelle, moderat komplexe Aufgaben), **General** (GPT-4.1, Standardrate – komplex/multimodal, Bild- und Dokumentanalyse), **Deep** (GPT-5 reasoning, Premiumrate – reasoning-intensiv). Über **Connect a model from Microsoft Foundry** (+ im Modell-Dropdown) lässt sich eines von über 1.800 Modellen anbinden: **Model deployment name** und **Base model name** exakt wie in Foundry; Foundry-Kosten und DLP beachten.

### Tools, Agent Flows und HTTP-Aufrufe aus Topics

Ein Topic kann von sich aus kein externes System erreichen – das leisten Tools. Tool-Typen: Connectors (vorgefertigt/custom), Agent Flows, Prompts, REST APIs (Preview), MCP, Computer Use (Preview). Zwei Tools gibt es nur im Topic: **Create search query** (schreibt die letzte Nutzernachricht mit Kontext in eine strukturierte Suchanfrage um) und **Perform custom search** (liefert Rohtreffer der konfigurierten Quellen als Variable – ein Verarbeitungsschritt zwischen Abruf und Antwort, den der Generative-answers-Knoten nicht hat).

Das Ein-/Ausgabemuster ist bei allen Tools gleich: Inputs aus Topic-Variablen füllen, nur die benötigten Outputs in klar benannte Variablen speichern, danach verzweigen. **Authentifizierung:** *End user authentication* (Standard – Nutzer meldet sich beim ersten Aufruf an, sieht nur seine Daten) oder *Maker-provided credentials* (alle agieren als Maker; für geteilte Ressourcen; setzt einen authentifizierten Kanal voraus). Der Dataverse-Connector ist Premium.

| Muster | Wann | Kernregel |
|---|---|---|
| **Connector-Tool** | ein Schritt: Lookup, Statusprüfung, Update | vorgefertigt sofort nutzbar; Custom Connector über dieselben Schritte |
| **Agent Flow** | mehrere koordinierte Schritte, Verzweigung, aus mehreren Topics aufrufbar | Trigger *When an agent calls the flow*, Aktion *Respond to the agent* mit **Asynchronous response = Off**, deklarierte Parameter, Solution-Flow – sonst fehlt der Flow im Tool-Picker |
| **Send HTTP request** | Ad-hoc-REST-Aufruf in einem Topic, kein Connector/OpenAPI/MCP | nicht teilbar, schwerer wartbar |

**100-Sekunden-Grenze:** Ein Agent Flow muss innerhalb von 100 Sekunden antworten; das Topic wartet am Action-Knoten. *Respond to the agent* markiert die synchrone Grenze, muss aber nicht der letzte Knoten sein: Aktionen danach laufen asynchron bis zu 30 Tage. Für lange Vorgänge deshalb sofort eine Job-ID zurückgeben und das Ergebnis über ein Polling-Topic nachreichen.

**Send HTTP request** (Add node > Advanced): URL statisch oder per Power Fx (`"https://api…/tracking/" & Topic.TrackingNumber`), Methoden GET/POST/PATCH/PUT/DELETE, Header (Anmeldedaten nie als Literal – **Environment variables** referenzieren, sonst sieht sie jeder Maker auf dem Canvas), Body *No Content* / *JSON Content* / *Raw content* (fehlender `Content-Type: application/json` ist die typische Ursache stillschweigend verworfener Bodies). Antwortschema über **From Sample Data > Get schema from sample JSON**, Speichern unter *Save user response as*, Zugriff per Punktnotation mit IntelliSense. Fehlerbehandlung: Standard **Raise an error** (System-Topic *On Error*, Ablauf stoppt) – für kundenseitige Topics **Continue on error**, Statuscode und Fehlerantwort in Variablen, Condition auf `200`, sonst Fallback-Nachricht. *Request timeout* 30.000 ms, bei langsamen APIs erhöhen.

### Nachrichten formatieren

Der **Message-Knoten** bietet Formatierungsleiste (fett, kursiv, Listen), Variableneinfügung `{x}`, Bilder und Videos (nur öffentliche URLs – interne oder authentifizierte Ablagen kann der Agent nicht laden), **Message variations** (zufällige Auswahl mehrerer Formulierungen mit gleichem Inhalt) und **Quick replies** (Vorschlagsbuttons mit Title/Text/Type). Quick Replies *führen*, der Question-Knoten *zwingt* – wer eine Auswahl erzwingen muss, nimmt den Question-Knoten. Manche Kanäle zeigen Quick Replies nicht oder gekürzt; die Nachricht braucht immer einen Textpfad.

### Adaptive Cards

**Adaptive Cards** sind ein offenes JSON-Kartenformat, das Teams, Outlook, Power Apps und andere Hosts nativ rendern. In Copilot Studio baut man sie im visuellen Designer (Vorschau, Element-Toolbox, Eigenschaften) und feilt in der JSON-Ansicht nach (`wrap`, `spacing`, `style: emphasis`, `minHeight`). Zwei Rollen:

- **Informativ** im Send-a-message-Knoten: Anzeige, Konversation läuft weiter. Layout-Elemente Container, ColumnSet, Column; Inhaltselemente TextBlock, Image. Regel: **drei bis fünf Datenpunkte je Karte**, vergleichbare Werte per ColumnSet nebeneinander. Werte werden per Power Fx aus Topic-Variablen gebunden; Transformationen (z. B. Einheit anhängen) vorher in eine Variable rechnen, nicht inline. Mehrere Karten als **Carousel** (nebeneinander, eine nach der anderen – eigenständige Elemente) oder **List** (vertikal – zum Vergleichen, bei zwei bis drei Karten).
- **Interaktiv** im **Ask with Adaptive Card**-Knoten: Eingabeelemente `Input.Text`, `Input.Number`, `Input.Date` (YYYY-MM-DD), `Input.Time` (HH:MM), `Input.Toggle`, `Input.ChoiceSet` plus **Action.Submit**. Mehrere Werte in einem Turn statt mehrerer Question-Knoten. Je Element entsteht eine Topic-Variable aus der ID – deshalb beschreibende camelCase-IDs (`leaveType` → `Topic.leaveType`). Pflichtfelder über *Required*. Dynamische Auswahllisten: `"choices": "=Topic.AvailableLeaveTypes"` mit einer Tabelle aus `title` und `value`. **Immer** direkt danach ein Condition-Knoten, der leere Pflichtvariablen abfängt (nicht abgesendete Karte). Bei mehreren Karten hintereinander eine eindeutige ID im `data`-Payload von Action.Submit mitschicken und beim Verarbeiten prüfen.

**Kanäle und Schemaversionen:** Teams und Live Chat rendern maximal **v1.5**, der Web-Kanal **v1.6**. Elemente neuerer Versionen scheitern stillschweigend oder die Karte fällt auf Text zurück – der Designer warnt nicht. Der Test-Bereich rendert mit der Web-Engine (v1.6) und taugt nicht als Teams-Test; der Authoring-Canvas rendert v1.6 gar nicht. Empfehlung: Bei Teams-Einsatz **alle Karten auf v1.5** designen (Option 1); Kanal-Erkennung mit zwei Kartenvarianten nur, wenn die v1.6-Vorteile den Pflegeaufwand rechtfertigen. Der Web-Kanal unterstützt kein `Action.Execute` – `Action.Submit` verwenden. Immer im echten Zielkanal testen (Teams braucht Publish).
## Integration: Handeln in externen Systemen

### Die Aktionsmuster im Vergleich

| Muster | Am besten für | Kern-Trade-off |
|---|---|---|
| **Prebuilt connector** | gängige Microsoft- und Drittdienste (Teams, SharePoint, Dataverse, ServiceNow …) | große Ergebnismengen verlangsamen Antworten; Drittanbieter fragen Nutzer nach Anmeldedaten |
| **Custom connector** | eigene REST-API, die **mehrere** Agenten (und Flows, Apps, Logic Apps) nutzen | Einrichtungsaufwand für Einzelfälle; muss mit Makern geteilt sein (Can view/Can edit) |
| **REST API tool** (Preview) | Einzelintegration einer proprietären API ohne Connector-Verpackung | nur in Copilot Studio (Umgebungs-Tools-Seite), nicht für Power Automate/Power Apps/Logic Apps; OpenAPI v2 (v3 wird konvertiert), Auth None/API key/OAuth 2.0; nur benötigte Endpunkte auswählen |
| **Agent flow** | deterministische Mehrschrittsequenzen, Genehmigungen, parallele Zweige, große Dateien | Fehlerpfade explizit entwerfen; Rate-Limits der APIs; Payload-Größenlimits; Copilot-Credits statt Power-Automate-Lizenz |
| **MCP server** | zentral verwaltete Tools für viele Agenten | nur generative Orchestrierung; Topics können MCP nicht aufrufen; Beschreibungen serverseitig; Streamable HTTP |
| **Send HTTP request** | schneller Einzelaufruf in einem Topic | nicht teilbar, schwer wartbar |
| **Computer use** (Preview) | nur eine Oberfläche, keine API | nicht deterministisch; zuerst RPA prüfen |
| **Bot Framework skills** | bestehende Pro-Code-Komponenten wiederverwenden | C#, Azure-Bot-Service-Kosten, ALM außerhalb der Power Platform |

Entscheidungsweg: Zuerst den Connector-Katalog prüfen. Kein Connector → brauchen mehrere Agenten die API? Ja → Custom Connector; nein (und nicht produktiv) → REST-API-Tool. Feste Schrittfolge oder Genehmigung → Agent Flow. Zentraler Tool-Server vorhanden oder geplant → MCP; explorativ → erst Connector/REST. Keine API → Computer Use (nach RPA-Prüfung). Muster sind kombinierbar: Ticket-Connector + Teams-Connector + Agent Flow im selben Agenten.

**Tool-Konfiguration:** Name (erscheint in Logs), **Beschreibung** (Routing-Signal – „Use this tool to submit IT service requests … including incident reports and hardware replacement“ statt „Creates records in Dynamics 365“), Inputs standardmäßig *Dynamically fill with AI* (alternativ fester Wert, Variable, Power Fx). **AI prompts** als Tool geben – anders als der Orchestrator mit festem System-Prompt – volle Kontrolle über Modell, Ausgabeformat und Grounding.

**Connectors in zwei Rollen:** als Tool (Aktion ausführen) und als Wissensquelle (Live-Daten abfragen, Preview). „Bestand ändern“ → Tool; „aktuellen Bestand beantworten“ → Real-time-Wissensquelle.

### Authentifizierung und Governance

**Anmeldemodus je Tool:** *User-provided* (Standard; Agent handelt als jeweiliger Nutzer, Datenzugriff folgt seinen Rechten – z. B. Teams-Nachricht kommt von der Person) oder *Maker-provided* (alle unter einer Identität; für Systeme mit geteiltem Servicekonto). Maker-Anmeldedaten setzen einen **authentifizierten Kanal** voraus – auf anonyme Kanäle lässt sich ein solcher Agent nicht veröffentlichen, und die Option erscheint bei anonymer Konfiguration gar nicht (Details > Additional details > Credentials to use). Beide Modi können im selben Agenten koexistieren. Verbindungen teilt man in Power Apps unter Connections mit *Can use + share*.

| Integrationstyp | Auth-Optionen |
|---|---|
| Power Platform connectors | Entra-ID-Verbindungen; user- oder maker-provided |
| REST API tools | None, API key (Header oder Query), OAuth 2.0 |
| MCP servers | None, API key, OAuth 2.0 (Dynamic discovery / Dynamic / Manual) |
| Azure AI Search | Access key, Client certificate, Service principal, Microsoft Entra ID Integrated |
| Copilot connectors (Wissen) | Scope `ExternalItem.Read.All` in authentifizierten Kanälen |

**DLP** (Data Loss Prevention): Admins klassifizieren Connectors je Umgebung als **Business**, **Non-business** oder **Blocked**. Blocked ist nirgends nutzbar; Business und Non-business dürfen nicht kombiniert werden. Durchsetzung in Echtzeit beim Hinzufügen – ein in Dev erlaubter Connector kann in Prod blockiert sein, deshalb vor dem Design prüfen; sonst Admin einbinden oder anderes Muster (REST-Tool, MCP) prüfen. Zweiter Hebel: **Control maker-provided credentials** – erzwungen, müssen alle Tools vom Endnutzer authentifiziert werden. **Teams-Besonderheit:** Bei benutzerdefinierter AD-Authentifizierung gibt es kein SSO für Connector-Tools; Nutzer melden sich je Connector manuell an.

### MCP: zentrale Tool-Server

**Model Context Protocol** standardisiert, wie Tools und Ressourcen beschrieben, entdeckt und aufgerufen werden. Ein Server veröffentlicht seine Fähigkeiten einmal; verbundene Agenten entdecken sie automatisch, und Änderungen des Betreibers propagieren ohne Neuveröffentlichung – ideal, wenn viele Agenten dieselben Tools brauchen und ein Plattformteam den Server besitzt. Komponenten: **Tools** (aufrufbare Funktionen) und **Resources** (dateiähnliche Daten – nicht eigenständig aufrufbar, sondern nur als Ausgabe eines Tools); **Prompts** unterstützt Copilot Studio nicht.

Einschränkungen, die die Prüfung liebt: nur **generative Orchestrierung** (kein klassischer Modus); **Topics können MCP-Server nicht aufrufen**; Tool-Beschreibungen kommen vom Server und sind in Copilot Studio **nicht editierbar** (bei vagen Beschreibungen hilft nur der Betreiber); nur **Streamable HTTP** (SSE seit August 2025 nicht mehr unterstützt); ohne bestehenden Server ist der direkte API-Weg schneller.

**Anbindung** (Tools > Add a tool > New tool > Model Context Protocol): Servername (Label für Maker), **Serverbeschreibung** (liest der Orchestrator zur Laufzeit – als Routing-Regel schreiben, das primäre Signal für den Server), Server-URL. Alternativ der Katalog **vorgefertigter Microsoft-MCP-Connectors** (Dataverse, Dynamics 365, Outlook, GitHub, Teams) ohne URL und Beschreibung, darunter **Work IQ** (Mail, Calendar, Teams; Preview; Microsoft-365-Copilot-Lizenz und Admin-Freischaltung nötig).

**Authentifizierung als Vertrauenshierarchie:** *None* (Netzwerkperimeter; nicht für sensible Daten), *API key* (Type Header/Query, Parameter name wie `x-cs-apikey`; der Wert ist nicht Teil der Konfiguration – jeder Nutzer gibt beim ersten Aufruf seinen Schlüssel ein), *OAuth 2.0* mit Sub-Typen **Dynamic discovery** (DCR mit Discovery-Endpunkt – bevorzugt), **Dynamic** (DCR ohne Discovery; Authorization-/Token-URL manuell), **Manual** (kein DCR; Client-ID, Secret, alle URLs, Scopes; Callback-URL beim IdP registrieren).

**Tool-Scoping:** Standardmäßig ist **Allow all** an – alle Tools verfügbar, neue automatisch. Aus = Einzelschalter, neue Tools bleiben deaktiviert bis zur Prüfung; kleinerer Entscheidungsraum für den Orchestrator und Least Privilege. Eine Governance-Entscheidung, keine reine Bedienoption.

### Agent Flows: deterministische Automatisierung

Ein **Agent Flow** ist eine strukturierte, deterministische Schrittfolge (gleiche Eingaben → gleiche Ausgaben), gebaut und verwaltet in Copilot Studio, abgerechnet über **Copilot Credits nach ausgeführten Aktionen** – keine Power-Automate-Lizenz. Gleiches Connector-Ökosystem wie Cloud-Flows, lebt in Lösungen (Versionierung, Export/Import), kann aber nicht kopiert, geteilt oder mit Co-Ownern/Run-only-Rechten versehen werden. Passend, wenn ein Prozess repetitiv, mehrstufig, vorhersagbar und ereignisgesteuert ist; braucht er echtes Urteilsvermögen, ist KI-Reasoning besser.

**Trigger:** *Instant* (manuell oder von Agent/Flow/App; Eingabeparameter Text, Yes/No, File, Email, Number, Date – per Ellipsen-Menü optional, Text mit Werteliste; *Run a flow from Copilot* macht den Flow direkt zum Agenten-Tool), *Scheduled* (Zeitplan), *Automated* (Ereignis). Trigger-Einstellungen: Concurrency control, **Trigger conditions** (Ausdrücke, die wahr sein müssen, bevor der Flow überhaupt startet – Filter ohne Aktionsverbrauch), Retry policy.

**Aktionen:** Built-in tools (Control: Schleifen, Verzweigung, Datenoperationen, Child Flows), Connectors, AI capabilities (Text generieren, Prompt ausführen, Dokumente verarbeiten), **Human in the loop** (Approval, Request for Information – pausieren bis zur menschlichen Eingabe). Jede Aktion sofort beschreibend umbenennen („Get requester profile“ statt „Get user profile (V2)“) – die Namen erscheinen im Dynamic-Content-Picker aller Folgeschritte.

**Erstellen:** per natürlicher Sprache (Copilot schlägt Trigger und Aktionen vor; „When X happens, do Y“, Connectors nennen; *Keep it and continue*, Verbindungen prüfen, *Create*, *Save draft*, *Publish*) oder im visuellen Designer (+ New agent flow, Trigger wählen); beide landen im selben Designer mit Copilot-Pane. Der Flow-Name wird beim Einsatz als Tool der Standard-Toolname – ein klarer Name (Trigger + Zweck) verbessert das Routing.

**Logik:** **Dynamic content** (Blitz oder `/`) = Ausgaben vorheriger Schritte; **Expressions** (fx) für Verkettung, Formatierung, Berechnung (Copilot erzeugt sie aus Beschreibungen); **Condition** (True/False), **Switch** bei mehr als zwei Pfaden; **parallele Zweige** für unabhängige Aktionen, zusammengeführt über **Run after** – das auch Fehlerpfade ermöglicht (Zweig scheitert → Fallback statt Abbruch); **Apply to each** (endliche Liste, sicher) und **Until** (immer Iterations-/Zeitlimit setzen, sonst Endlosschleife). Im Settings-Tab jeder Aktion: Timeout, Retry, Run after; bei *Respond to agent* der Asynchronous-Modus.

**Betrieb:** **Version history** (Snapshot je Save in Dataverse, Restore ohne Verlust späterer Arbeit); **Flow checker** (Fehler blockieren Publish, Warnungen nicht – aber prüfen); **Test** (Manually oder Automatically mit echtem Ereignis; beide Zweige jeder Bedingung testen – der False-Zweig fällt in Produktion am häufigsten still aus; Standardaktionen verbrauchen im Test keine Credits, Prompt Builder schon). Monitoring-Tabs: **Overview** (Stammdaten, Verbindungen, Flow ein/aus, **Savings rule** – Zeit-/Kostenersparnis je erfolgreichem Produktionslauf; nur lösungsbasierte Flows, Testläufe zählen nicht), **Activity** (jeder Lauf mit Drill-through), **Analytics** (Trends: Läufe, Fehlerrate, Dauer). **Cloud-Flow konvertieren:** Flow in Lösung, Credits in der Umgebung, im Power-Automate-Portal Plan auf Copilot Studio – dauerhaft, nicht umkehrbar.

### Computer Use: Bedienen statt Integrieren

**Computer use** lässt einen Agenten Web- und Desktop-Anwendungen wie ein Mensch bedienen: Screenshot → Reasoning → Aktion, in einer Schleife bis zum Abschluss oder bis menschliche Eingabe nötig ist. Weil jeder Zyklus frisch vom Bildschirm ausgeht, passt sich der Agent an verschobene Layouts und unerwartete Dialoge an. Läuft auf einer Windows-Maschine, meist **autonom** (bei Konversation werden Reasoning und Screenshots im Chat geteilt). Nur wenn kein API/Connector existiert – Legacy-ERP/CRM, Webformulare ohne API, interne Portale, installierte Windows-Apps (WinForms/WPF/Win32; Citrix/Java eingeschränkt), Cross-System-Workflows. **Vorher RPA prüfen:** Desktop-Flows sind besser bei stabiler Oberfläche und regelbasierter Logik; Computer Use, wenn Oberflächen variieren, Entscheidungen vom Bildschirminhalt abhängen oder Selbstkorrektur nötig ist.

Grenzen: **nicht deterministisch** (ca. 80 % Erfolg web, 35 % desktop; komplexe UI-Elemente sind typische Fehlerquellen), **nicht idempotent** (Vorab-Check in die Anweisungen bei schreibenden Aufgaben; Human Supervision als Gate vor irreversiblen Submits), **Prompt Injection** durch Bildschirminhalte (primäre Verteidigung: **Access control allow list**).

**Konfiguration** (Tools > Add tool > New tool > Computer use): aufgabenorientierter Name; Beschreibung für den Orchestrator; **Modell** (Kosten: 5 Credits je Schritt Standard, 15 Premium – ein Vier-Schritt-Task 20 bzw. 60); **Instructions** (jeden Screen, Button, Schritt benennen; volle URL/App-Name; nummerierte Liste; variable Werte als **Inputs** `{employeeId}`; „Proceed with each step without asking for confirmation“; Fallback-Sätze wie „If the Submit button is not visible, scroll down“); **Machine**: *Hosted browser* (Experimente, nur Edge-Web), **Cloud PC pool** (Windows 365 for Agents – empfohlen; automatisch provisioniert, Entra-joined, Intune; Preview; bis zu zwei Pools und 50 Freistunden; Provisionierung bis 30 Min.), *Bring your own machine* (Power Automate for desktop ≥ 2.61, „Enable for computer use“ – **deaktiviert Desktop-Flows** auf der Maschine; Läufe sequenziell); *Credentials to use* Maker-provided (Standard) oder End user. **Stored credentials** (nie im Anweisungstext): Power Platform internal storage oder **Azure Key Vault** (produktiv: zentrale Verwaltung, Rotation). **Access control**: Allowlist von URLs (Wildcards `*.contoso.com`) und Apps – beschränkt die Interaktion, nicht die Navigation.

**Monitoring:** Activity-Bereich > Lauf > **Activity map** und **Transcript** (Reasoning + Screenshots je Schritt). Seitenpanel (bei Dataverse-Logging): **Session replay**, **Activity** (Aktionstyp, Koordinaten, Zeitstempel, Screenshot – zeigt, welches Element getroffen wurde), **Summary** (Dauer, Aktionszahl, Eskalationen, Maschine), **Websites and applications**, **Credentials used**, **Export session logs**. **Human supervision:** Review-Anfrage per Outlook-Mail (Link zur Activity Map) oder inline – probabilistisch, kein Sicherheitsgarant; Reviewer geben nie Anmeldedaten ein; häufige Anfragen = unklare Anweisungen. **Logging** (Power Platform admin center > Settings > Products > Features > Computer Use): *Store logs in Dataverse* (Standard an), Verbosity *All data* / *Data without screenshots* / *Minimal*, Aufbewahrung Standard **sieben Tage** (0 oder -1 = unbegrenzt – vor Go-live an Compliance anpassen), **Send audit logs to Microsoft Purview** (Aktivität `CUAOperation`).
## Wissen: Agenten in Unternehmensdaten erden

### Quellentypen im Überblick

| Quelle | Am besten für |
|---|---|
| SharePoint, Dataverse, Dateiuploads, öffentliche Websites | Inhalte, die bereits dort liegen |
| **Copilot connectors** | Nicht-Microsoft-Inhalte (ITSM, Wikis, Projekttools, Repos), semantisch in Microsoft Graph indexiert, **zitierbar** |
| **Power Platform connectors als Real-time-Wissen** (Preview) | Live-Daten zur Laufzeit ohne Replikation |
| **Azure AI Search** | organisationseigener Vektorindex für semantische/hybride Suche |
| Unstrukturierte Daten | OneDrive/SharePoint-Dateien in Dataverse vektorisiert; Drittanbieter-Wissensartikel über Connectors |

Jede Wissensquelle bekommt Name und **Beschreibung** – der Orchestrator nutzt sie, um Fragen der richtigen Quelle zuzuordnen („Woodgrove Bank's IT knowledge base, including IT procedures, escalation guides, and service resolution articles“).

### Copilot connector vs. Real-time connector

| Dimension | Copilot connector | Real-time Power Platform connector |
|---|---|---|
| Muster | „search and index“ – Inhalte einmal ingestiert, in Graph indexiert | Live-API-Aufruf je Frage; nur Metadaten (Tabellen/Spalten) indexiert |
| Am besten für | Wissensdatenbanken, Dokumentation, Wikis, Ticketarchive – statisch bis langsam veränderlich | Kontostände, Bestände, Ticketstatus – häufig wechselnd; wenn Replikation verboten ist |
| Aktualität | indexiert (Sync-Verzögerung) | live |
| Zitate | ja, einzelne Elemente | nicht inhärent |
| Replikation | ja, in Microsoft Graph | nein, Daten bleiben in der Quelle |
| Admin-Abhängigkeit | Admin konfiguriert im Microsoft 365 admin center; Maker wählen nur aus | Maker/Admin legen Verbindungen an; DLP entscheidet |
| Identität | – | Abruf unter der Identität des Fragenden; Quellrechte gelten |

Typische Falle: falsche Quelle für die Datennatur – Copilot Connector für häufig wechselnde Daten → veraltete Antworten; Real-time für große Referenzbestände → langsam und ohne Zitate. Über 100 vorgefertigte Copilot Connectors; eigene per Agents Toolkit, SDK oder APIs. **Publishing-Schritt:** In Kanälen mit manueller Authentifizierung (Teams, authentifizierter Web-Chat) den Graph-Scope **`ExternalItem.Read.All`** eintragen – sonst liefert der Connector zur Laufzeit nichts. Mit Microsoft-365-Copilot-Lizenz kann der Admin *Tenant graph grounding with semantic search* aktivieren. Real-time-Quellen: Status *In progress* → *Ready*; Premium-Connectors brauchen Lizenz; wird ein Connector per DLP blockiert, funktionieren darauf basierende Quellen nicht mehr.

### Azure AI Search

Für Dokumentsammlungen, die im eigenen Index bleiben müssen (z. B. Compliance-Tresor) mit Kontrolle über Embedding-Pipeline und Relevanz-Tuning. **Immer über „Create new connection“** anbinden – manuelle Eingabe von Endpoint und API-Key erzeugt eine fehlerhafte **Umgebungsverbindung**, die den Azure-AI-Search-Dialog für alle Agenten der Umgebung blockieren kann und sich im Produkt nicht löschen lässt (Recovery: externen Zugriff zurücksetzen oder Agent neu anlegen). Authentifizierung: **Microsoft Entra ID Integrated** (empfohlen – Identität des Nutzers, keine Schlüsselrotation), Access Key (nicht produktiv), Client Certificate, Service principal. Ein Index je Verbindung; integrierte Vektorisierung (Index-Erstellung ist Aufgabe des Azure-Admins); **Semantic ranker** für natürlichsprachliche Anfragen (erst in Azure AI Search aktivieren, tierabhängig). **Zitate:** Copilot Studio prüft zuerst `metadata_storage_path`, sonst ein anderes Feld mit vollständiger URL; Nutzer brauchen Zugriff auf die Ziel-URLs. Private Endpunkte über VNet-Unterstützung im Power Platform admin center.

## Multi-Agent-Lösungen

### Wann mehrere Agenten?

Die Designfragen sind auf beiden Harnesses gleich: Braucht eine Fähigkeit einen eigenen Agenten, und wie koordinieren die Agenten? **Mit einem Agenten starten** und vor einer Aufteilung die kleinste Änderung versuchen – Beschreibungen und Anweisungen schärfen, ein Tool oder eine Wissensquelle ergänzen. Strukturelle Signale für eine Aufteilung (ein einzelnes kann genügen): getrennte **Team-Ownership**, große getrennte Domänen mit eigenem Wissen und eigenen Tools, abweichende Zugriffs- oder Governance-Anforderungen, **Wiederverwendung** durch mehrere Primäragenten. Auf der Standard-Harness kommen eigene Konfiguration, eigener Lebenszyklus und nachlassende **Routing-Genauigkeit** hinzu – Faustregel ab etwa **30–40 Aktionen** (Topics, Tools, Agenten), früher bei ähnlichen Beschreibungen; vor dem Aufteilen Beschreibungen prüfen und gegen eigene Evaluationen testen. Kosten jeder Delegation: ein zusätzlicher **Orchestrierungs-Hop** (Latenz, die je nach Anwendungsfall das Nutzererlebnis beeinträchtigt) und mehr Test-, Management- und Governance-Aufwand.

### Umsetzung je Harness

| Situation | Standard harness | GitHub Copilot harness |
|---|---|---|
| gleiches Team, nur vom Primäragenten genutzt, kein eigener Lebenszyklus | **Child agent** | **Anweisungen, Skill oder Tool** im Primäragenten |
| anderes Team, Wiederverwendung, bereits veröffentlicht | **Connected Copilot Studio agent** | **Connected Copilot Studio agent** (derzeit die einzige Verbindungsart) |
| auf anderer Plattform gebaut | passender Verbindungstyp: Foundry, Fabric, Agents SDK (Preview), A2A | – (derzeit nur Standard-Harness) |
| Agent als definierter Schritt einer Automatisierung | Redirect-Knoten im Topic, *Run an agent* im Agent Flow, Cloud Flow über den Copilot-Studio-Connector (*Execute Agent and wait*) | **Agent node** in einem Copilot-Studio-Workflow; der Connector unterstützt diese Agenten nicht |

**Connected Agents auf der GitHub-Copilot-Harness:** Primär- und Zielagent auf dieser Harness, in derselben Umgebung; Zielagent veröffentlicht mit **Allow other agents to connect** (wirksam nach Speichern und Veröffentlichen) und im Besitz des Makers oder mit ihm geteilt. Teilen setzt *Authenticate with Microsoft*, eine Lizenz für die Empfänger und Publish in *Teams + Microsoft 365* voraus; Geteilte können ansehen und testen, nicht bearbeiten. Delegation hängt an Name und Beschreibung des Connected Agents, Nachricht und Kontext sowie den Anweisungen des Primäragenten – mit Nachrichten innerhalb, außerhalb und an der Grenze testen.

**Agent node:** *An existing agent* (veröffentlicht, wiederverwendet oder fremd verantwortet) oder *New agent for this workflow* (inline, auf den Workflow beschränkt; Agent-Node-Evaluationen nur hier). Ein Inline-Agent kann **Request human assistance when unsure** nutzen – er eskaliert per E-Mail an den Connection Owner und wartet; verlangt eine Richtlinie eine bestimmte Person, ist *Request for information* die bessere Wahl. Die Antwort steht späteren Workflow-Schritten zur Verfügung.

### Child Agents vs. Connected Agents

| | Child agent | Connected agent |
|---|---|---|
| Wo | im Parent (Agents > Add an agent > New child agent) | separat veröffentlicht; Copilot Studio (gleiche Umgebung), Foundry, Fabric, Agents SDK, A2A |
| Ownership | dasselbe Team | ggf. anderes Team, andere Plattform, andere Organisation |
| Lebenszyklus | mit dem Parent gespeichert, getestet, veröffentlicht – kein eigenes ALM | eigener Publish-Zyklus, eigene Einstellungen; für mehrere Orchestratoren nutzbar |
| Kontext | teilt Kontext und Lösung; Inputs/Outputs direkt | Gesprächsverlauf wird standardmäßig mitgegeben (abschaltbar) |
| Latenz | keine zusätzlichen Hops | Orchestrierungs-Hops |
| Limits | eigene Tool-Limits je Orchestrierungsebene | eigene Orchestrierung, evtl. andere Rechte als der Parent |
| Wann | ein Team besitzt alles, nichts wird separat veröffentlicht, Tools/Wissen logisch gruppieren | Fähigkeit existiert bereits, gehört anderem Team, braucht eigenen Zyklus oder Wiederverwendung |

Beide lassen sich kombinieren: Connected Agents pro Fachbereich, die intern Child Agents nutzen. „Ein Topic behandelt ein Skript, ein Child Agent eine Domäne.“

### Child Agents konfigurieren

- **Name** spezifisch („Order Status Agent“), **Beschreibung** als Routing-Signal – konkrete Domäne, Anfragetypen, keine Begriffe angrenzender Agenten; vage → fängt Falsches, zu eng → verpasst Richtiges. Boundary-Fälle testen.
- **When will this be used?**: **The agent chooses – Based on description** (Standard, dynamisch, robust gegen Formulierungen) oder **explizite Trigger** für Determinismus: An activity occurs, A message is received, A custom client event occurs, The conversation changes, It's invoked, **It's redirected to**, **The user is inactive for a while** (proaktives Nachfragen – per Beschreibung nicht möglich), A plan completes, An AI-generated response is about to be sent. Dazu **Condition** (z. B. nur in Teams; Builder oder Power Fx) und **Priority**. Reihenfolge: Activity-Trigger → Message/Client-Event/Conversation/Invoked → The agent chooses; innerhalb einer Stufe Erstellungsreihenfolge, sofern keine Priority (kleiner = höher).
- **Instructions** steuern die Ausführung (die Beschreibung das Routing); mit `/` Tools, Variablen, Formeln referenzieren. **Tool-Konflikt:** Ist ein Tool auch dem Orchestrator sichtbar, ruft er es evtl. direkt auf und umgeht die Child-Instructions – *Allow agent to decide dynamically when to use this tool* deaktivieren, dann nur explizite Aufrufe. Wissen und Tools beim spezifischsten Agenten halten.
- **Inputs** (Display name, Description, Data type, Required) – standardmäßig bekommt der Child nur die Nutzernachricht; Advanced: **Should prompt user** (Child fragt selbst), Condition/Condition not met prompt (Validierung), How many reprompts, Action if no entity found. **Outputs** (Name, Beschreibung, Typ); bei Redirect landen sie automatisch in Topic-Variablen.
- **After running**: *Don't respond* (Standard – Outputs fließen weiter), *Write the response with generative AI*, *Send specific response*, *Send an adaptive card* (tabellarische Outputs).
- **Testen:** *Show activity map when testing* zeigt Plan, gewählten Agenten, Inputs und Outputs; Fehlleitung = Beschreibungen anpassen, testen, wiederholen. **Agent redirect node** (Add node > Add an agent) ruft einen Child unbedingt auf, übergibt Inputs aus dem Topic; das Topic setzt danach fort (Hybrid: Topic sammelt/verifiziert, Child verarbeitet). **Enabled**-Schalter für Wartungsfenster und gestaffelte Rollouts (Konfiguration bleibt); **Delete** ist endgültig – Redirect-Knoten vorher prüfen.

### Koordinationsmuster

Entscheidend ist, **wie viel vom Prozesspfad vor der Laufzeit feststeht**.

| Faktor | Orchestrator/Subagent | Workflow-oriented |
|---|---|---|
| Prozess | offen, dynamisch | vordefiniert, deterministisch |
| Routing | Agent entscheidet zur Laufzeit | Workflow-Engine (Power Automate, Logic Apps, Foundry-Workflows, Topics) legt fest |
| Varianz | akzeptabel | gering – strikte Reihenfolge |
| Auditierbarkeit | moderat | stark – jeder Schritt explizit |
| Typisch | Routing, Beratung, Sales-Copilot | Genehmigungen, Compliance-Audits, Vertragsprüfung in fester Reihenfolge |
| Human-in-the-loop | optional | über Genehmigungsgates |
| Formen | – | seriell (Quality Gates, strikte Reihenfolge) oder konkurrierend (Agenten laufen parallel, der Workflow kombiniert die Ergebnisse – Quorum/Voting) |

Orchestrator/Subagent ist falsch bei strikter Reihenfolge, starken Abhängigkeiten zwischen Schritten oder wenn eine konstante Erfolgsrate gefordert ist. Unabhängig vom Muster ist das Hinzufügen von Agenten eine **Governance-Entscheidung**: Least Privilege für jeden Agenten und Tool-Aufruf, nur den nötigen Kontext übergeben, menschliche Freigabe für folgenreiche agentenübergreifende Aktionen, Auditierbarkeit und End-to-End-Nachverfolgbarkeit.

### Verbindungsoptionen (Standard-Harness)

| Option | Wann | Voraussetzungen / Besonderheiten |
|---|---|---|
| **Existing Copilot Studio agent** | anderes Team, eigener Zyklus, gleiche Umgebung | gleiche Umgebung, veröffentlicht, **Let other agents connect to and use this one** (Settings > General), Besitz/Freigabe. Der Orchestrator speichert eine **lokale Kopie der Beschreibung**, die nicht synchronisiert – bei Scope-Änderungen manuell aktualisieren |
| **Microsoft Foundry agent** (Preview) | spezialisierte Modelle/Reasoning | Agent im **neuen** Foundry-Portal (Legacy Azure AI Studio → 404), **Project endpoint URL** + **Agent ID**; Agent ID später ohne Neuanlage änderbar; Datenverarbeitung und Responsible-AI-Review klären |
| **Microsoft Fabric Data agent** (Preview) | konversationelle Abfragen über OneLake (SQL/DAX/KQL) | Fabric-Verbindung, **F2+** (oder P1+) mit Fabric, veröffentlichter Agent; erzwingt Nutzer-Berechtigungen und Purview; **nur generative Orchestrierung – kein Topic-Redirect**; nicht in Microsoft 365 Copilot |
| **Microsoft 365 Agents SDK agent** (Preview) | codebasierte Agenten | Anbindung über Messaging-Endpunkt |
| **A2A protocol agent** | Partner-/Fremdplattform-Agent mit eigenem Reasoning | Endpoint-URL; Agent Card wird automatisch geladen |

**Betrieb verbundener Agenten:** Jeder Agent hat eigene Transkripte – Korrelation beim Debugging früh planen; der Gesprächsverlauf geht standardmäßig mit (je Verbindung abschaltbar). Routing-Diagnose: Activity Map zeigt Fehlleitung → Beschreibungsproblem, kein Verbindungsproblem; überlappende Wörter („compliance“) durch spezifische, nicht überlappende Formulierungen ersetzen; bei hartnäckiger Mehrdeutigkeit ergänzend Routing-Hinweise in den Orchestrator-Instructions (Agenten namentlich nennen). **Enabled** für Wartung (Konfiguration bleibt), **Disconnect agent** endgültig (Reconnect = komplett neu anlegen; der Zielagent selbst bleibt unberührt).

### A2A: Agent-zu-Agent über Plattformgrenzen

Das **Agent2Agent-Protokoll** ist ein offener Standard für Delegation an einen externen, **opaken** Agenten: kein Funktionsaufruf mit Rückgabewert, sondern eine Aufgabe, die der Partneragent mit eigenem Reasoning und eigenen Tools bearbeitet und als agentengenerierte, kontextbezogene Antwort zurückgibt. Konzepte: **Agent card** (JSON unter `{endpoint}/.well-known/agent.json` – Name, Zweck, Fähigkeiten, Endpunkt; wird beim Eingeben der URL automatisch geladen), **Tasks** (Arbeitseinheit), **Context ID** (Gesprächskontinuität über Turns), **Message content parts** (Text, Tool-Ergebnisse, Metadaten, Verlauf).

| | Connector | MCP | A2A |
|---|---|---|---|
| Was wird aufgerufen | API-Endpunkt | Tools/Daten eines Servers | ein Agent |
| Was kommt zurück | Rohdaten | Einzelergebnisse, vom Orchestrator synthetisiert | agentengenerierte Antwort |
| Kontrolle | – | Orchestrator wählt Tools | externer Agent orchestriert selbst (opak) |
| Multi-Turn | einzelne Anfrage | begrenzt | voll (contextId) |
| Discovery | – | – | Agent Card, dynamische Fähigkeitsverhandlung |

Anbindung: Agents > Add an agent > Connect to an external agent > Agent2Agent, Endpoint-URL (öffentlich oder über On-premises data gateway), Name/Beschreibung prüfen und schärfen („Handles live shipment tracking for orders fulfilled by Northwind Traders …“ statt „Handles shipment queries“), Authentifizierung **None** (nur Sandbox), **API key** (Header-/Query-Name plus Wert) oder **OAuth 2.0** (Client-ID, Secret, Authorization-, Token-, Refresh-URL). Bleiben Name/Beschreibung leer: Agent-Card-URL im Browser prüfen, ggf. manuell eintragen. **Testen** mit Prompts, die delegiert werden sollen, solchen, die intern bleiben sollen, und Randfällen; die Activity Map bestätigt die Delegation. **Responsible use:** Der komplette Gesprächsverlauf geht standardmäßig mit – enthält er z. B. Kontonummern aus früheren Schritten, mit dem Partner klären, was er verarbeitet und behält, die Datenverarbeitungsvereinbarung prüfen und die Entscheidung dokumentieren; Observability und ein Eskalationspfad zu Menschen für hochriskante Delegationen. Troubleshooting: keine Delegation oder unerwartete Antworten → Beschreibung schärfen; Auth-Fehler → Header/Key/OAuth prüfen; Card nicht gefunden → URL; Verbindungsfehler → Netzwerk/Gateway.
## Betrieb: Testen, Veröffentlichen, Verwalten

### Preview, Evaluate, Monitor

| Tab | Zweck | Merkmale |
|---|---|---|
| **Preview** | schnelle, informelle Checks beim Bauen | interaktiver Chat; keine Metriken, nicht wiederholbar |
| **Evaluate** (produktionsreife Preview, GitHub-Copilot-Harness) | Qualitäts-Baseline vor dem Release, Regressionen nach Änderungen | gespeichertes **Test set** aus **Conversations**, Testmethode **General quality**, läuft unter dem **Profil des angemeldeten Nutzers**; jeder Lauf wird separat gespeichert und verglichen |
| **Monitor** | Trends aus echten Gesprächen | schon vor dem Publish zu öffnen, Produktionsdaten nach dem Publish; Sitzungen (letzte 28 Tage), Engagement, Laufdauer, Erfolgsrate, Reaktionen, Tool-Nutzung, Credits |

Der Preview-Tab unterstützt interaktives Testen, führt aber kein gespeichertes, bewertetes Testset aus wie der Evaluate-Tab.

**Testset-Design:** je Interaktionstyp mindestens eine Konversation – In-scope-Antwort, Mehrdeutigkeit/Klärung, Out-of-scope-Grenze, Eskalation, **Delegation an einen Connected Agent** und **Delegationsgrenze** (ähnliche Anfrage, die der Hauptagent selbst behandelt) – also positive *und* negative Routing-Tests. Zuerst geschäftskritische und häufige Anfragen, dann schwierige Fälle; Vorfälle zu Testfällen machen. Wege: **CSV-Upload** (Vorlage, max. 5 MB), **Quick conversation set** (10 Unterhaltungen aus Beschreibung, Anweisungen und Topics) oder manuell – über *Add conversations* kombinierbar. Erwartete Antworten sind nur Referenz für die manuelle Prüfung: **General quality vergleicht nicht mit ihnen** und zeigt weder Quellen noch Tool-Nutzung (dafür den Activity trace in Preview). **User profile:** Das Profil des aktuell angemeldeten Nutzers führt die Evaluation aus und ruft Tools und Verbindungen auf – ein anderes lässt sich nicht auswählen. Für typische Nutzerrechte abmelden und mit einem passenden Testkonto anmelden, sonst bleiben Berechtigungsfehler unsichtbar. Unterstützt werden *No authentication* und *Authenticate with Microsoft*, nicht *Authenticate manually*.

**Ergebnisse lesen:** Muster statt Einzelfälle suchen; Antwort, Zitate, gewähltes Tool, Tool-Ergebnis und Fehler prüfen (kein Einblick in das private Reasoning). Relevanz und Vollständigkeit sind Qualitäten für die Prüfung, keine separaten Teil-Scores.

| Signal | Prüfen |
|---|---|
| Irrelevant response | Instructions zu breit/eng oder ohne Kontext |
| Incomplete response | Wissen fehlt oder wurde nicht abgerufen |
| Unsupported response | Instructions und Wissen |
| falsche Fähigkeit | Tool-Name/Beschreibung passt nicht |
| falscher Agent | überlappende Beschreibungen, Konflikt mit Instructions |
| Delegationsfehler | Connected Agent nicht veröffentlicht, nicht geteilt, nicht verfügbar, andere Umgebung |
| Capability-Fehler | Verbindung, Berechtigung, Konfiguration |

**Monitor-Probleme nach Typ trennen, bevor man etwas ändert:** **Quality defect** (Instructions/Wissen – auf Preview reproduzieren, in Evaluate aufnehmen), **Runtime failure** (Verbindung, Konfiguration, externer Dienst), **Permission failure** (Nutzer ohne Zugriff – mit typischem Nutzer testen), **Capacity failure** (Credits/Agentenlimit – Admin im Power Platform admin center). „Instructions bearbeiten behebt keine fehlenden Berechtigungen, und eine Verbindung zu ändern ergänzt kein fehlendes Wissen.“ Nach jeder Korrektur das Testset erneut ausführen; unerwartete Szenarien aus Monitor als neue Konversationen aufnehmen. Evaluationen verbrauchen Credits – zu Meilensteinen ausführen, Preview für Zwischenchecks.

**Triage von Evaluationsfehlern:** zuerst die Gesundheit des Laufs prüfen (Wissenszugriff, Tool-Fehler, gültige Authentifizierung des Profils, richtige Umgebung). Dann zuordnen: **Evaluation setup** (Autor der Evaluation – z. B. abgelaufene Verbindung des Profils), **Agent configuration** (Agent-Builder), **Platform limitation** (Plattformteam). Reihenfolge: Safety und Compliance → Kern-Geschäftsszenarien → schlechteste Evaluation → wiederkehrende Fehler.

**Modellmigration:** vorher **Acceptance gates** festlegen (Pass-Rate, kritische Szenarien, blockierende Fehler, Latenz, Safety, Verbrauch, Sign-off), ein **Regression set** wählen und die Baseline mit dem aktuellen Modell ausführen und exportieren – nach dem Wechsel lässt sie sich nicht rekonstruieren. Kandidat mit demselben Set, Profil und denselben Annahmen in einer nicht produktiven Kopie testen. Ein ähnlicher Gesamtscore genügt nicht: Neue Modelle legen Anweisungen wörtlicher aus, wählen andere Tools, ändern Länge und Format – einzelne Regressionen lesen; ein Abbruch der Migration ist ein legitimes Ergebnis.

### Monitoring und Telemetrie

- **Credits auf dem Monitor-Tab** sind die maßgebliche Abrechnungszahl (wenige Aktualisierungen täglich); Preview und Evaluate zeigen Schätzungen nahezu in Echtzeit. Die Aufschlüsselung nach Erlebnis zeigt, ob ein Anstieg aus Produktion, Preview-Tests oder Evaluationen stammt.
- **Sitzungen und Transkripte:** nur die letzten 28 Tage; Transkripte werden nach bis zu 28 Tagen gelöscht – rechtzeitig herunterladen. Zugriff braucht die Rolle **Bot Transcript Viewer** (nur Admins vergeben sie beim Teilen) und die Umgebungseinstellung, die Ownern und Bearbeitern Transkripte zeigt.
- **Diagnose aus Sitzungsevidenz:** Quality defect (lief, aber falsch – falsche Quelle, falsches Tool, falsche Eingaben im Inputs-Panel) vs. Runtime failure (Status Failed oder Error-Node: Authentifizierung, Quellzugriff, Timeout, Moderation). Verbesserungen: Baseline evaluieren, eine gezielte Änderung, erneut evaluieren, veröffentlichen und in Produktion bestätigen.
- **Application Insights:** Agent-level-Telemetrie nur auf der Standard-Harness; **Environment-level telemetry** (Preview) für beide Harnesses – Voraussetzungen u. a. Managed Environment, Public Cloud, keine unauthentifizierten oder Multi-Tenant-Konfigurationen, eigene Ressource je Umgebung. Spans: **InvokeAgent** als Wurzel, **ExecuteTool** und **OutputMessages** darunter (gemeinsame `operation_Id`); Unterhaltungen über `gen_ai.conversation.id`.
- **Wert kommunizieren:** jede KPI einem **Value driver** zuordnen – Efficiency, Quality, Revenue, Strategic; Baseline vor dem Go-live aus eigenen Geschäftsdaten, keine rein theoretische Zeitersparnis.

### Veröffentlichen und validieren

**Publish** auf dem Build-Tab öffnet den Dialog *Publish agent*; dort die Kanäle auswählen und konfigurieren, bevor man bestätigt. Publish erzeugt eine Live-Version des gespeicherten Entwurfs; spätere Änderungen erreichen Nutzer erst nach erneutem Veröffentlichen. Vorher: Evaluation abgeschlossen, Wissen/Tools/Workflows konfiguriert, Nutzerrechte auf die Ressourcen bekannt, Organisationsrichtlinien für Kanäle/Admin-Freigabe bekannt. **Teams and Microsoft Copilot** im Publish-Dialog konfigurieren. **Veröffentlichen und Verteilen sind getrennte Prüfungen:** Nutzer brauchen zusätzlich einen erlaubten Sharing- oder Katalogpfad. Standard-Harness-Steuerungen wie *Availability options* oder *Built with Power Platform* sind auf der GitHub-Copilot-Harness nicht vorauszusetzen – die angezeigten Optionen nutzen und den Verteilpfad mit dem Admin klären.

**Validieren als veröffentlichter Nutzer** – nicht als Autor oder Admin: Authentifizierung, Wissensabruf, Zitate (Links erreichbar), Tool-/Workflow-Ausführung, Scope-Grenzen, Eskalation. Fehlerklassen: **Permission failures** (SharePoint/Dataverse nicht zugänglich), **Connection failures** (Connector braucht Re-Authentifizierung für andere Identität), **Configuration gaps** (andere Umgebung, Datenregion, Lizenzstufe). Verhindert die Tenant-Richtlinie Installation oder Katalog, gilt Publish nicht als Verfügbarkeit.

**Kanäle je Harness:** Die GitHub-Copilot-Harness bietet Microsoft 365 Copilot und Teams, die Demo-Website und Web-Apps per iframe; SharePoint, Mobile- und native Apps über Direct Line, Messaging-Plattformen und Dynamics 365 Customer Service nur die Standard-Harness. Hängt ein Plan an solchen Kanälen, ist die Harness Teil der Readiness-Entscheidung.

### Governance und Sicherheit

- **Ebenen:** Tenant-Admins setzen Datenrichtlinien (nicht authentifizierte Nutzung, Kanäle, Wissensquellen, Connectors), Umgebungs- und Agent-Einstellungen wirken nur innerhalb dieser Grenzen – fehlt *No authentication*, hat eine Richtlinie die Option entfernt.
- **Governance zones:** Zone 1 (Citizen Development – private, schreibgeschützte Agenten aus eigenen Inhalten), Zone 2 (Partnered Development – IT-freigegebene Maker mit Coach für andere Teams, genehmigte geteilte Datenquellen), Zone 3 (Professional Development – große, geschäftskritische Agenten, Standard-ALM, stärkste Kontrollen). Die Zone folgt Zweck und Risiko, nicht der Abteilung.
- **Environment groups** tragen Zonen-Regeln auf viele Umgebungen; veröffentlichte Regeln werden lokal schreibgeschützt; jede Umgebung gehört zu genau einer Gruppe. Mit **Environment routing** landen neue Developer-Umgebungen automatisch in einer Gruppe. Ein blockiertes Publish nicht durch Umzug in eine laxere Umgebung umgehen – Agent anpassen oder Admin mit Begründung kontaktieren.
- **Authentifizierung:** Standard-Harness mit drei Optionen (inkl. *Authenticate manually* für Entra ID V2 oder andere OAuth-2.0-Anbieter) und *Require secured access*; die GitHub-Copilot-Harness mit zwei Optionen (kein anderer Identitätsanbieter) und Web-Channel-Sicherheit mit zwei Secrets auf dem Tab *Safety & access*. Teams + Microsoft 365 unterstützt nur *Authenticate with Microsoft*. **Authentication for agents** (Preview, PPAC > Security > Identity and access) schränkt die Optionen je Umgebung oder Gruppe ein.
- **Microsoft Entra Agent ID:** automatisch für neue Standard-Harness-Agenten; Connector-Berechtigungen, Sign-in-Logs, Conditional Access – erzwungen nur in Teams.
- **Agent inventory** (PPAC: Manage > Inventory bzw. Manage > Copilot Studio): Entwürfe und veröffentlichte Agenten mit Owner, Umgebung, Publish-Status, Authentifizierung, Kanälen, Sharing, Fähigkeiten; Harness-Spalte nur in der Admin-Center-Ansicht. **Microsoft Agent 365** registriert Copilot-Studio-Agenten automatisch und deckt auch andere Plattformen ab. **Blockieren** ist reversibel (Maker können weiter öffnen und testen, niemand nutzt ihn in Kanälen); Purview protokolliert Governance-Aktionen.

### Responsible AI

- **Prinzipien als Designentscheidungen:** Fairness, Reliability and safety, Privacy and security, Inclusiveness, Transparency, Accountability (wer überwacht, prüft, korrigiert). Microsoft liefert Sicherheitskomponenten (Grounding, Content-Safety-Filter, Guardrails); der Kunde verantwortet den Einsatz – Freigaben für folgenreiche Aktionen, Automatisierung möglichst auf umkehrbare Aufgaben begrenzen.
- **Moderation level:** prüft Eingabe und Antwort auf schädliche Inhalte (Fehlercode `ContentFiltered`), nicht auf Richtlinienkonformität oder Genauigkeit – dafür Anweisungen, Wissensumfang und Tool-Berechtigungen. Standard-Harness: Agent-, Knoten- und Prompt-Level, Ausnahmen im engsten Scope; GitHub-Copilot-Harness: nur agentweit; wirksam nach Speichern und Veröffentlichen.
- **Modellwahl:** Use tags **Deep** (mehrstufiges Reasoning, höchste Latenz/Kosten), **Auto** (gemischte Workloads), **General** (Alltagschat, niedrigste Kosten); Release types *Experimental* und *Preview* nicht in Produktion, GA ohne Tag, *Default* als Fallback, *Retired* bis zu einen Monat; *Cross-geo* = Verarbeitung außerhalb der eigenen Geografie möglich.
- **Allow ungrounded responses** (Standard-Harness, generative Orchestrierung): aus = Antworten in Turns ohne Wissensquelle oder Tool werden blockiert, auch manche Folgefragen.
- **Transparenz:** Begrüßung für KI-Offenlegung, Zweck, Grenzen; *User feedback* auf *Safety & access* aktivieren. Offenlegung ersetzt keine Freigabe.

### Klassische Verwaltung: Umgebungen, Rollen, Sicherheit, Analytics

- **Umgebungen:** Agenten werden in der gewählten Umgebung erstellt; für den Bau braucht man die Rolle **Agent author** (Copilot-Studio-Rollen: Agent author, Agent contributor, Agent transcript viewer; im Power Platform admin center unter Security roles > Members). Beim Teilen eines Agenten mit einem Nutzer ohne Rechte wird **Environment maker** zugewiesen (mit Hinweis). Zum Chatten braucht niemand eine Freigabe.
- **Zugriff:** *All agent managers* oder *Everyone in my organization*. **Authentifizierung** (Settings > Security > Authentication; wirksam nach Publish): **No authentication** (jeder mit Link; nur öffentliche Ressourcen), **Authenticate with Microsoft** (Entra ID für Teams automatisch – **nur Teams-Kanal**; Standard neuer Agenten), **Authenticate manually** (jeder OAuth2-Anbieter: Entra ID, Microsoft-Konto, Google, Facebook, eigener Dienst – für alle Kanäle). **Require users to sign in** erzeugt ein System-Topic, das zu Beginn anmeldet und `User.Id`, `User.DisplayName`, `User.Email`, `User.IsLoggedIn` u. a. liefert; sonst die Authenticate-Aktion an beliebiger Stelle (einmal pro Sitzung). Manuelle Einrichtung mit Entra ID: App-Registrierung mit Redirect URI `https://token.botframework.com/.auth/web/redirect` (Web), Client Secret, Application (client) ID; in Copilot Studio Service Provider *Azure Active Directory v2*, optional Token exchange URL (SSO) und Scopes.
- **Web channel security:** Demo- und Custom-Website-Kanal sind sofort für jeden mit der Agent-ID erreichbar; **Require secured access** erzwingt Direct-Line-Secrets oder daraus erzeugte Tokens (Deaktivieren dauert bis zu zwei Stunden).
- **Analytics** (klassisch): **Summary** (Sitzungen, Engagement-, Resolution-, Escalation-, Abandon-Rate), **Customer Satisfaction**, **Sessions** (Rohdaten mit Transkripten), **Billing**. Eine **abgerechnete Sitzung** beginnt mit einem Nutzer-Topic und endet nach 30 Minuten ohne Nachricht, nach 60 Minuten Gesamtdauer oder nach mehr als 100 Turns.
- **Generative-AI-Einstellungen:** Modus *Classic* vs. *Generative*; **Content moderation** Low (kreativer) / Medium / High (präziser, öfter keine Antwort); Image input; Enhanced search results (Microsoft-365-Copilot-Tenants).
- **Monitor and diagnose:** Topics-Liste zeigt Status, Fehler und Bearbeiter; Klick auf die Fehlerzahl öffnet den Canvas mit dem Topic checker.
- **Entities und Flows (klassisch):** vorgefertigte Entities erkennen Alter, Farben, Zahlen, Namen; Dataverse-Tabellen erreicht ein Agent nur über Flows (*Call an action*; nur Flows der Lösung sichtbar).

### ALM

- **Umgebungsplan:** Entwicklung und Test in Sandbox-Umgebungen (Developer-Umgebung für einen einzelnen Maker), Produktion vom Typ Production; Trial läuft nach 30 Tagen ab, die Default-Umgebung gehört nicht in den Lebenszyklus. Test und Produktion sind **Managed Environments**. Zugriff über Sicherheitsgruppen (Nicht-Mitglieder werden deaktiviert; Rollen weiterhin nötig).
- **Pipeline host:** eigene Production-Umgebung, getrennt von der Entwicklung, in derselben Geografie; jede Umgebung gehört zu genau einem Host. Geteilte Pipelines im Custom Host. Pipelines exportieren eine Version bei der ersten Anfrage und promoten **dasselbe Managed-Artefakt** durch die Stufen; nicht in andere Tenants (dafür Azure DevOps oder GitHub Actions for Power Platform).
- **Delegated deployment:** Stufe läuft nach Freigabe als **Service principal** oder Stage Owner (Stage Owner kann keine OAuth-Connection-References deployen); Approval-Flow ab *OnApprovalStarted*, *UpdateApprovalStatus* mit 20 (genehmigt) oder 30 (abgelehnt). **Gated extensions** fügen eigene Prüfschritte ein.
- **Publisher und Prefix** vor der ersten Komponente anlegen – Ownership wandert nicht zwischen Publishern, Namen sind danach fix. Unmanaged nur in der Entwicklung; eine Managed-Lösung nicht in die Umgebung mit der Unmanaged-Lösung importieren. Vor dem Export *Add required objects*.
- **Connection references** liefern die Verbindung je Umgebung, **Data-Source-Environment-Variables** Site und Liste; Werte reisen nicht in der Lösung, sondern werden je Zielumgebung gesetzt. Secrets aus Azure Key Vault zur Laufzeit. Nicht deployt werden u. a. Application-Insights-Einstellungen, manuelle Authentifizierung, Web-Channel-Sicherheit, Kanäle und Freigaben.

### Kosten

- **Copilot Credits** auf allen Harnesses, aber unterschiedlich gemessen: Die GitHub-Copilot-Harness rechnet als einzige **ab Build-Zeit** ab (LLM-gestütztes Erstellen, Preview, Evaluation); manuelle Konfiguration startet kein Modell. **B2E-Ausnahme** nur für Standard- und Copilot-Chat-Harness.
- **Laufzeittreiber:** Modell je Aufgabe, Menge an Organisationskontext, Anzahl und Häufigkeit von Tool-Aufrufen, Orchestrierungskomplexität – sie verstärken sich; Schätzung über repräsentative Szenarien und den **Copilot Credits estimator**. Build-Verbrauch ist ein Richtungssignal, keine Abrechnungsgarantie.
- **Admin-Steuerung:** Tenant-Pool (Pay-as-you-go oder Prepaid), Verteilung auf Umgebungen, Monatslimit je Agent, Benachrichtigungen, **Stop usage** – im Power Platform admin center (Licensing > Copilot Studio). Hat eine Umgebung keine Credits mehr, antworten veröffentlichte Agenten nicht mehr und Maker können weder natürlichsprachlich bauen noch Preview oder Evaluationen ausführen.

### Lösungen auf der Standard-Harness

- **Lösungen** tragen den Agenten samt Subkomponenten (Topics, Entities, Flows) zwischen Dev, Test und Prod: *Add existing > Agent*, neue Topics später per **Add required objects**; Subkomponenten nicht in Power Apps manuell ändern (Export scheitert). Export als **managed** für Test/Produktion; Import über *Import solution*. Topics allein lassen sich nicht migrieren. Agent Flows und Prompts sind ebenfalls lösungsfähig.
- **Umgebungsstrategie:** Dev/Test/Prod trennen; **Environment variables** (Werte wie Site-URLs, API-Keys) und **Connection references** (Connector-Konten je Umgebung) früh anlegen.
- **Power Platform Pipelines** bewegen Lösungen mit optionaler Genehmigung; Maker stellen Deployment-Anfragen, Admins konfigurieren.
- **DLP**, **rollenbasierter Zugriff/Sharing** (Maker teilen auf Agentenebene, Admins über Umgebungsrollen und Sicherheitsgruppen) und **Auditing** (Erstellung, Änderung, Freigabe, Löschung in Microsoft Purview > Audit) gehören zur Governance.

## Entscheidungshilfen für die Prüfung

### Welche Harness, welcher Baustein?

| Anforderung | Wahl | Warum nicht die anderen |
|---|---|---|
| mehrstufige, dateiintensive Arbeit, Plan passt sich an Zwischenergebnisse an | **GitHub Copilot harness** | Standard folgt maker-definierten Pfaden |
| strukturierte, wiederholbare Gespräche mit festen Optionen | **Standard harness** (classic oder generative) | Enhanced orchestration nicht nötig |
| Unternehmenswissen in Microsoft Copilot Chat für Mitarbeitende | **Copilot Chat harness** | Mitarbeitende bleiben in ihrer gewohnten Copilot-Oberfläche |
| Kanal SharePoint, Direct Line, Messaging, Dynamics 365 Customer Service | **Standard harness** | GitHub-Copilot-Harness bietet diese Kanäle nicht |
| gleiche Anleitung in mehreren Agenten, eine kanonische Version | **Skill** | Tool = einzelne Aktion |
| feste Reihenfolge, festes Format, Audit | **Workflow** | Skill-Anweisungen erzwingen keine Sequenz |
| Person muss Wert liefern oder entscheiden | **Request for information** im Workflow | End-user confirmation entscheidet nur über den Tool-Aufruf |
| kuratierte Richtlinien in Foundry, die ein anderes Team pflegt | **Foundry IQ** | Upload wäre eine unverwaltete Kopie |
| Kennzahlen aus dem Semantic Model | **Fabric IQ** | Foundry IQ ist für Dokumentwissen |
| Meetings, Mails, Chats der Person | **Work IQ** | Admin-Setup, standardmäßig nur lesend |
| Agent aus einem Workflow aufrufen | **Agent node** | Connector unterstützt GitHub-Copilot-Harness-Agenten nicht |

### Welche Integration?

| Anforderung | Wahl | Warum nicht die anderen |
|---|---|---|
| Fragen aus statischen Artikeln mit Zitaten | **Copilot connector** | Real-time hat keine Zitate; Azure AI Search nur bei eigenem Index |
| Live-Daten, Replikation verboten | **Real-time Power Platform connector** | Copilot Connector kopiert nach Graph und hinkt |
| eigener Vektorindex, Relevanz-Tuning | **Azure AI Search** (Create new connection, Entra ID Integrated) | Connectors bieten keine Pipeline-Kontrolle |
| Aktion mit vorhandenem Connector | **Prebuilt connector tool** | kein Entwicklungsaufwand nötig |
| eigene API für mehrere Agenten/Flows/Apps | **Custom connector** | REST-Tool nur in Copilot Studio |
| eigene API, ein Agent, nicht produktiv | **REST API tool** | Custom Connector = Overhead |
| feste Schrittfolge, Genehmigung, parallele Schritte | **Agent flow** | Connector-Tool = ein Schritt; Flow muss aufrufbar konfiguriert sein |
| Einzelaufruf in einem Topic ohne Connector/OpenAPI/MCP | **Send HTTP request** | nicht teilbar |
| viele Agenten teilen Tools, zentrales Team | **MCP server** | aber nicht aus Topics aufrufbar |
| M365-Kontext (Mail, Kalender, Teams) ohne eigenen Server | **Work IQ** (MCP) | Admin-Setup; auf der Standard-Harness Legacy-Erfahrung mit eigener Abrechnung |
| keine API, stabile UI, regelbasiert | **RPA / Desktop flow** | Computer Use ist nicht deterministisch |
| keine API, variable UI, visuelle Entscheidungen | **Computer use** | Allowlist, Key Vault, Vorab-Check nicht vergessen |
| Partneragent auf fremder Plattform mit eigenem Reasoning | **A2A** | Connector liefert nur Daten, MCP nur Tools |
| Reasoning delegieren, gleiche Umgebung, anderes Team | **Connected Copilot Studio agent** | Child Agent teilt Lebenszyklus |
| Domänen gruppieren, ein Team, kein separates Publish | **Child agent** | Connected Agent = Hops und Governance |
| spezialisiertes Modell für eine Prompt-Aufgabe | **Foundry-Modell im Prompt builder** | Deployment- und Basismodellname |
| ganzer Agent mit Foundry-Reasoning | **Foundry agent** (Preview) | neues Portal, Endpoint + Agent ID |
| konversationelle Abfragen über OneLake | **Fabric Data agent** (Preview) | nur generative Orchestrierung |

### Welcher Knoten oder Mechanismus im Topic?

| Anforderung | Wahl |
|---|---|
| Antwort aus Wissensquellen an definierter Stelle | Generative answers node (Knotenquellen scopen, Condition für „nichts gefunden“) |
| Antwort formen (Ton, Format, Umfang) | Custom instructions am Knoten |
| Klassifizieren/extrahieren mit fester Struktur | Custom prompt als Tool-Knoten |
| Suche mit Nachbearbeitung vor der Antwort | Create search query + Perform custom search |
| API ohne Connector einbinden (Custom data) | HTTP request + Set variable (ForAll) → Content/ContentLocation/Title |
| ein Wert erzwingen | Question node |
| mehrere Werte in einem Turn | Ask with Adaptive Card (+ Condition auf leere Variablen) |
| Vorschläge, keine Pflicht | Quick replies |
| strukturierte Anzeige | informative Adaptive Card (3–5 Datenpunkte, ColumnSet, v1.5 bei Teams) |
| garantierte Übergabe an einen Child Agent | Agent redirect node mit Inputs |
| Fehler eines HTTP-Aufrufs abfangen | Continue on error + Condition auf Statuscode |
| lange laufender Flow | Job-ID zurückgeben, Rest asynchron nach Respond to the agent |

### Welche Stellschraube bei Fehlverhalten?

| Symptom | Ursache | Maßnahme |
|---|---|---|
| Tool wird nie aufgerufen | vage Beschreibung | Beschreibung aus Nutzersicht mit Domäne, Daten, Synonymen |
| falscher Child/Connected Agent | überlappende Beschreibungen | nicht überlappend formulieren; Activity Map; ggf. Orchestrator-Instructions |
| Orchestrator umgeht Child Agent | Tool auch für Orchestrator sichtbar | „Allow agent to decide dynamically“ deaktivieren |
| Flow fehlt im Tool-Picker | Trigger/Solution fehlt | When an agent calls the flow, Respond to the agent (async off), Solution-Flow |
| Flow-Timeout | > 100 s | Job-ID-Muster |
| Karte fehlt in Teams | Schema v1.6 | auf v1.5 designen, im Kanal testen |
| Copilot-Connector liefert nichts in Teams | Scope fehlt | ExternalItem.Read.All in manueller Auth |
| Connected Agent fehlt in Liste | Setting aus / andere Umgebung / unveröffentlicht | Let other agents connect…; gleiche Umgebung; publishen |
| Foundry 404 | Legacy-Portal | im neuen Foundry-Portal neu anlegen |
| Fabric-Redirect ohne Wirkung | Redirect nicht unterstützt | Beschreibung schärfen, generatives Routing |
| Azure-AI-Search-Dialog blockiert | manuelle Verbindung | externen Zugriff zurücksetzen / Agent neu anlegen; künftig Create new connection |
| MCP-Verbindung scheitert | SSE-Transport | auf Streamable HTTP migrieren |
| Premium-Connector in Prod blockiert | DLP | Admin/Reklassifizierung oder anderes Muster |
| Maker-Anmeldedaten nicht wählbar | anonymer Kanal | Authentifizierung konfigurieren |
| Nutzer meldet sich je Connector an (Teams) | custom AD Auth | kein SSO für Connectors – einplanen |
| Evaluation grün, Nutzer Access denied | Evaluation lief unter dem Maker-Profil | abmelden, mit Testkonto anmelden, erneut evaluieren; als Standardnutzer validieren |
| Workflow fehlt als Tool | Status Draft oder falscher Trigger | When an agent calls the flow, Respond to the agent (async off), Publish → Ready |
| Skill aktiviert falsch / gar nicht | Beschreibung | Beschreibung schärfen; bei falscher Antwort die Anweisungen |
| MCP-Server im Turn übersprungen | Limit gleichzeitiger Server | nur benötigte Server anhängen |
| Foundry-IQ-Schritt im Trace, Ergebnis schlecht | Wissensbasis | mit dem Owner in Foundry tunen |
| Credits-Anstieg auf Monitor | Preview- oder Evaluate-Läufe | Aufschlüsselung nach Erlebnis prüfen |
| Publish blockiert durch Richtlinie | Zonen-/Datenrichtlinie | Agent anpassen oder Admin mit Begründung – nicht in laxere Umgebung umziehen |
| Monitor: Erfolgsrate sinkt, Tool scheitert | Runtime failure | Verbindung/Dienst prüfen, nicht Instructions |
| Fehler ohne Tool-Bezug, Kapazitätsmeldungen | Credits erschöpft | Admin: Kapazität/Limits |
| Computer Use dupliziert Einträge | nicht idempotent | Vorab-Check, Supervision als Gate |
| Computer Use: viele Review-Anfragen | unklare Anweisungen | Anweisungen präzisieren |
| Desktop-Flows stoppen | Maschine für Computer Use aktiviert | dedizierte Maschine |

### Häufige Stolperfallen

- Generative answers node ≠ Conversational boosting; Knotenquellen schlagen Agentenquellen; nur die ersten drei Custom-data-Datensätze zählen.
- Custom instructions gelten nur am Knoten und nur mit beobachtbaren Vorgaben; Custom prompts suchen nichts.
- Agent Flows: 100 Sekunden; Asynchronous response aus; keine Copy/Share/Co-Owner; Credits statt Lizenz; Konvertierung von Cloud-Flows ist endgültig.
- HTTP-Request: Anmeldedaten in Environment variables; Raise an error ist Standard; Content-Type-Header bei POST.
- Adaptive Cards: Teams/Live Chat v1.5, Web v1.6; Test-Bereich ≠ Teams; kein Action.Execute im Web; leere Variablen bei nicht abgesendeter Karte.
- Child Agent: Beschreibung = Routing, Instructions = Ausführung; Trigger-Reihenfolge und Priority; Enabled vs. Delete.
- Connected Agent: lokale Beschreibungskopie; Verlauf standardmäßig mit; eigene Transkripte; Least Privilege und minimaler Kontext. Auf der GitHub-Copilot-Harness nur Connected Copilot Studio Agents, keine Child Agents.
- Foundry/Fabric/Agents SDK sind Preview; Fabric ohne Redirect und nicht in M365 Copilot; Foundry-Agent aus neuem Portal.
- Copilot Connector: Admin richtet ein, ExternalItem.Read.All; Real-time: keine Zitate, DLP, Premium-Lizenz; Azure AI Search: Create new connection, metadata_storage_path zuerst.
- MCP: nur generativ, nicht aus Topics, Beschreibungen serverseitig, Streamable HTTP, Allow all als Governance-Entscheidung; begrenzte Zahl gleichzeitiger Server. Work IQ: Global-Admin-Setup, eigene Spending Policy, standardmäßig nur lesend.
- REST API tool nur in Copilot Studio; Custom connector muss geteilt sein; nur benötigte Endpunkte.
- Computer Use: ~80/35 %, nicht idempotent, Prompt Injection → Allowlist; Cloud PC pool empfohlen; BYO-Maschine verliert Desktop-Flows; 5/15 Credits je Schritt; Logs sieben Tage Standard.
- Evaluate: General quality vergleicht nicht mit erwarteten Antworten; Profil = angemeldeter Nutzer (nicht wählbar); keine manuelle Authentifizierung; positive und negative Routing-Tests; Läufe kosten Credits.
- Publish ≠ verfügbar: Veröffentlichen und Verteilen sind getrennte Prüfungen; als Standardnutzer validieren; keine Availability options auf der GitHub-Copilot-Harness voraussetzen.
- Harness: nach der Erstellung nicht wechselbar; GitHub-Copilot-Harness rechnet ab Build-Zeit ab, ohne B2E-Ausnahme; leere Umgebung stoppt auch die Maker-Arbeit.
- Workflows: 100 Sekunden bis *Respond to the agent*; Draft ist kein Tool; Request for information nur im Tenant, erste Antwort zählt.
- Skills: `SKILL.md` mit `name` und `description`; ZIP nur mit Zusatzdateien; Tools per Rolle referenzieren.
- ALM: Publisher/Prefix zuerst; dasselbe Managed-Artefakt durch alle Stufen; Stage Owner ohne OAuth-Connection-References; Pipelines nicht cross-tenant.
- Governance: Zone nach Zweck und Risiko; Conditional Access auf Entra Agent ID nur in Teams; Inventory-Harness-Spalte nicht per API; Auditing in Purview.
- Monitoring: Monitor-Credits sind maßgeblich; Sitzungen 28 Tage; Bot Transcript Viewer nur durch Admins.
- Responsible AI: Moderation filtert Schädliches, nicht Unpassendes; Experimental/Preview-Modelle nicht produktiv; Allow ungrounded responses blockiert auch Folgefragen.
- Authenticate with Microsoft = nur Teams; manuell für andere Kanäle; Require users to sign in = System-Topic; Redirect URI token.botframework.com.
- Sitzung endet nach 30 Minuten Stille, 60 Minuten Dauer oder 100 Turns.
