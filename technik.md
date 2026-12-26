# Sicherheit, Wissenschaft & Technik

Technische Dokumentation, Prüfprotokolle, Sicherheits-Checks und Datenanalyse.

## Alle Geräteanleitungen sammeln und einfach fragen

Lade alle Geräteanleitungen in ein NotebookLM und frag einfach nach Fehlercodes, Reinigung oder dem richtigen Programm.

Du brauchst: NotebookLM und die Anleitungen als PDF

```text
Im Anhang sind die Anleitungen meiner Geräte. Antworte nur aus diesen Dateien.

1. [Gerät] zeigt [Code oder Verhalten]. Was steht dazu in der Anleitung? Nenne die Datei und zitiere die Stelle.
2. Steht nichts darin, sag das, statt zu raten.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/geraeteanleitungen-in-notebooklm-sammeln-und-befragen/)

## Aufgeblähten Werkzeug-Kontext und CLAUDE.md-Ballast gezielt gegen Token-Limits trimmen

Das Limit ist schon zur Wochenmitte weg? Thinker kürzt alte Tool-Ausgaben und zu große Regeldateien in Claude Code.

Du brauchst: Coding-Agent und Kenntnisse deines Projekts

```text
Lies unsere Datei [CLAUDE.md / AGENTS.md] kritisch auf Redundanzen, doppelte Beispiele und veraltete Hinweise durch. Streiche alles, was nicht für Bau, Test oder Architektur zwingend nötig ist, und kürze den Entwurf um mindestens 40 %.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/kontextfenster-kuerzen-gegen-token-limits/)

## Claude Code mit dem Wrapper ccc ohne Konfiguration in Docker oder Podman isolieren

Der Wrapper ccc startet Claude Code je Projekt in einem Docker- oder Podman-Container, damit dein Heimverzeichnis geschützt bleibt.

Du brauchst: Docker oder Podman und Terminal-Kenntnisse

```text
Schreibe ein Startskript für ein einzelnes Projektverzeichnis, das einen Docker- oder Podman-Container mit `--rm`, gemountetem Arbeitsordner, durchgereichtem SSH-Agent-Socket und Portweiterleitung für einen lokalen Dev-Server startet.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/claude-code-ohne-konfiguration-in-docker-containern-isolieren/)

## CPU- und Speicherprofile mit profiler-md für Coding-Agenten lesbar machen

profiler-md macht CPU- und Speicherprofile für KI-Agenten lesbar. Eine Bibliothek wurde damit in einem Fall 78-mal schneller.

Du brauchst: Claude Code und Erfahrung mit Profiling

```text
Hier ist die Markdown-Ausgabe unseres CPU-Profils [profiler-md Ausgabe]. Nenne die drei größten echten Engpässe außerhalb der Laufzeitbibliothek, schlage je genau eine gezielte Code-Änderung vor und gib den Befehl zum Gegenmessen an.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/performance-profile-fuer-agenten-lesen/)

## Fotoberg ordnen: Kopien weg, Jahre richtig

Doppelte Fotos entfernen und Bilder ins richtige Jahr sortieren: So wurde ein Berg von 155.919 Fotos kleiner.

Du brauchst: Claude Code oder Cowork und eine Sicherung

```text
Meine Fotos liegen in diesen Ordnern: [Liste]. Ziel: nach Jahr und Monat ordnen und exakte Doppelte finden.

Arbeite nur an einer Kopie. Zeig mir zuerst einen Bericht, was du verschieben würdest. Lösche nichts ohne mein Ja. Nimm das Aufnahmedatum aus der Datei, nicht den Ordnernamen. Fehlt es, kommt die Datei in „Ohne Datum“.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/riesigen-fotobestand-entdoppeln-und-nach-jahren-ordnen/)

## Fotos von der Speicherkarte retten

Speicherkarte aus Versehen formatiert? In einem Test holte eine KI-App 52 von 53 Dateien zurück. Karte vorher nicht mehr benutzen.

Du brauchst: Agenten-App auf dem Rechner und ein Kartenleser

```text
In meinem Kartenleser steckt eine Speicherkarte, die ich versehentlich formatiert habe. Schreib nichts auf die Karte, formatiere und repariere nichts.

Zeig mir zuerst mit Name und Größe, welches Laufwerk die Karte ist, und warte auf mein Ja. Prüf, ob auf der Festplatte genug Platz ist. Kopiere dann die ganze Karte als eine Abbilddatei auf die Festplatte und such nur in dieser Kopie nach Fotos. Speichere nichts auf der Karte und frag vor jedem weiteren Schritt.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/geloeschte-fotos-von-der-speicherkarte-mit-ki-zurueckholen/)

## Instruktionsdateien für Claude Code und Codex mit Sigstore signieren

PromptSign signiert Anweisungsdateien wie CLAUDE.md und AGENTS.md und prüft vor jedem Start, ob jemand sie verändert hat.

Du brauchst: Claude Code und Programmierkenntnisse

```text
Erstelle ein PreToolUse-Hook-Skript für Claude Code, das vor dem Laden einer lokalen Skill-Datei deren SHA-256-Prüfsumme gegen eine Signaturdatei prüft, bei Abweichungen mit Exit-Code 2 abbricht und unbekannte Anbieter protokolliert.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/ki-instruktionsdateien-mit-sigstore-kryptografisch-signieren/)

## Lange Remote-Agenten-Sitzungen trotz Laptop-Standby mit dssh stabil halten

Das Werkzeug dssh hält lange SSH-Sitzungen mit KI-Agenten am Leben, auch wenn du den Laptop zwischendurch zuklappst.

Du brauchst: Eigener Server und SSH-Kenntnisse

```text
Zeige mir eine saubere, sichere `~/.ssh/config`-Vorlage für einen eigenen Entwicklungsserver [Host/Alias] mit kurzen `ServerAliveInterval`-Keepalives, ControlMaster-Wiederverwendung und ohne unnötiges globales Agent-Forwarding.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/stabile-ssh-sitzungen-fuer-remote-agenten/)

## Laufende Claude- und Codex-Sitzungen asynchron vom Handy bedienen

Mit Trustmux steuerst du laufende Claude-, Codex- und Bash-Sitzungen vom Handy, auch bei schlechter Verbindung im Flugzeug.

Du brauchst: Kenntnisse in Shell-Skripten und eine tmux-Sitzung

```text
Schreibe mir ein kurzes Shell-Skript, das eine laufende tmux-Session [Name] sauber auf offene Rückfragen oder Exit-Codes prüft und mir die letzten 25 Zeilen Status kompakt für eine mobile Kurzsicht ausgibt.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/agenten-jobs-vom-handy-per-trustmux-steuern/)

## Lokale 8B-Modelle mit der Proxy-Schicht Forge für Tool-Aufrufe stabilisieren

Forge sitzt zwischen Claude Code und lokalen Modellen, fängt falsch formatierte Tool-Aufrufe ab und lässt sie korrigieren.

Du brauchst: Python-Kenntnisse und ein lokales Sprachmodell

```text
Baue eine Python-Validierungsschicht für einen lokalen LLM-Proxy, die vor der Ausführung jeden Tool-Aufruf gegen das JSON-Schema prüft, fehlende Pflichtschritte abfängt und bei Formatfehlern eine präzise Korrekturmeldung als Tool-Ergebnis zurückgibt.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/kleine-sprachmodelle-durch-leitplanken-auf-agenten-aufgaben-trimmen/)

## Lokale Agenten-Sandboxes mit Hotcell und Host-Gateway für API-Schlüssel einrichten

Hotcell startet Agenten wie Claude Code in abgeschotteten Umgebungen auf deinem Rechner. Die echten API-Schlüssel bleiben draußen.

Du brauchst: Kenntnisse in Docker und Netzwerktechnik

```text
Entwirf eine Gateway-Architektur für lokale Docker-Sandboxes, bei der der Container nur ein kurzlebiges Sandbox-Token per Umgebungsvariable erhält und ein Host-Proxy dieses bei ausgehenden HTTPS-Anfragen gegen den echten API-Key austauscht.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/lokale-sandbox-umgebungen-fuer-ki-agenten-einrichten/)

## Produktionsstörungen mit dem Open-Source-Rust-Agenten AURA untersuchen

Der offene Rust-Agent AURA untersucht Produktionsstörungen, begrenzt die Rechte des Modells und fragt vor jeder Änderung nach.

Du brauchst: Betriebserfahrung mit Servern und Konfigurationen

```text
Entwirf eine TOML-Konfigurationsstruktur für einen SRE-Untersuchungsagenten, die getrennte Worker-Rollen für Logs und Metriken definiert, Schreib-Tools standardmäßig blockiert und vor GitHub-Kommentaren eine menschliche Webhook-Freigabe vorschreibt.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/produktionsstoerungen-mit-rust-agenten-untersuchen-und-beheben/)

## Selbst gehosteter DBA-Agent DeepSQL überwacht Postgres und MySQL rund um die Uhr

Der selbst gehostete Agent DeepSQL überwacht Postgres und MySQL, wertet Abfragen aus und warnt vor riskanten Schemaänderungen.

Du brauchst: SQL-Kenntnisse und Zugriff auf die Datenbank

```text
Analysiere diese geplante SQL-Migration gegen unsere drei wichtigsten Reporting-Queries und zeige vor dem Ausführen, welche Tabellen während der Stoßzeit gesperrt würden oder welche bestehenden Berichte durch gelöschte Spalten brechen.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/datenbank-agenten-fuer-postgres-und-mysql-selbst-hosten/)

## Seltsames Geräusch am Auto: aufnehmen, fragen

Nimm das Geräusch am Auto mit dem Handy auf und frag die KI nach der Ursache. Einmal tippte sie richtig auf ein Radlager.

Du brauchst: Chat-App, die Tonaufnahmen annimmt

```text
Mein [Auto oder Gerät] macht ein ungewöhnliches Geräusch. Anbei eine Aufnahme. Es tritt auf, wenn [Situation].

Beschreibe zuerst, was du in der Aufnahme erkennst. Nenne dann mögliche Ursachen, die wahrscheinlichste zuerst, und woran ich merke, dass ich nicht weiterfahren sollte. Wenn du die Aufnahme nicht auswerten kannst, sag es.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/seltsames-geraeusch-am-auto-aufnehmen-und-mit-ki-eingrenzen/)

## Sicherheitsaudit für Pull Requests als wiederverwendbare GitHub Action mit Claude Code

Fertige GitHub Actions lassen Claude Code jeden Pull Request auf Sicherheitslücken prüfen, eingebunden über ein Versions-Tag.

Du brauchst: Claude Code und Programmierkenntnisse

```text
Prüfe diesen Pull-Request-Diff [Diff] ausschließlich als Sicherheitsprüfer auf: 1) fehlende Authentifizierung, 2) SQL- oder HTML-Injection, 3) versehentliche Schlüssel oder Debug-Routen. Nenne zu jedem Fund Datei, Zeile und einen konkreten Fix.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/sicherheitsaudit-per-github-action/)

## Stille Fehler in Agenten-Traces mit dem RL-Modell flow-1 von Laminar finden

Das Modell flow-1 von Laminar durchsucht Protokolle von KI-Agenten nach Fehlern, die trotz erfolgreicher Tool-Aufrufe passieren.

Du brauchst: JSON-Protokoll eines Agenten und Entwicklerwissen

```text
Analysiere diesen JSON-Ablauf eines KI-Agenten Schritt für Schritt und prüfe, ob ein Tool-Aufruf zwar HTTP 200 oder Erfolg meldete, das zurückgegebene Ergebnis aber leer, veraltet oder unpassend zur ursprünglichen Nutzeranfrage war.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/fehler-in-agenten-ablaufspuren-automatisiert-erkennen/)

## Trockner heizt nicht richtig: vor dem Kundendienst eingrenzen

Trockner braucht Stunden? Grenz die Ursache in einem kurzen Gespräch mit der KI ein, bevor du den Kundendienst rufst.

Du brauchst: Chat-App mit Foto- oder Videofunktion

```text
Mein [Gerät, Marke, Typennummer] macht Folgendes: [Beschreibung, seit wann]. Fotos vom Typenschild und der auffälligen Stelle hänge ich an.

1. Frag nach, was dir fehlt.
2. Nenne Prüfungen, die ich ohne Werkzeug und ohne das Gehäuse zu öffnen machen kann, eine nach der anderen.
3. Gib am Ende die wahrscheinlichsten Ursachen an und wie sicher du bist.
4. Sag, wann ich sofort aufhören und einen Fachbetrieb rufen soll.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/trockner-defekt-mit-ki-eingrenzen-bevor-der-kundendienst-kommt/)

## Warnleuchte bleibt an: Ursache eingrenzen

Warnleuchte im Auto geht nicht aus? Grenz die Ursache mit gezielten Fragen ein, bevor du in die Werkstatt fährst.

Du brauchst: Chat-App, Fahrzeugdaten und Fehlermeldung

```text
Mein Auto: [Modell, Baujahr]. Leuchte oder Fehler: [beschreiben]. Schon geprüft oder getauscht: [was].

1. Welche Ursachen kommen noch in Frage, vom Einfachsten her?
2. Wie prüft eine Werkstatt jede davon?
3. Was sollte ich auf keinen Fall selbst machen?
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/hartnaeckige-warnleuchte-am-auto-mit-ki-eingrenzen/)

## Werkzeugaufrufe und versteckte Cache-Kosten in Claude Code live mit TokenTab messen

TokenTab zeigt live, was Werkzeugaufrufe in Claude Code kosten. Nach einer Stunde Pause kann eine Rückfrage mehrere Dollar kosten.

Du brauchst: Claude Code und Programmierkenntnisse

```text
Unser aktueller Kontext wird gleich beendet, um Cache-Kosten zu sparen. Schreibe mir eine Übergabe-Notiz von höchstens 15 Zeilen: 1) aktuelles Ziel, 2) geänderte Dateien mit Stand, 3) nächster konkreter Prüfbefehl.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/claude-code-kosten-und-tools-live-sehen/)

## Zugangsdaten für Coding-Agenten über einen OpenBao-Tresor mit DPoP absichern

Vibe Alloy gibt Claude Code, Codex oder Gemini CLI nur kurzlebige Tokens aus einem OpenBao-Tresor, keine dauerhaften Schlüssel.

Du brauchst: Terminal-Kenntnisse und ein lokaler Tresor

```text
Entwirf eine Shell-Wrapper-Funktion für lokale CLI-Tools wie `gh` oder `aws`, die kurzlebige Zugangsdaten nur für die Dauer eines Unterprozesses aus einem lokalen Tresor in die Umgebungsvariablen injiziert und nach Exit wieder entfernt.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/geheimnisse-fuer-coding-agenten-ueber-openbao-tresor-absichern/)
