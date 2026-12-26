# Inhalte & Kreatives

Beiträge, Texte, Präsentationen und Formate im eigenen Ton.

## Arbeitsablauf als Ablaufdiagramm fürs Team skizzieren

Beschreib deinen Arbeitsablauf in Worten und bekomm ein Ablaufdiagramm, das dein Team sofort versteht.

Du brauchst: ChatGPT, Claude oder Gemini im Browser

```text
Zeichne mir auf Basis dieser Prozessbeschreibung [Ablauf] eine klare Struktur für unser Team-Whiteboard: benenne maximal 7 Kästen (Auslöser, Prüfung, Hauptschritt, menschliche Freigabe, Ablage) samt eindeutigen Beschriftungen und Pfeilen.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/whiteboard-fuer-team-und-ki-per-mcp-oeffnen/)

## Bildgenerierung per offenem Gemini-MCP-Server in Claude Code einbinden

Ein offener MCP-Server verbindet Googles Bildmodelle mit Claude Code und Claude Desktop, samt WebP-Umwandlung und WordPress-Upload.

Du brauchst: Claude Code, Gemini-API-Schlüssel und MCP-Server

```text
Erstelle für meine nächsten drei Newsletter-Artikel passende Titelbilder über die Batch-Warteschlange (`add_to_batch`) im Pro-Modus, zeige mir die Queue mit `view_batch_queue` zur Prüfung und konvertiere die fertigen Bilder nach `run_batch` in WebP.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/bildgenerierung-per-offenem-gemini-mcp-server-einbinden/)

## Blogbeiträge über MCP-Server direkt auf WriteFreely veröffentlichen

Ein MCP-Server lässt KI-Agenten Blogbeiträge auf Write.as oder eigenen WriteFreely-Instanzen anlegen, ändern und veröffentlichen.

Du brauchst: Agent, MCP-Server in Python und Zugangs-Token

```text
Verfasse einen Blogbeitrag zum Thema [Thema] im Markdown-Format, fasse ihn in zwei Sätzen zusammen und veröffentliche ihn anschließend über das MCP-Werkzeug publish_post in meiner WriteFreely-Sammlung.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/blogbeitraege-ueber-mcp-server-auf-writefreely-veroeffentlichen/)

## Buchmanuskript: jede Korrektur sichtbar machen

Lass die KI dein Manuskript lektorieren und jede Änderung einzeln zeigen, damit du über jede Korrektur selbst entscheidest.

Du brauchst: Chat-App und das Manuskript als Datei

```text
Ich schreibe ein Buch über [Thema]. Hier ist Kapitel [Nummer].

Korrigiere Rechtschreibung, Grammatik und Zeichensetzung, nicht meinen Stil. Zeig jede Änderung in einer Tabelle: Stelle, vorher, nachher, Grund. Markiere Namen und Daten, die ich prüfen sollte.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/manuskript-korrigieren-lassen-und-jede-aenderung-sehen/)

## E-Mail-, Seiten- und Dokument-Baukasten für Teams und KI-Agenten einbetten

Mit den Bausteinen von Unlayer bearbeiten Menschen und KI-Agenten dieselben Vorlagen für E-Mails, Seiten und Dokumente.

Du brauchst: Coding-Agent und React-Kenntnisse

```text
Entwirf eine wiederverwendbare Rechnungs- und Angebotsvorlage mit klaren React-Komponenten für Kopfzeile, Positionstabelle, Summenblock und rechtlichen Fußbereich, die sich sauber als JSON-Design in einen visuellen Editor übernehmen lässt.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/e-mail-und-dokument-baukasten-in-eigene-apps-einbauen/)

## Einladung zum Vereinsausflug aus dem Sitzungsprotokoll schreiben

Aus dem Sitzungsprotokoll wird eine Einladung zum Ausflug. Datum, Treffpunkt und Kosten vergleichst du mit dem Protokoll.

Du brauchst: ChatGPT, Claude oder Gemini und euer Protokoll

```text
Schreib aus unserem Sitzungsprotokoll eine freundliche Einladung an [Wer eingeladen wird].
Protokoll: [Protokoll einfügen oder anhängen]

Nenne Anlass, Wochentag und Datum, Treffpunkt, groben Ablauf, Kosten pro Person und die Anmeldung. Nimm nur Angaben aus dem Protokoll und lass Internes weg. Prüf, ob Wochentag und Datum zusammenpassen. Was fehlt oder nicht passt, fragst du mich unter dem Entwurf.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/vereinsausflug-einladung-aus-sitzungsprotokoll-schreiben/)

## Elternsprechtag: je Kind einen Gesprächszettel

Aus deinen Notizen macht die KI je Kind einen kurzen Gesprächszettel für den Elternsprechtag. Namen vorher weglassen.

Du brauchst: Chat-App und deine Notizen ohne Namen

```text
Ich führe Elterngespräche von je [Minuten] Minuten. Fach: [Fach], behandelt wurde: [Stoff]. Zu jedem Kürzel folgen meine Stichpunkte: [Liste].

1. Schreib je Kürzel einen Zettel zum Vorlesen: eine Stärke, aktueller Stand, nächstes Ziel.
2. Höchstens so lang, dass Zeit für Fragen bleibt.
3. Erfinde nichts. Wo Stichpunkte fehlen, schreib "noch ergänzen".
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/elternsprechtag-stichpunkte-je-kind-mit-ki-vorbereiten/)

## Farbpaletten und Kontraste direkt beim UI-Entwurf mit Claude Code prüfen

Ein Claude-Code-Plugin baut Farbskalen, prüft Kontraste gegen WCAG 2.2 und APCA und gibt die Farben als Code aus.

Du brauchst: CSS-Datei deiner Webseite und CSS-Kenntnisse

```text
Prüfe alle Farbpaare in [styles.css] auf WCAG-AA-Kontrast (mindestens 4,5:1 für Fließtext, 3:1 für große Überschriften). Liste jede nicht bestandene Kombination mit genauem Verhältnis auf und schlage die kleinste Anpassung vor.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/barrierefreie-farbpaletten-pruefen/)

## Interaktive KI-Präsentationen über MCP im Team teilen und bearbeiten

Mit Superprez teilst du Präsentationen aus Claude oder ChatGPT per Link und bearbeitest sie gemeinsam, statt ein PDF zu verschicken.

Du brauchst: Claude mit Connector zu Superprez.io

```text
Erstelle aus diesen Kennzahlen eine interaktive HTML-Präsentation mit drei Folien inklusive animiertem Umsatzdiagramm und veröffentliche sie anschließend über den Superprez.io-MCP-Server als teilbaren Live-Link.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/ki-praesentationen-im-team-teilen-und-ueberarbeiten/)

## KI-Videobausteine per CLI-Befehl direkt aus Claude Code steuern

Mit Minicut starten Agenten wie Claude Code und Codex Video-Befehle direkt im Terminal. Die Vorschau läuft im Browser.

Du brauchst: Coding-Agent, FFmpeg und Terminal-Kenntnisse

```text
Erstelle ein reproduzierbares FFmpeg-Skript für diese Rohdatei [input.mp4]: entferne Pausen über 1,2 Sekunden, normalisiere die Sprache auf -16 LUFS und exportiere zusätzlich eine 9:16-Vorschau von maximal 45 Sekunden.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/videoschnitt-ueber-cli-agenten/)

## Kleiner Betrieb: Bewertungen persönlich beantworten

Lass dir Antworten auf Kundenbewertungen entwerfen, die nach dir klingen. Veröffentlicht wird erst nach deiner Prüfung.

Du brauchst: Chat-App und die Bewertung

```text
Ich führe [Art des Betriebs]. Hier ist eine Bewertung ohne Namen: [einfügen]. Was war: [Leistung, neu oder Stammkundschaft, was gut ankam].

Schreib eine Antwort mit höchstens drei Sätzen, persönlich, ohne Werbesprache und ohne private Einzelheiten.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/bewertungen-im-kleinen-betrieb-persoenlich-beantworten/)

## LaTeX-Manuskripte mit Schnellkompilierung und MCP-Agenten bearbeiten

Der Online-Editor Tutki kompiliert kurze LaTeX-Artikel laut Entwickler in unter einer Sekunde und bindet Coding-Agenten per MCP ein.

Du brauchst: LaTeX-Kenntnisse und Agent mit Tutki-MCP

```text
Prüfe die `main.tex` meines LaTeX-Projekts über den Tutki-MCP-Server auf aktuelle Kompilierfehler, füge die vorbereitete Grafik `figures/ergebnisse.png` mit passender Bildunterschrift im Methodik-Abschnitt ein und kompiliere das PDF erneut.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/latex-dokumente-mit-schnellkompilierung-und-ki-bearbeiten/)

## n8n-Ablauf für Redaktionsgrafiken bis zur Freigabe planen

So planst du in n8n einen Ablauf, der Grafiken für die Redaktion erzeugt und vor der Veröffentlichung auf Freigabe wartet.

Du brauchst: n8n mit dem Kinetune-Node, Chat-App für den Entwurf

```text
Entwirf einen n8n-Ablauf mit fünf Schritten: 1) neuer Eintrag in Redaktionstabelle, 2) Prüfung auf Pflichtfelder, 3) Aufruf des Medien-Nodes, 4) Ablage in Prüfordner, 5) Benachrichtigung an die Redaktion zur Freigabe.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/medien-pipeline-in-n8n-steuern/)

## Neue Übungsaufgaben statt Lösungen aus dem Netz

Aus einem vorhandenen Test macht die KI neue Aufgaben zu denselben Fertigkeiten, deren Lösungen nicht im Netz stehen.

Du brauchst: Chat-App und die Lernziele oder alten Aufgaben

```text
Diese Lernziele soll meine Klasse [Stufe] erreichen: [Liste].

Schreib 10 neue Aufgaben, halb zum Ankreuzen, halb offen, mit Lösungsweg. Nichts aus bekannten Tests übernehmen. Wenn eine Aufgabe eine Grafik braucht, sag es deutlich.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/neue-uebungsaufgaben-zu-denselben-lernzielen-erstellen/)

## Online-Kurs aus eigenen Fachartikeln aufbauen

Aus deinen Fachartikeln macht die KI einen Online-Kurs mit Lektionen, Übungen und Lernzielen. Du prüfst jede Lektion.

Du brauchst: Chat-App und deine Fachartikel als Dateien

```text
Analysiere meine folgenden fünf Fachartikel, schlage eine sinnvolle didaktische Reihenfolge von Lektion 1 bis Lektion 5 vor und formuliere zu jeder Lektion kurze Übergänge sowie eine Zusammenfassung für die Kursseite.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/fachartikel-in-strukturierte-online-kurse-umwandeln/)

## Praxisnahe Informatik-Kurse mit einem agentischen Kursbaukasten aufbauen

Aus einem Prompt oder Lehrplan entstehen Module, Programmieraufgaben und Prüfungen. So arbeitet der Kursbaukasten Profound Academy.

Du brauchst: Chat-App oder Agent und Python-Kenntnisse

```text
Erstelle aus diesem Lehrplan für einen vierwöchigen Python-Grundkurs drei strukturierte Lernmodule mit je zwei Lektionen, einer praktischen Coding-Aufgabe inklusive Starter-Code, drei Testfällen und einer klaren Bewertungsrubrik.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/praxisnahe-lernkurse-mit-agentischer-pipeline-aufbauen/)

## Romankapitel nach Szenen, Figuren und Orten aufschlüsseln

Die KI zerlegt ein Romankapitel in Szenen, Figuren und Orte. So findest du Lücken und lose Fäden in deiner Geschichte.

Du brauchst: Chat-App und dein Romankapitel

```text
Zerlege das folgende Romankapitel in einzelne Szenen und extrahiere strukturiert alle vorkommenden Figuren, Orte, offenen Handlungs-Versprechen sowie Änderungen an Beziehungen jeweils mit genauem Absatzverweis, ohne eigenen Prosatext hinzuzufügen.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/buchkapitel-auslesen-und-handlungsstraenge-grafisch-ordnen/)

## Spracheingabe für Claude Code auf dem Mac (laut HN-Beitrag lokal oder per Cloud)

Mit VibeWhisper sprichst du lange Prompts in Claude Code ein, statt sie zu tippen. Entstanden ist die Mac-App an einem Wochenende.

Du brauchst: Claude Code und ein Code-Projekt

```text
Ich diktiere dir jetzt meine Anforderungen an das Refactoring der Zahlungslogik unstrukturiert per Sprache; gliedere meine Notizen anschließend in einen klaren Umsetzungsplan mit Akzeptanzkriterien und Dateiliste, bevor du Code änderst.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/spracheingabe-auf-dem-mac-wahlweise-lokal-oder-per-cloud-nutzen/)

## Unterrichtsstunde auf Lernziele prüfen

Lass die KI prüfen, ob deine Unterrichtsstunde klare Lernziele hat oder nur Spaß macht, und verbessert sie gemeinsam.

Du brauchst: Chat-App und dein Unterrichtsmaterial

```text
Prüfe diese Unterrichtseinheit. [Material anhängen]

Stell mir erst Fragen zu meinen Zielen. Dann sag: Wo passen Aktivität und Ziel nicht zusammen, und woran würde ich erkennen, dass etwas verstanden wurde?
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/unterrichtsstunde-mit-ki-auf-lernziele-pruefen/)

## Vertretungsstunde mit KI vorbereiten

Zwei Vertretungsstunden in weniger als 30 Minuten: So bereitet Claude Material mit Aufgaben für die Klasse vor.

Du brauchst: Chat-App, Thema und vorhandenes Material

```text
Ich brauche eine Vertretungsstunde für Klasse [Stufe] im Fach [Fach], [Minuten] Minuten. Thema: [Thema], davor dran war: [Inhalt]. Die Vertretung kennt das Fach nicht. Geräte vorhanden: [ja oder nein].

1. Frag nach, was dir fehlt.
2. Schreib ein Arbeitsblatt mit drei Aufgaben, von leicht nach anspruchsvoll.
3. Schreib eine halbe Seite für die Vertretung: Ablauf mit Minuten, Lösungen, Zusatzaufgabe.
4. Nenne nur Quellen, die ich prüfen kann.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/vertretungsstunde-mit-ki-vorbereiten/)

## Vier Claude-Code-Agenten mit Git-Übergabekapsel statt Auto-Komprimierung betreiben

Vier Claude-Code-Agenten übergeben ihren Stand bei 80 Prozent Kontext an Git, damit keine Entscheidung verloren geht.

Du brauchst: Claude Code am Computer

```text
Wir nähern uns dem Kontextlimit. Schreibe jetzt eine Übergabekapsel als Markdown-Datei [kapsel.md]: 1) exakter Aufgabenstand, 2) getroffene Redaktionsentscheidungen, 3) was beim ersten Schritt in der frischen Sitzung sofort lokal nachgeprüft werden muss (nichts erfinden, Fehlendes als „Unbekannt“ markieren).
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/vier-claude-code-agenten-mit-git-uebergabe-betreiben/)
