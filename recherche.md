# Recherche & Wissen

Marktbeobachtung, Förderprogramme, Quellenprüfung und Zusammenfassungen.

## Agenten erst nach fertiger Software suchen lassen, bevor er Code schreibt

Der MCP-Server Talira lässt Coding-Agenten zuerst nach vorhandenen Werkzeugen suchen, bevor sie eine eigene Lösung bauen.

Du brauchst: Coding-Agent und Programmierkenntnisse

```text
Schreibe noch keinen Code. Wir haben folgendes Problem: [Problem]. Recherchiere zuerst mindestens drei bestehende Open-Source-Werkzeuge oder Standardfunktionen dafür, vergleiche Aufwand und Lizenz, und empfiehl erst danach, ob Eigenbau nötig ist.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/bestehende-tools-vor-neubau-pruefen/)

## Confluence, Notion und Obsidian in einer lokalen 3D-Wissenskarte vereinen

Mnemify lädt Notizen aus Confluence, Notion und Obsidian auf deinen Rechner und zeigt sie auf einer 3D-Karte, mit Quellenangaben.

Du brauchst: Claude Code oder Codex und lokale Notizexporte

```text
Durchsuche meine lokalen Notizexporte aus Confluence, Notion und Obsidian nach dem Thema [Projekt/Thema]. Fasse alle offenen Aufgaben, ungelösten Fragen und dokumentierten Entscheidungen zusammen und nenne zu jedem Punkt exakt die Quelldatei.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/confluence-notion-und-obsidian-auf-wissenskarte-zusammenfuehren/)

## Fachfrage aus eigenen Dokumenten mit Zitaten beantworten

Stell eine Fachfrage und bekomm die Antwort aus deinen eigenen Dokumenten, jede Aussage mit wörtlichem Zitat.

Du brauchst: Chat-App und deine Dokumente als Upload

```text
Beantworte meine Fachfrage [Frage] ausschließlich auf Basis der beigefügten Dokumente. Zitiere jede Kernaussage mit einer fortlaufenden Nummer und gib darunter das exakte wörtliche Originalzitat samt Dokumentname und Abschnitt an; weise ausdrücklich darauf hin, welche Teilfragen die Quellen nicht beantworten.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/recherche-antworten-in-claude-code-mit-quellenbelegen-absichern/)

## Filterregeln für Preisänderungen auf Webseiten schreiben

Lass dir Filterregeln schreiben, die nur bei echten Preisänderungen Alarm schlagen und Werbung oder Cookie-Banner ignorieren.

Du brauchst: Chat-App und ein PingChange-Konto zum Anwenden

```text
Erstelle für ein Website-Monitoring drei kurze, eindeutige Klartext-Filterregeln für PingChange, um echte Preisänderungen und neue API-Endpunkte zu melden, während Cookie-Banner, Werbeblöcke und Datumsstempel ignoriert werden.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/webseiten-und-api-spezifikationen-auf-wichtige-aenderungen-pruefen/)

## Gespeicherte Links, PDFs und Notizen per MCP in Claude einbinden

Über einen MCP-Server durchsuchst du gespeicherte Links, PDFs und Notizen direkt in Claude, ChatGPT oder Cursor.

Du brauchst: Claude oder ChatGPT mit Connector zur Sammlung

```text
Durchsuche meine gespeicherte Wissenssammlung nach allen Quellen und Notizen zum Thema [Thema]. Erstelle daraus eine strukturierte Übersicht mit Quelle, Kernaussage und offenen Punkten und schlage vor, welche neuen Erkenntnisse ich als Checkliste zurückspeichern sollte.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/gespeicherte-links-pdfs-und-notizen-per-mcp-anbinden/)

## Inkonsistente KI-Datenanalysen in Claude über ein deterministisches Kennzahlenmodell lösen

Fragst du eine KI zweimal, kommen manchmal zwei Umsätze heraus. Ein festes Kennzahlenmodell trennt Sprache und Berechnung.

Du brauchst: SQL-Kenntnisse und Zugriff auf deine Geschäftsdaten

```text
Definiere für meine folgende Geschäftsfrage [Frage] zunächst die exakte SQL-Berechnungslogik samt Filterbedingungen (`status`, Zeitraum, Abzug von Erstattungen) als verbindliche Kennzahl. Prüfe erst nach meiner Freigabe die Daten und fasse Auffälligkeiten sowie mögliche Einflussfaktoren zusammen.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/grenzen-von-claude-bei-datenanalysen-mit-athenic-loesen/)

## Komplexe Datenaufgabe zwei Monate lang mit Claude und Codex lösen

Zwei Monate arbeiteten Codex und Claude an der Netflix-Prize-Aufgabe, bis die 10-Prozent-Schwelle fiel. Was half und was bremste.

Du brauchst: Claude oder Codex und Programmierkenntnisse

```text
Wir optimieren folgende Kennzahl [Metrik] auf Basis von [Datensatz]. Dokumentiere jede Hypothese mit Messwert vor und nach dem Lauf. Verwirf einen Ansatz erst nach zwei Ausbaustufen, wenn er messbar hinter der Baseline bleibt.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/datenmodell-iterativ-mit-zwei-agenten/)

## Kostensparsame Analyse-Skills mit Kosten- und PII-Schutz für Daten-Agenten einsetzen

Das Plugin Dex schätzt vor teuren Datenbankabfragen die Kosten, hält private Daten aus dem Modell und ändert nur Testumgebungen.

Du brauchst: Datenbankschema und Kenntnisse in SQL und dbt

```text
Analysiere dieses Datenbankschema [Schema/Tabellen] ausschließlich lesend. Schätze vor größeren Abfragen zuerst Zeilenumfang und Join-Kardinalität ab, flagge potenziell personenbezogene Spalten (z. B. E-Mail, Name) ohne Beispielwerte auszugeben und entwirf einen prüfbaren dbt-Modellplan für die Dev-Umgebung.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/kostensparsame-analyse-skills-fuer-daten-agenten-einsetzen/)

## Markt analysieren: Wettbewerber, Zielgruppe und Chancen

Lass dir Wettbewerber, Zielgruppe und Chancen für deine Idee zusammenstellen, mit Quellen, die du nachlesen kannst.

Du brauchst: Chat-App mit Websuche

```text
Zerlege folgende Analyseaufgabe [Ziel-Website oder Branche] in drei parallele Arbeitsstränge (Wettbewerber, Zielgruppen-Feedback aus öffentlichen Quellen, Wachstumschancen). Lege die Zwischenergebnisse getrennt als kompakte Tabellen ab und erstelle erst im vierten Schritt eine gemeinsame Synthese mit offenen Fragen.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/mehrere-recherche-agenten-auf-visueller-flaeche-kombinieren/)

## PDF-Dokumente und Fachartikel selbst gehostet mit KI-Assistent auswerten

Gamma PDF beantwortet Fragen zu deinen PDFs mit klickbaren Seitenzahlen und läuft auf dem eigenen Server.

Du brauchst: Gamma PDF mit angebundenem KI-Agenten

```text
Durchsuche meine markierten Passagen und Notizen zum Thema [Forschungsthema]. Vergleiche die zentralen Argumente und Einschränkungen der verschiedenen Papiere, verweise bei jeder Aussage auf Dokumenttitel sowie exakte Seitenzahl und liste offene Widersprüche auf.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/pdf-dokumente-selbst-gehostet-mit-ki-assistent-lesen/)

## Team-Wiki von Confluence in ein Git-Repository mit MCP-Zugriff umziehen

Folio speichert jede Wiki-Seite als Datei in Git. Claude Code kann per MCP mitlesen und mitschreiben.

Du brauchst: Claude Code und Erfahrung mit Git

```text
Durchsuche unseren Ordner [/docs] nach allen Seiten zum Thema [Thema]. Liste widersprüchliche oder veraltete Angaben mit Dateipfad und Zeile auf und schlage eine aktualisierte Markdown-Fassung als Patch vor.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/team-wiki-in-git-fuer-agenten/)

## YouTube-Kanal eines Wettbewerbers auswerten

Lass den YouTube-Kanal eines Wettbewerbers auswerten: Welche Themen laufen, welche Titel ziehen, wo ist eine Lücke?

Du brauchst: Chat-App und Titel und Transkripte des Kanals

```text
Werte die letzten 15 Video-Titel und Transkripte dieses Wettbewerber-Kanals [Daten/Export] aus. Trenne strikt zwischen exakt gezählten Mustern (Wortlänge, Ziffern, Fragen, Einstiegssätze) und qualitativen Hypothesen, markiere unbelegte Annahmen explizit und stelle mir vor dem Schreiben eines Skript-Leitfadens eine Entscheidungsliste mit Behalten/Verwerfen-Optionen.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/wettbewerber-kanaele-auf-youtube-automatisiert-auswerten/)
