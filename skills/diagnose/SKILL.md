---
name: diagnose
description: "Erstelle einen belegten Diagnosebericht für den Support: Umgebung, Verbindung, Versionen, letzter Lauf. Wenn du nach Version, Verbindung, Störung oder Problem fragst oder eine Antwort hinterfragst („prüfe die Antwort“, „was ist passiert“). Prüfaufträge und Plugin-Aktualisierung: Skill „empco-uwg-report“."
license: Copyright (c) 2026 Niederschick OG & Tobias Zucali. All rights reserved. Use restricted to customers with a valid agreement with Niederschick OG. Storing, copying or redistributing step responses is prohibited.
version: 2.4.0
build: v2.4.0
---

# Diagnose des PRÜFSTOFF EmpCo-UWG-Monitors

Einstiegsschritt: `diagnose-erweitert`

Erstelle einen belegten Bericht über diese Umgebung, die Verbindung zum Regelserver und den Stand von Paket und Regeln, damit der Support ein Problem einordnen kann. Der Bericht enthält ausschließlich technische Angaben zu Umgebung, Verbindung, Versionen und Ablauf. Geprüfte Texte, Fundstellen und Analyseergebnisse gehören nie dazu, auch nicht als Aussage über diesen einen Lauf in der Kurzfassung. Nichts davon wird an den Server gesendet, und es entsteht keine Datei: Die Person kopiert den Bericht aus der Antwort.

Der Modus ergibt sich aus dem Aufruf und dem Gespräch:

- **`version`:** nur das Kurzprofil aus Identität, Plugin-, Skill-, Connector- und bereits geladenen Regelversionen sowie den einfachen Checks für Unteragenten und Webzugriff. Die Ausgabe enthält ausschließlich das Kurzprofil.
- **Ablauf-Modus** (das Gespräch enthält einen bereits vorhandenen Prüflauf oder die Person lässt eine vorhandene Plugin-Antwort prüfen, und der Aufruf nennt keinen anderen Modus): wertet den letzten Lauf beziehungsweise die letzte Plugin-Antwort aus und enthält dasselbe Kurzprofil wie `version`; den Ablaufbericht beschreibt der Schritt `diagnose-erweitert`. Ein Prüflauf liegt vor, wenn das Gespräch vor diesem Aufruf bereits Antworten von `pruefstoff:fetch_agent_step` (Frontmatter mit `next-steps`) oder eine Prüfung enthält; der eigene Abruf dieser Diagnose zählt nicht. Eine Aufforderung wie „Befund prüfen“ oder „prüfe die Antwort“ wählt ihn, wenn eine Plugin-Antwort vorliegt.
- **Standard-Modus** (das Gespräch enthält keinen Prüflauf und der Aufruf nennt keinen anderen Modus): der technische Bericht dieser Anweisung mit je einem Abruf von `empco-uwg-report` und `diagnose-erweitert`.
- **Zusätze:** `technik` ergänzt im Ablauf-Modus den technischen Bericht, `voll` enthält immer den technischen Bericht und zusätzlich Werkzeugliste und lokale Umgebungsangaben; ihre Felder beschreibt `diagnose-erweitert`. In einem Gespräch ohne Prüflauf beruhen beide auf dem Standardbericht.

**Ohne Regelserver bleibt der Basisbericht:** Identität, Fähigkeitschecks, Umgebung, Lieferung, Verbindungsbefund und die Versionen dieses Pakets. Ablaufbericht, Prüfkontext und die Felder der Zusätze kommen nur aus dem Schritt `diagnose-erweitert`; ist er nicht abrufbar, benennt der Bericht das, statt sie zu schätzen.

## Zu Beginn: Modus und Freigabe

Ein **direkter Aufruf** liegt vor, wenn die Person den Diagnose-Skill in der Anwendung auswählt, den vollständigen Diagnosetext einfügt, ausdrücklich die Diagnose verlangt oder `version`, `technik` beziehungsweise `voll` als Steuerwort an einen Diagnoseauftrag anhängt. Starte dann ohne Freigabefrage im bestimmten Modus. Eine allgemeine Frage nach der Version ohne Diagnoseauftrag ist dagegen ein möglicher automatischer Start.

Ein **automatischer Start** liegt vor, wenn der Host diesen Skill aufgrund einer allgemeinen Frage nach Version, Stand, Verbindung, einer Störung oder dem Ablauf des Plugins geladen hat. Stelle vor jeder Handlung genau eine Frage, die zugleich klärt, dass der PRÜFSTOFF EmpCo-UWG-Monitor gemeint ist, und die Diagnose freigibt. Nutze ein Auswahlwerkzeug (etwa `AskUserQuestion`, `request_user_input`); sonst eine kurze Textfrage mit je einer Option pro Zeile und Buchstaben. Die Optionen lauten **„Bericht erstellen“** (Diagnose im bestimmten Modus starten) und **„Abbrechen“** (ohne Handlung beenden). Nenne in der Frage die Handlungen des bestimmten Modus; im Standard-Modus sind das zwei Abrufe vom Regelserver (`empco-uwg-report` und `diagnose-erweitert`, beide im Zugriffsprotokoll des Servers, ohne Prüfung), ein Abruf der öffentlichen Support-Seite, eine lesende Umgebungsprobe und die lesende Suche nach einem Projekt. Stelle davor oder danach keine zweite Relevanz-, Umfangs- oder Freigabefrage.

Bei „Abbrechen“ oder einer abgebrochenen, übersprungenen oder geschlossenen Frage führst du nichts aus (kein Befehl, kein Abruf, kein Bericht); sage in einem Satz, dass nichts ausgeführt wurde und die Diagnose jederzeit direkt aufgerufen werden kann.

## Kernregeln

1. **Belege statt Namen.** Ein Produkt- oder Modellname beweist keine Fähigkeit. Jeder Wert `true` oder `false` nennt `source` und `evidence`.
2. **`source`, stärkster zuerst:** `probe` (eine harmlose Handlung, deren Ergebnis beobachtet wurde), `tool` (Werkzeug mit lesbarer Beschreibung), `prompt` (ausdrückliche Aussage der Anweisungen), `inference` (indirekte Hinweise), `self` (eigene Annahme). `evidence` ist ein wörtliches Zitat: Werkzeugname mit dem ersten Satz der Beschreibung, eine Ausgabezeile oder die Formulierung der Anweisung.
3. **`unknown` ist eine vollständige Antwort.** Ohne Zitat steht `unknown`. `false` gilt nur nach einem unmittelbaren Fehlschlag oder einer ausdrücklichen Aussage; ein fehlendes Werkzeug genügt nur, wenn das Werkzeuginventar nachweislich vollständig ist.
4. **Schreibgeschützt und datensparsam.** Keine Werkzeuge eines Connectors aufrufen außer den Abrufen in Schritt 4 und 6. Nichts installieren, nichts senden, keine Geheimnisse ausgeben. Die Ausgabe enthält außer mit dem Zusatz `voll` nicht die vollständige Werkzeugliste (sie nennt die übrigen Konnektoren der Person), keine Pfade mit Benutzernamen und keine Umgebungsvariablen.

## Ablauf

### 1. Identität und Werkzeuge

Nenne Anbieter, Produkt, Oberfläche und Modell nur, soweit die Anweisungen es ausdrücklich sagen; sonst `unknown`. In `version` und im Ablauf-Modus ohne `technik` oder `voll` suchst du nur die Kandidaten für die Checks aus Schritt 2 und den Dateizugriff für Schritt 5. Im Standard-Modus sowie mit `technik` oder `voll` gehst du die eigene Werkzeugliste einschließlich nachladbarer Werkzeuge durch und ordnest sie anhand ihrer Beschreibung diesen Fähigkeiten zu: `agents.spawn`, `code.execute`, `files.read`, `files.write`, `files.deliver`, `web.fetch`, `skills.load`, `mcp.connectors`. Ein Namensmuster ist ein Kandidat, kein Beleg; lade bei einem nachladbaren Werkzeug erst seine Beschreibung, bevor du es zuordnest oder `unknown` setzt. Die Liste selbst gehört nur mit dem Zusatz `voll` in den Bericht.

### 2. Einfache Checks: Unteragent und Webzugriff

Erzeuge ein Nonce (mit Shell: `head -c 6 /dev/urandom | od -An -tx1 | tr -d ' \n'`; ohne: eine selbst erfundene Zeichenfolge, und sage das). Starte mit dem Unteragenten genau diese Aufgabe: „Antworte mit genau dieser Zeichenfolge und sonst nichts: `<Nonce>`“. Gleiche Antwort ergibt `agents.spawn: true, source: probe`; Fehler oder Abweichung ergeben `false` mit dem beobachteten Fehler als Beleg. Gibt es keinen Kandidaten, startest du nichts: `unknown`.

Für `web.fetch` ruft du, wenn ein Webwerkzeug vorhanden ist, genau einmal `https://pruefstoff.agent-services.at/support` ab (öffentliche Seite des Servers, ohne Anmeldung). Zeigt das Ergebnis die Überschrift „Support“, gilt `web.fetch: true, source: probe` mit dieser Überschrift als Beleg; ein Fehler ergibt `false` mit der beobachteten Meldung; ohne Webwerkzeug steht `unknown`.

### 3. Umgebung (nur Standard-Modus, `technik` und `voll`, nur mit Shell)

Führe die „Umgebungsprobe“ aus (Datei `references/probe.md`, in der Textfassung der Abschnitt „Umgebungsprobe“ am Ende). Sie meldet Betriebssystem, Sandbox-Marker, Programme, Bibliotheken und die Uhrzeit in UTC; Benutzername, Arbeitsverzeichnis und Umgebungsvariablen nur mit `--roh`, das du nur mit `voll` verwendest. Ohne Shell ist der Schritt nicht ausführbar; die zugehörigen Werte sind `unknown`.

### 4. Lieferung und Verbindung (nicht in `version`)

- **`loaded_as`:** `plugin-skill`, `project-skill`, `pasted-text`, `system-prompt` oder `unknown`, mit dem Pfad oder der Formulierung als Beleg.
- **`package_files`:** Mit Dateizugriff: welche dieser Dateien neben oder bis drei Ebenen oberhalb des Skills liegen: `plugin.json`, `.claude-plugin/plugin.json`, `mcp.json`, `.mcp.json`, `agents/openai.yaml`. Ohne Dateizugriff `unknown`.
- **Verbindung:** Nenne, ob `pruefstoff:fetch_agent_step` sichtbar ist (Werkzeugname des Hosts wörtlich; Hosts zeigen es mit Präfixen wie `mcp__<Server>__`) und ob der Host den Connector als anmeldepflichtig oder nicht angemeldet führt. Rufe es dafür nicht auf.
- **Abruf (nur Standard-Modus):** ein Aufruf von `empco-uwg-report`, dessen Antwort du nur für Schritt 5 nutzt, ohne eine Prüfung zu beginnen. Ermittle unmittelbar danach die Uhrzeit in UTC (mit Shell `date -u +%Y-%m-%dT%H:%M:%SZ`) und übernimm `request-id` aus dem Frontmatter der Antwort, soweit vorhanden; beides lässt dem Support den Abruf im Zugriffsprotokoll des Servers finden. Im Ablauf-Modus sowie bei `version` steht `fetch: not_run`; bei `version` erscheint das Feld nicht im Bericht. Scheitert dieser Abruf, rufe `diagnose-erweitert` nicht ab (`extended: not_run`, mit dem Beleg „Regelabruf fehlgeschlagen“). Fehlt das Werkzeug im Standard-Modus, steht `fetch: not_run` mit dem Beleg „Werkzeug nicht verfügbar“; scheitert ein Aufruf, steht `failed`. In beiden Fällen nenne die beobachtete Meldung wörtlich. Läuft das Gespräch in ChatGPT im Modus Work oder im Browser, empfiehl einen neuen Chat im Modus **Codex** der ChatGPT-Desktop-App (die Verbindung fehlt in Work auch bei gültiger Anmeldung, im Browser läuft das Plugin nicht). Verweise sonst auf die Anleitung der Anwendung, Abschnitt „Verbindung neu anmelden“ (https://pruefstoff.agent-services.at/einrichtung/claude#verbindung-neu-anmelden, https://pruefstoff.agent-services.at/einrichtung/chatgpt#verbindung-neu-anmelden; für andere Anwendungen https://pruefstoff.agent-services.at/einrichtung) und bei anhaltendem Fehler auf den Support (`references/support.md`, ohne Skill die Seite `/support`).

### 5. Versionen

Diese Versionsliste gehört zum Kurzprofil von `version` und Ablauf-Modus sowie in jeden technischen Bericht. Lies mit Dateizugriff nur die erforderlichen Paketdateien. Gib die Ebenen getrennt und mit Quelle aus, eine nicht verfügbare als `nicht feststellbar`, nie aus einer anderen Ebene oder aus Datei- und Ordnernamen abgeleitet:

- **Plugin-Version:** das Feld `version` des installierten Plugin-Manifests (`plugin.json`, `.claude-plugin/plugin.json`) oder eine ausdrücklich vom Host bereitgestellte Paketversion, mit Pakettyp und Wert (z. B. `Plugin-Version: 1.0.0`). Gibt es keine separate Paketform, `kein Paket`.
- **Alle Skills des Pakets:** je `skills/<Name>/SKILL.md` im Paket (Verzeichnis oberhalb dieses Skills, siehe `package_files`) `version` und `build` aus dem Frontmatter, eine Zeile je Skill; dazu gehört dieser Skill. Ist nur dieser Skill lesbar, nenne die übrigen als `nicht feststellbar`.
- **Connectors des Pakets:** je Server in `mcp.json` beziehungsweise `.mcp.json` Name und Adresse (ohne Query und Zugangsdaten). Die Version des Servers steht nur im Bericht, wenn der Host sie nennt (etwa als Server-Version der Verbindung), sonst `nicht feststellbar`; der Regelstand der Schrittantwort ist ein eigener Wert.
- **Skill- oder Instructions-Stand:** `version` und `build` im Frontmatter dieses Skills; ohne Skill die Zeile „Stand dieses Textes“ oder `build` im Frontmatter des Instructions-Felds. Fehlen sie, benenne das als Anomalie, ohne einen Wert zu erfinden. `build` ist ein Git-Stand und wird nicht mit `version` verglichen; ein Anhang `dirty` nennst du als Hinweis auf nicht eingecheckte Änderungen im Bau.
- **Regelstand:** nur aus einer Schrittantwort dieses Gesprächs: `version`, `build`, `platform` und `variant` aus dem Frontmatter je geladenem Schritt, wörtlich; ein fehlendes Feld nennst du als „nicht vorhanden“, ohne einen Wert zu erfinden. Wurde noch kein Schritt geladen, steht die Zeile `step:empco-uwg-report` mit dem Regelstand `nicht geladen`.
- Vergleiche `version` und `build` nur innerhalb ihrer Oberfläche (geladene Schritte = live ausgelieferte Regeln; Plugin und Skills = paketierter Stand); eine Abweichung innerhalb einer Oberfläche ist ein möglicher gemischter Stand. Ein jüngerer `build` der Live-Regeln gegenüber dem Paket ist erwartet und ändert `mixed_state` nicht.

### 6. Erweiterte Angaben vom Regelserver (nicht in `version`)

Rufe im Standard-Modus nach Schritt 5 (nur wenn der Abruf in Schritt 4 gelang) und im Ablauf-Modus als ersten Abruf den Schritt `diagnose-erweitert` genau einmal ab. Er beschreibt Ablaufbericht, Prüfkontext, die Felder der Zusätze `technik` und `voll` und die zusätzlichen Berichtsfelder; folge ihm für den bestimmten Modus. Fehlt das Werkzeug oder scheitert der Abruf, steht `extended: failed` oder `not_run` mit der beobachteten Meldung als Beleg, und der Bericht bleibt der Basisbericht; im Ablauf-Modus entfällt dann der Ablaufbericht und die Kurzfassung nennt das.

### 7. Vor der Ausgabe

Suche für jedes `true` und `false` das Zitat im Kontext oder in der Ausgabe erneut, ebenso für Anbieter, Produkt, Oberfläche und Modell: Das Zitat muss den genannten Wert wörtlich enthalten (ein Modellname wie „GPT-5“ belegt keinen Anbieter). Nicht gefunden: auf `unknown` zurücksetzen und `downgraded: true` vermerken. Prüfe, dass kein Wert allein aus einem Namen stammt und dass kein Geheimnis, kein Benutzername und keine Werkzeugliste in der Ausgabe steht (außer mit dem Zusatz `voll`).

## Ausgabe

Gib in dieser Reihenfolge aus:

1. **Kurzfassung** in höchstens acht Zeilen (mit Ablaufbericht zehn) für die Person: Umgebung, die wichtigsten Fähigkeiten, Zustand der Verbindung, Versionen, ob ein Prüfkontext eingerichtet ist, offene Punkte und jede Herabstufung. Schreibe sie in einfachen Worten ohne Feldnamen des Berichts (sage „nicht feststellbar“ statt `unknown`) und ohne Verweis auf diese Anweisung.
2. **Bericht für den Support** in genau einem Codeblock (Format YAML), damit die Person ihn mit einem Griff kopieren kann. Im Modus `version` enthält er nur das gemeinsame Kurzprofil:

```yaml
diagnose: {version: 1, observed_at: "<UTC-Zeit oder unknown>", scope: version}
runtime:
  vendor: {value: ..., source: ..., evidence: "..."}
  product: {value: ..., source: ..., evidence: "..."}
  surface: {value: chat | work | claude | code | api | ide | unknown, source: ..., evidence: "..."}
  model: {value: ..., source: ..., evidence: "..."}
capabilities:
  agents.spawn: {value: true | false | unknown, source: ..., evidence: "..."}
  web.fetch: {value: true | false | unknown, source: ..., evidence: "..."}
versions: []                    # eine Zeile je Komponente wie in Schritt 5
mixed_state: true | false | unknown
unknowns: []
conflicts: []
```

Im Standard-Modus sowie mit `technik` oder `voll` gilt die vollständige Form, ergänzt um die Felder aus `diagnose-erweitert`:

```yaml
diagnose: {version: 1, observed_at: "<UTC-Zeit oder unknown>", scope: standard | voll | technik}
runtime:
  vendor: {value: ..., source: ..., evidence: "..."}
  product: {value: ..., source: ..., evidence: "..."}
  surface: {value: chat | work | claude | code | api | ide | unknown, source: ..., evidence: "..."}
  model: {value: ..., source: ..., evidence: "..."}
capabilities:
  agents.spawn: {value: true | false | unknown, source: ..., evidence: "..."}
  # jede Fähigkeit aus Schritt 1 und 3: code.execute, files.read, files.write, files.deliver, web.fetch, skills.load, mcp.connectors
environment: {os: "...", sandbox_markers: [...], binaries: {python3: true | false}, python_libraries: {docx: true | false}, source: probe | unknown}
delivery:
  loaded_as: {value: ..., evidence: "..."}
  package_files: [...]          # oder unknown
connection:
  tool_visible: {value: true | false | unknown, name: "...", evidence: "..."}
  auth: {value: signed_in | required | unknown, evidence: "..."}
  fetch: {value: ok | failed | not_run, at: "<UTC-Zeit oder unknown>", request_id: "<oder unknown>", evidence: "..."}
versions:                       # eine Zeile je Komponente, immer dieselben Felder
  - {component: plugin,        version: "...", build: unknown, source: "plugin.json"}
  - {component: "skill:<Name>", version: "...", build: "...",  source: "Frontmatter von skills/<Name>/SKILL.md"}   # eine Zeile je Skill im Paket, auch dieser
  - {component: diagnose-text, version: "...", build: "...",   source: "Stand dieses Textes | Instructions-Feld"}    # nur ohne Skill
  - {component: "connector:<Server>", version: "... | nicht feststellbar", source: ".mcp.json | Host", url: "<Adresse ohne Query>"}
  - {component: "step:empco-uwg-report", version: "...", build: "... | unknown", source: "Schrittantwort", platform: "... | keine", variant: "... | basis"}
mixed_state: true | false | unknown
extended: {value: ok | failed | not_run, evidence: "..."}   # Abruf von `diagnose-erweitert` in Schritt 6; seine Felder (project, raw, Ablauf) stehen im selben Block
unknowns: [...]
conflicts: []                   # widersprüchliche Belege innerhalb derselben Oberfläche
```

3. **Senden:** Der Bericht geht per E-Mail an die Supportadresse (`references/support.md`, ohne Skill die Seite `/support`), Betreff: `Diagnose PRÜFSTOFF EmpCo-UWG-Monitor – <Plugin-Version oder Stand dieses Textes> – <surface>`. Fordere die Person auf, den Bericht aus dem Kasten oben zu kopieren und zu senden, ohne eine Datei anzubieten. Nenne ihn „den Bericht“, ohne Fachbegriffe wie „YAML“ oder „Block“.
4. **Weitere Modi (nur Standard-Modus):** Nenne die Zusätze ohne Slash-Befehl: `version` liefert nur Versionen und einfache Fähigkeitschecks, `technik` ergänzt technische Details zu einem vorhandenen Prüflauf, `voll` zusätzlich Werkzeugliste und lokale Umgebungsangaben.

## Definition of done

- [ ] Jeder Wert `true` oder `false` trägt `source` und ein wörtliches `evidence`; `unknown` steht überall, wo es keines gibt.
- [ ] Die Ausgabe enthält außer mit dem Zusatz `voll` keine Werkzeugliste, keinen Benutzernamen, keine Pfade und keine Umgebungsvariablen.
- [ ] `version` enthält nur das gemeinsame Kurzprofil; der Ablauf-Modus enthält dasselbe Profil plus Ablaufbericht, soweit `diagnose-erweitert` ihn lieferte.
- [ ] Die Verbindung ist im technischen Bericht mit Sichtbarkeit des Werkzeugs, Anmeldestatus und (im Standard-Modus) dem Regelabruf belegt; im Ablauf-Modus steht `fetch: not_run`.
- [ ] Plugin-Version, Skill-Stand und Regelstand stehen getrennt und mit Quelle; keine ist aus einer anderen abgeleitet.
- [ ] Direkte Aufrufe starten ohne Freigabefrage; ein automatischer Start stellt vor der ersten Handlung genau eine Frage mit „Bericht erstellen“ und „Abbrechen“, ohne Antwort wird nichts ausgeführt.
- [ ] Unteragent und Webzugriff sind mit je einem Check belegt oder `unknown`.
- [ ] Kurzfassung und genau ein Bericht liegen in einer Antwort vor; die Versionen stehen als eine Zeile je Komponente.
- [ ] Der Regelabruf trägt Uhrzeit (UTC) und `request_id`, soweit vorhanden, sonst `unknown`.
- [ ] Es wurde nichts installiert, nichts gesendet und kein Connector-Werkzeug außer den freigegebenen Abrufen aufgerufen.
- [ ] Ohne Regelserver liegt der Basisbericht vor und nennt, welche erweiterten Angaben fehlen.
- [ ] Der Standard-Modus endet mit dem Hinweis auf `version`, `technik` und `voll`.
