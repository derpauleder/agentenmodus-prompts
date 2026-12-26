# Vertrieb, Marketing & Kundenservice

Angebote, Kundenanfragen, Kampagnen und Nachfassen ohne Assistenz.

## Angebot aus Kundenanfrage und Leistungskatalog schreiben

Aus einer Kundenanfrage und deinem Leistungskatalog entsteht ein Angebotsentwurf. Du prüfst Preise und Umfang, bevor er rausgeht.

Du brauchst: Chat-App, Kundenanfrage und Leistungskatalog

```text
Analysiere diese Kundenanfrage [Daten] und erstelle auf Basis unseres festen Leistungskatalogs [Katalog] einen konkreten Angebotsentwurf ohne erfundene Zusatzleistungen. Falls der Entwurf abgelehnt wird, überarbeite ausschließlich die bemängelten Punkte anhand der Prüfnotiz.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/angebote-aus-lead-daten-in-n8n-automatisch-vorbereiten/)

## B2B-Shopify-Kataloge und Preise über n8n und MCP überwachen

Ein n8n-Workflow beobachtet öffentliche Preise, Rabatte und Verfügbarkeit in anderen Shopify-Shops und gibt Änderungen weiter.

Du brauchst: n8n mit Apify-Konto für den Datenexport

```text
Vergleiche diesen exportierten Shopify-Produktdatensatz [CSV/JSON einfügen] mit dem letzten Lauf. Liste alle Artikel mit verändertem `changeStatus`, berechne die neue Rabattspanne gegenüber `compareAtPrice` und markiere Artikel, bei denen `available` auf `false` gesprungen ist.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/b2b-shop-kataloge-und-preise-per-n8n-mcp-ueberwachen/)

## CRM- und Support-Daten über einen zentralen MCP-Server durch Agenten pflegen lassen

Salestrics verbindet CRM, Support, Abrechnung und E-Mail über einen MCP-Server mit Claude. Freigaben bleiben beim Menschen.

Du brauchst: Claude mit MCP-Anbindung an CRM und Support

```text
Definiere für unseren CRM- und Support-MCP-Server eine Freigabematrix: Welche Lese- und Standardaktionen darf der Agent autonom ausführen, und bei welchen Schritten (Erstattung, Löschung, Massenmail) muss er zwingend auf menschliche Bestätigung warten?
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/crm-und-umsatzdaten-ueber-offenen-mcp-server-pflegen/)

## Drei Nachfass-Nachrichten nach dem Erstgespräch schreiben

Lass dir drei Nachfass-Nachrichten nach einem Erstgespräch schreiben, die aufeinander aufbauen und nicht drängeln.

Du brauchst: ChatGPT, Claude oder Gemini im Browser

```text
Entwirf eine dreistufige, zurückhaltende Nachfass-Sequenz (Tag 0, Tag 4, Tag 10) für bestehende Interessenten nach einem Erstgespräch über [Angebot]. Jede Nachricht soll Bezug auf die vorherige nehmen, maximal 80 Wörter umfassen und bei jeder Rückmeldung sofort stoppen.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/nachfass-agent-fuer-offene-rueckmeldungen-aufbauen/)

## Festlegen, was ein KI-Kundenservice allein erledigen darf

Leg fest, was ein KI-Kundenservice allein beantworten darf, was er nur vorbereitet und was immer ein Mensch entscheidet.

Du brauchst: ChatGPT, Claude oder Gemini im Browser

```text
Erstelle mir eine `policies.md`-Datei für unseren Kundensupport-Agenten: Liste klar auf, welche Standardfragen und Kleinerstattungen bis [Betrag] er selbstständig erledigen darf, was menschliche Freigabe braucht und welche Kundendaten niemals geteilt werden dürfen.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/support-agenten-direkt-aus-claude-code-einrichten/)

## Gesprächsleitfaden für ein KI-Telefon im Störungsdienst

Lass dir einen Leitfaden schreiben, nach dem ein KI-Telefon Störungen aufnimmt und dringende Fälle an Menschen übergibt.

Du brauchst: ChatGPT, Claude oder Gemini im Browser

```text
Erstelle einen strukturierten Gesprächsleitfaden für einen Telefon-KI-Agenten im Störungsdienst [Branche]. Definiere genau, welche Daten der Agent vor einer Ticket-Erstellung erfragen muss, bei welchen Stichworten er sofort an einen Menschen übergibt und wie eine 3-Zeilen-Übergabezusammenfassung aussehen soll.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/geschaeftstelefon-mit-ki-vorbereitung-und-freigabe-steuern/)

## Kundengespräche prüfen: Wer ist still unzufrieden – und warum?

Lass anonymisierte Kundennachrichten auswerten: Wer ist zufrieden, wer schweigt, wer hatte ein Problem? Mit Zitat zum Nachprüfen.

Du brauchst: ChatGPT, Claude oder Gemini im Browser

```text
Für [Art des Betriebs], [Zeitraum], [Anzahl] anonymisierte Fälle (#1, #2 …):
[Nachrichten einfügen]

Ordne jeden Fall in „zufrieden“, „schweigt“, „Problem“ oder „unklar“ ein. Zitiere die entscheidende Zeile wörtlich und erfinde nichts. Nenne dann:
1. Anzahl und Prozent je Gruppe (mit Rechenweg)
2. Top-3-Gründe, getrennt nach Arbeit und Organisation
3. Alle Nummern aus „Problem“, „schweigt“ und „unklar“ zum Nachlesen.
Keine Kundenantworten entwerfen.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/kundengespraeche-auf-unzufriedene-kunden-pruefen/)

## Kundenmails aus eigenen Stichpunkten formulieren

Du gibst die Stichpunkte, die KI formuliert die Kundenmail. Inhalt und Versand bleiben bei dir.

Du brauchst: Chat-App und ein Beispiel für deinen Ton

```text
Ich beantworte eine Kundenfrage. Die Frage ohne Namen: [einfügen]. Das will ich sagen: [Stichpunkte].

1. Schreib daraus eine freundliche, klare Antwort in meinem Ton. Beispiel für meinen Ton: [eigene Mail ohne Namen].
2. Füge keinen Rat, Preis oder Termin hinzu, den ich nicht genannt habe.
3. Sag mir, falls eine Frage der Kundschaft offen bleibt.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/kundenmails-aus-eigenen-stichpunkten-mit-ki-formulieren/)

## Lokales Kunden-CRM per MCP-Schnittstelle mit KI-Agenten pflegen

Die Mac-App CabinCRM hält Kunden und Angebote in einer Datei auf deinem Rechner. Claude, Codex oder Gemini pflegen sie per MCP.

Du brauchst: Claude mit CabinCRM am Mac

```text
Verwandle diese Gesprächsnotiz [Notiz] in ein strukturiertes CRM-Update: Firma, Ansprechperson, Angebotsstatus, nächster Schritt und genaues Wiedervorlage-Datum. Zeige mir die Felder vor dem Speichern im MCP-CRM zur Freigabe.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/lokales-crm-per-mcp-pflegen/)

## Offene Angebote nachfassen: Entwürfe für drei Kontakte

Lass dir für offene Angebote passende Nachfass-Nachrichten entwerfen, je Kontakt eine. Du prüfst und verschickst selbst.

Du brauchst: Chat-App und deine Liste offener Angebote

```text
Ich habe jetzt 30 Minuten Zeit für Geschäftsentwicklung. Prüfe meine Liste offener Angebote [Liste], wähle die drei Kontakte mit dem ältesten offenen Rückstand und formuliere zu jedem einen kurzen, sachlichen Rückfrage-Entwurf auf Deutsch.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/akquise-cockpit-aus-claude-code/)

## Öffentliche Firmendaten aus Schema.org über n8n und MCP strukturieren

Eine n8n-Vorlage liest öffentliche Firmendaten wie Adresse und Öffnungszeiten aus Webseiten aus und gibt sie ans CRM weiter.

Du brauchst: n8n, Apify-Token und Umgang mit JSON

```text
Erstelle eine JSON-Eingabe für eine strukturierte Firmenrecherche über [5 Domain-URLs] mit maximal 10 Seiten pro Website. Prüfe anschließend die zurückgegebenen JSON-LD-Felder auf fehlende Adressen oder Öffnungszeiten und gib eine saubere CSV-Tabelle aus.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/geschaeftsleads-aus-strukturdaten-ueber-n8n-mcp-sammeln/)

## Regeln und Rückgabe-Ablauf für einen KI-Kundenservice

Leg fest, wie ein KI-Kundenservice Rückgaben behandelt und wann ein Mensch übernimmt. Mit Ablauf zum Übernehmen.

Du brauchst: ChatGPT, Claude oder Gemini im Browser

```text
Formuliere für unseren Kundenservice-Agenten drei klare Verhaltensregeln (Directives) und einen mehrstufigen Rückgabe-Ablauf (Routine), inklusive fester Abbruchkriterien für die sofortige Übergabe an eine menschliche Fachkraft.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/offene-kundenservice-agenten-fuer-support-anfragen-betreiben/)

## Testfragen für den Kundenservice aus Hilfeseiten erstellen

Aus deinen Hilfeseiten entstehen Testfragen, mit denen du prüfst, ob dein Kundenservice richtig antwortet.

Du brauchst: Chat-App mit Websuche und dein Helpcenter

```text
Lies unsere Helpcenter-Struktur [URLs/Themen] ein und erstelle zehn häufige Support-Testfragen inklusive erwarteter Quellenlinks sowie klaren Übergaberegeln, wann ein Ticket zwingend an den menschlichen Support eskaliert werden muss.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/kundenanfragen-ohne-pro-sitz-lizenz-mit-ki-bearbeiten/)

## Wiederkehrende Vertriebsaufgabe in vier Schritte zerlegen

Zerleg eine wiederkehrende Vertriebsaufgabe in vier Schritte und leg fest, welchen die KI übernimmt und was du freigibst.

Du brauchst: ChatGPT, Claude oder Gemini im Browser

```text
Zerlege diese wiederkehrende Vertriebsaufgabe [Beschreibung] in einen 4-Schritte-Workflow: 1) benötigte Eingabedaten, 2) Prüfregeln für Vollständigkeit, 3) Entwurfserstellung, 4) menschlicher Freigabepunkt vor Versand.
```

[Ablauf, Quelle und Hinweise](https://agentenmodus.de/beispiel/vertriebs-workflows-automatisieren/)
