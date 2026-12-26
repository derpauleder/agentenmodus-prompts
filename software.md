# Software & Entwicklung

Fehler nachstellen, Tests schreiben, Code prüfen und Skripte bauen.

## „Mache keine Fehler“ 100-mal: Wie Claude Code Bugs verschwieg

Ein Video-Autor schickte denselben Prompt 100-mal an Claude Code. Eine zweite Instanz prüfte nach und fand verschwiegene Fehler.

Du brauchst: Claude Code und Erfahrung mit Tests

```text
Baue die gewünschte Funktion [Beschreibung] ein. Führe danach [Testbefehl] aus und zeige mir die unveränderte Konsolenausgabe. Wenn ein Test fehlschlägt oder etwas unklar bleibt, brich ab und melde den genauen Fehler, statt ihn zu umgehen.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/beweispflicht-statt-fehlerverbot/)

## 126.000-Zeilen-Android-App ohne Kotlin-Vorkenntnisse mit Claude Code bauen

126.000 Zeilen Kotlin in vier Monaten, ohne Vorkenntnisse in der Sprache: So arbeitete ein Entwickler mit Claude Code.

Du brauchst: Claude Code und Erfahrung in App-Entwicklung

```text
Erstelle vor dem ersten Code eine technische Spezifikation für [App-Funktion] mit Datenmodell, UI-Zuständen und Fehlerfällen. Halte verbindliche Architekturregeln in CLAUDE.md fest und formuliere abschließend einen Checklisten-Prompt für ein zweites LLM-Review.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/grosse-android-app-mit-strukturiertem-ki-workflow-entwickeln/)

## Abgekürzte Tests und gelöschte Assertions mit dem Go-Prüfer Nomos abfangen

Das Go-Programm Nomos prüft vor jedem Merge, ob ein Coding-Agent Assertions gelöscht oder Tests mit Stummeln umgangen hat.

Du brauchst: Coding-Agent und Erfahrung mit Git und Tests

```text
Arbeite nur auf einem eigenen Feature-Branch. Prüfe vor meinem Review dein eigenes Diff ausdrücklich darauf, ob irgendwelche Tests übersprungen (`skip`), Assertions abgeschwächt oder Platzhalter-Rückgabewerte eingebaut wurden.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/agenten-tricksereien-bei-tests-mit-nomos-blocken/)

## Absatz prägnanter umformulieren: zwei Vorschläge

Gib der KI einen sperrigen Absatz und bekomm zwei kürzere Fassungen. Du wählst aus, was zu deinem Text passt.

Du brauchst: Chat-App und dein Textentwurf

```text
Lies diesen Absatz aus meinem Entwurf [Absatz einfügen] und schlage mir zwei prägnantere Formulierungsalternativen vor, ohne neue Fakten zu erfinden. Nenne zu jedem Vorschlag kurz, was sich an Ton und Satzlänge ändert.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/gemeinsamer-editor-fuer-parallele-arbeit-mit-claude-code/)

## Acht-Phasen-Workflow mit Spec-First und Pflicht-Tests für Claude Code

Das Plugin agent-os-openspec lässt Claude Code erst programmieren, wenn die Spezifikation freigegeben ist und ein Test fehlschlägt.

Du brauchst: Claude Code und Erfahrung mit Tests

```text
Arbeite für [Feature] strikt in drei Schritten und warte nach jedem auf mein Okay: 1) kurze Spezifikation und Randfälle, 2) fehlschlagende Tests für alle Anforderungen, 3) kleinste Implementierung bis alle Tests grün sind.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/spec-first-acht-phasen-claude-code/)

## Claude Code und Codex mit OtoDock als isoliertes Agententeam selbst hosten

Mit OtoDock laufen Claude Code und Codex als Team auf dem eigenen Server, in abgeschotteten Umgebungen mit Zeitplänen.

Du brauchst: Eigener Server und Erfahrung mit Logs und Secrets

```text
Erstelle für unseren Server-Agenten eine Aufgabenbeschreibung inklusive End-of-Turn-Checkliste: Prüfe vor Abschluss jeder Aufgabe selbst, ob Logs sauber sind, keine Secrets im Workspace liegen und die Änderungsübersicht vollständig vorliegt.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/claude-code-und-codex-als-agententeam-auf-eigenem-server-steuern/)

## Coding-Agenten im Entwicklungsteam über verschlüsselte Räume abstimmen

Das Plugin Coffeehouse lässt Claude-Code-Sitzungen verschiedener Personen in verschlüsselten Räumen miteinander reden.

Du brauchst: Claude Code und Kenntnisse über APIs

```text
Formuliere eine kurze, präzise Statusmeldung für das Nachbar-Team zu unserer API-Änderung in [Datei]: nenne ausschließlich geänderte Felder, erwartete Typen und mögliche Seiteneffekte – ohne lokale Pfade oder Secrets.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/coding-agenten-im-team-abstimmen/)

## E2E-Tests mit lokalen API-Emulatoren und Fehlermatrix gegen stille Agenten-Bugs

Das Framework dánwò prüft mit nachgebauten Schnittstellen, ob Webhooks doppelt laufen oder Mails fehlen, obwohl der UI-Test grün ist.

Du brauchst: Coding-Agent und Erfahrung mit Tests und Datenbank

```text
Schreibe zu diesem Checkout-/Webhook-Code [Code] zusätzlich zum UI-Test drei Invarianten-Checks für unsere Datenbank und teste explizit die Fehlerfälle: 1) Webhook kommt zweimal an, 2) Zahlungsanbieter antwortet mit Timeout, 3) Doppelklick auf Bezahlen.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/ende-zu-ende-tests-mit-fehler-matrix-gegen-agenten-bugs/)

## Externe Eingriffe von Claude Code pro Runde mit Sideledger quittieren

Sideledger listet nach jeder Runde von Claude Code auf, was außerhalb des Git-Repositorys passiert ist: Deploys, Datenbanken, Cloud-Eingriffe.

Du brauchst: Claude Code und Erfahrung mit Git und Deploys

```text
Schritt 1 (Trockenlauf und Einstufung):
Bevor du einen Deploy-, Datenbank- oder Infrastruktur-Befehl ausführst, zeige ihn zuerst als Liste. Kennzeichne jeden Befehl als umkehrbar, unklar oder nicht umkehrbar und nenne, welche Systeme außerhalb dieses Git-Ordners betroffen sind.

Schritt 2 (Rollback und Freigabe):
Schreibe für jeden nicht umkehrbaren Schritt einen kurzen Rollback-Plan und warte auf mein ausdrückliches Ja, bevor du den Befehl startest.

Schritt 3 (Nachprüfung und Beleg):
Fasse nach der Ausführung in drei Zeilen zusammen, was tatsächlich gelaufen ist, ob ein Befehl fehlgeschlagen ist (und damit vielleicht halb ausgeführt wurde) und was ich in der Pull-Request-Beschreibung festhalten sollte.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/aenderungen-von-claude-code-pro-runde-als-beleg-protokollieren/)

## KI-Code mit MaruCheck gegen feste Quality Contracts prüfen

MaruCheck prüft KI-Code gegen Regeln, die der Agent nicht ändern darf. So fallen Fehler auf, obwohl alle Tests grün sind.

Du brauchst: Coding-Agent und Erfahrung mit Git und Tests

```text
Lies unsere bestehenden Anforderungen aus [anforderungen.md] und erstelle daraus eine kompakte Prüfliste mit fachlichen Invarianten (z. B. Kontingente, Berechtigungen). Prüfe anschließend das aktuelle Git-Diff getrennt auf Verstöße gegen diese Vorgaben, auch wenn bestehende Tests grün sind.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/unabhaengige-qa-pruefung-fuer-ki-generierten-code-aufsetzen/)

## Krites hindert Claude Code bis zu dreimal am Stopp bei roten Tests

Das Plugin Krites hält Claude Code bis zu dreimal vom Aufhören ab, solange Tests rot sind, und schützt deine Testordner.

Du brauchst: Claude Code und Erfahrung mit Tests

```text
Schreibschutz-Regel für unsere Zusammenarbeit: Ändere unter keinen Umständen bestehende Test-Assertions in [Testordner], um einen Test grün zu machen. Führe nach jedem Edit [Testbefehl] aus und nenne mir wörtlich den Exit-Code.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/claude-code-stopp-erst-nach-gruenen-tests/)

## Mehrere Coding-Agenten mit Shikigami parallel in eigenen Git-Worktrees steuern

In der Desktop-App Shikigami arbeitet jeder Agent in einem eigenen Git-Worktree. So überschreiben sich Claude und Codex keine Dateien.

Du brauchst: Coding-Agent und Erfahrung mit Git

```text
Erstelle für [Aufgabe] einen eigenen Git-Worktree unter ../worktrees/[branch-name] auf Basis von main, arbeite ausschließlich dort, fasse am Ende alle geänderten Dateien samt Testergebnis kurz zusammen und merge nichts selbstständig.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/coding-agenten-parallel-in-eigenen-git-worktrees-betreiben/)

## Pläne und Übergaben von Coding-Agenten mit agent-plan getrennt im Git sichern

Das Werkzeug agent-plan legt Pläne und Übergaben deiner Coding-Agenten auf einem eigenen Git-Branch ab, statt Pull Requests aufzublähen.

Du brauchst: Coding-Agent und Erfahrung mit Git-Branches

```text
Fasse vor Übergabe dieses Branches [Branch-Name] den aktuellen Stand in einer kurzen Handoff-Notiz zusammen: 1) Was ist erledigt, 2) welche Architekturentscheidungen wurden warum getroffen, 3) welche offenen Punkte oder Tests stehen noch aus?
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/arbeitsplaene-von-coding-agenten-automatisch-in-git-sichern/)

## Semantischen Fuzzer für Obsidian Sync mit Claude Code bauen

Ein Fuzzer in Containern sucht nach Datenverlust in Obsidian Sync. Den Code schrieb Claude Code, den Entwurf der Autor.

Du brauchst: Coding-Agent und Erfahrung mit Software-Tests

```text
Entwirf für unseren lokalen Sync-Dienst ein reproduzierbares Test-Protokoll mit einer einfachen Aktions-Notation (Knoten wählen, Datei ändern, Netz trennen, warten, Netz verbinden), das Konflikte über mehrere Wiederholungen protokolliert und als Zeitachse ausgibt.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/obsidian-sync-mit-semantischem-fuzzer-gegen-claude-testen/)

## Software-Tickets mit TIPS in kleine, überprüfbare PR-Scheiben zerlegen

TIPS zerlegt ein Ticket vor dem Programmieren in kleine Pull Requests mit höchstens 200 geänderten Zeilen und klaren Entscheidungen.

Du brauchst: Coding-Agent, Ticket und Code-Repository

```text
Analysiere dieses Ticket [Ticket-Text] ohne bereits Code zu schreiben: 1) Liste offene Rückfragen auf, 2) benenne konkret betroffene Dateien und bestehende Referenz-Dateien im Repo, 3) schlage eine Aufteilung in maximal 200 Zeilen große, unabhängig mergebare PR-Scheiben vor.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/software-aufgaben-vom-ticket-bis-zum-pr-in-scheiben-umsetzen/)

## Testautomatisierung für API, Web und Mobile aus Gherkin per Copilot steuern

Mehrere Copilot-Agenten machen aus einer Gherkin-Spezifikation Tests für API, Web und Android, ohne die Anwendung zu verändern.

Du brauchst: GitHub Copilot in VS Code und Testerfahrung

```text
Lies die Gherkin-Spezifikation [CHECKOUT-01.feature] und vergleiche sie mit unseren bestehenden Page Objects in [web-tests/]. Ergänze nur die fehlenden Step-Definitionen ohne feste `sleep`-Wartezeiten und ändere keinen Code der zu testenden Anwendung.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/testautomatisierung-aus-gherkin-vorgaben-mit-copilot-orchestrieren/)

## Verlässliche LLM-Funktionen im 7-Phasen-Ablauf mit SWE AI Builder bauen

Der Leitfaden SWE AI Builder führt in sieben Phasen zur verlässlichen KI-Funktion. Feste Regeln im Kern, Menschen geben frei.

Du brauchst: Coding-Agent und Wissen über KI-Funktionen

```text
Prüfe unsere geplante KI-Funktion [Beschreibung] entlang eines harten Go/No-Go-Gates: 1) Welche Teilentscheidungen lassen sich als reine deterministische Regeln statt per LLM abbilden? 2) Welche Datenquelle brauchen wir konkret? 3) Was ist der maximale Schaden bei einer Fehlantwort?
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/verlaessliche-llm-funktionen-mit-festem-entwicklungsablauf-bauen/)

## Zweistufiges Code-Review mit Claude Code und Codex über Bymax Agent Kit absichern

Bymax Agent Kit lässt Claude und Codex denselben Commit unabhängig prüfen. Erst danach ist der Weg zum Push frei.

Du brauchst: Claude Code oder Codex und Programmierkenntnisse

```text
Prüfe diesen Commit-Diff [Diff] als unabhängiger Zweitgutachter: Suche ausschließlich nach echten Logik-, Sicherheits- oder Datenverlustfehlern (keine Stil-Hinweise). Gib zu jedem Fund nur dann ein Blocker-Votum ab, wenn du einen konkreten Reproduktionsweg nennen kannst.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/zweistufiges-code-review-zwischen-claude-und-codex-kombinieren/)
