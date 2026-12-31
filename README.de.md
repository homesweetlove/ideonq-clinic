<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

# IDEONQ Clinic — UI-Demo für Klinikaufnahme, Warteschlange und Terminplanung (Clinic Management UI Showcase)

Dies ist eine **offlinefähige statische Web-Demo**, die Abläufe für Klinikaufnahme und Warteschlange, Termin- und Behandlungsraumpläne, Beispielakten und operative Checklisten für das Personal zeigt. Es handelt sich um einen abhängigkeitsfreien Vanilla-JavaScript-**Prototyp einer Klinikverwaltungs-UI**, der jede Interaktion im Browserspeicher hält und nur synthetische Daten verwendet.

<p>
  <a href="https://github.com/homesweetlove/ideonq-clinic/actions/workflows/verify.yml"><img src="https://github.com/homesweetlove/ideonq-clinic/actions/workflows/verify.yml/badge.svg" alt="Verify public showcase"></a>
  <a href="https://ideonq-clinic.vercel.app"><img src="https://img.shields.io/badge/demo-Vercel-000000?logo=vercel&logoColor=white" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/Node.js-%3E%3D20-339933?logo=node.js&logoColor=white" alt="Node.js 20 or newer">
  <img src="https://img.shields.io/badge/JavaScript-vanilla%20ES%20modules-F7DF1E?logo=javascript&logoColor=black" alt="Vanilla JavaScript ES modules">
  <img src="https://img.shields.io/badge/dependencies-none-blue" alt="No external dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License"></a>
</p>

![ideonq-clinic demo](docs/demo.gif)

[**▶ Interaktive Web-Demo öffnen**](https://ideonq-clinic.vercel.app)

> **Public demonstration only.** Every person, record, schedule, clinic, and event shown here is invented. This repository contains **no production backend, real health records, authentication system, database schema, credentials, or deployment configuration.**

IDEONQ Clinic Public Showcase ist eine eigenständige statische Web-Demo, die die Produktrichtung und die Bildschirmabläufe von IDEONQ Clinic vorstellt. Es ist kein Projekt, das ein reales Betriebssystem einer medizinischen Einrichtung veröffentlicht oder echte Patientendaten verwendet.

**[Interaktive Web-Demo öffnen](https://ideonq-clinic.vercel.app)** — enthält einen geführten Ablauf in vier Schritten, ein responsives Layout und eine synthetische Akten-Schublade.

- Keine API-Aufrufe, Anmeldung, Cookies, Analysen, Browserspeicher oder externe Abhängigkeiten.
- Alle Beispielpatienten, Termine und Kliniknamen sind ausdrücklich fiktiv.
- Änderungen bleiben im Speicher und werden beim Neuladen zurückgesetzt.
- Das Wechseln der Rolle ändert nur die Demonstrations-UI; es implementiert keine Autorisierung.
- Das private klinische Backend, die Quellhistorie, Datenbankmigrationen, Zugangsdaten und Betriebskonfiguration sind **nicht enthalten**.

### Features

- **Dashboard** — Zähler für Aufnahme, Warten, in Behandlung und abgeschlossen sowie der Status der Behandlungsräume 1, 2 und 3
- **Aufnahme · Warteschlange** — Tafeln für wartend / in Behandlung / abgeschlossen. Suche nach Patientenname, Aufnahmecode oder Behandlungsraum, danach Aufruf oder Abschluss
- **Statusübergänge** — `대기 중` (wartend) → `호출` (aufgerufen) → `완료` (abgeschlossen). Eine abgeschlossene Aufnahme kann mit dieser Demo-Aktion nicht wieder geöffnet werden
- **Synthetische Aufnahme hinzufügen** — fügt der Warteschlange einen synthetischen Patienten mit einem `DEMO-P-`-Code hinzu
- **Termine · Behandlungsraumplan** — schreibgeschützte Zeitleiste. Zeigt Ankunfts- und Reservierungsstatus sowie die Raumzuweisung. Erstellt keine echten Termine
- **Beispielakte** — öffnet aus der Besuchsliste ein schreibgeschütztes Detailpanel einer Beispielakte. Keine personenbezogenen Daten, Diagnosen, Verordnungen oder echten Behandlungsunterlagen
- **Operative Checkliste** — das Umschalten von vier synthetischen Betriebspunkten aktualisiert den Fortschritt
- **Geführte Demo in vier Schritten** — synthetische Aufnahme registrieren → in einen Behandlungsraum aufrufen → Beispielakte öffnen → als abgeschlossen markieren
- **Rollenwechsel (UI-Simulation)** — Administration, Ärztin oder Arzt, Aufnahmepersonal. Nur die sichtbaren Menüs ändern sich; dies ist keine Berechtigungsprüfung
- **Responsives Layout** — an die Bildschirmgröße angepasstes Layout, mobiles Menü und Detailpanel

| Rolle | Sichtbare Bildschirme |
| --- | --- |
| Administration | Dashboard, Aufnahme · Warten, Termine · Plan, klinische Arbeit, operative Prüfung |
| Ärztin oder Arzt | Dashboard, Termine · Plan, klinische Arbeit |
| Aufnahmepersonal | Dashboard, Aufnahme · Warten, Termine · Plan, operative Prüfung |

Jede Interaktion findet nur im Browserspeicher statt und wird beim Neuladen zurückgesetzt. Der Demo-Quellcode enthält keine Serveranfragen, Cookies oder lokalen Speicher, und die Tests zum öffentlichen Umfang blockieren `fetch`, `XMLHttpRequest`, `WebSocket`, externe URLs, `localStorage` und `sessionStorage`. Der Rollenwechsel ist eine **UI-Simulation, keine Implementierung einer Sicherheitsautorisierung**.

### Workflow

```mermaid
flowchart LR
    A[Synthetische Aufnahme registrieren] --> B[Wartend]
    B --> C[Aufgerufen]
    C --> D[Beispielakte prüfen]
    D --> E[Abgeschlossen]
```

```mermaid
flowchart TD
    A[Browser demo] --> B[UI views]
    B --> C[In-memory model]
    C --> D[Synthetic fixtures]
```

Die geführte Demo durchläuft den obigen Aufnahmeablauf nur im Browser. Das Strukturdiagramm unten beschreibt nur diese öffentliche Showcase; es ist keine Deployment-Topologie und kein privates Backend.

### Quickstart

Node.js 20 oder neuer. Es werden keine externen Pakete installiert.

```bash
npm run serve
```

Öffnen Sie `http://127.0.0.1:4173` im Browser. `tools/serve.mjs` stellt nur `demo/` bereit und bindet an `127.0.0.1:4173`. Um nur die Demo-Dateien zu prüfen, können Sie `demo/index.html` auch mit einem statischen Webserver bereitstellen.

```bash
npm test
```

`node --test tests/*.test.mjs` prüft synthetische Daten, Statusübergänge, Suche, rollenspezifische Menüs und die Grenzen des öffentlichen Umfangs. GitHub Actions `Verify public showcase` führt bei Pushes und Pull Requests `npm test` mit Node.js 22 aus.

### Tech Stack

| Bereich | Technologie |
| --- | --- |
| UI | HTML, CSS, vanilla JavaScript ES modules |
| Zustand | Synthetische Daten im Browserspeicher (`demo/model.mjs`, `demo/sample-data.mjs`) |
| Symbole | Im Repository enthaltene Lucide-SVG (`demo/icons.mjs`) |
| Lokaler Server | Node.js `http` (`tools/serve.mjs`), keine externen Pakete |
| Tests | In Node.js eingebauter Test-Runner |
| CI | GitHub Actions, Node.js 22 |
| Öffentliche Demo | [ideonq-clinic.vercel.app](https://ideonq-clinic.vercel.app) |

### Repository Structure

```text
.
├── .github/workflows/verify.yml   # npm test bei Push und Pull Request
├── demo/
│   ├── index.html                 # Dokumenthülle
│   ├── app.mjs                    # Darstellung und Interaktion
│   ├── model.mjs                  # Zustand im Speicher, Filter, Statusänderungen
│   ├── sample-data.mjs            # fiktive Testdaten
│   ├── icons.mjs                  # eigenständige Lucide-SVG-Symbole
│   └── styles.css                 # responsives Layout
├── docs/
│   ├── ARCHITECTURE.md
│   └── PUBLIC-SCOPE.md
├── tests/
│   ├── model.test.mjs
│   └── public-scope.test.mjs
├── tools/serve.mjs                # statischer Server für demo/ auf 127.0.0.1:4173
├── package.json
├── LICENSE
├── SECURITY.md
└── THIRD_PARTY.md
```

### Projektumfang

| Enthalten | Nicht enthalten |
| --- | --- |
| Eigenständige HTML/CSS/JavaScript-UI | Vollständiger Quellcode der ursprünglichen privaten Flutter-App |
| Synthetische Daten und lokale Interaktion | Implementierungen von Authentifizierung, Autorisierung und Verschlüsselung medizinischer Informationen |
| Bildschirmabläufe und technische Dokumentation | API-Server, PostgreSQL, Migrationen |
| Automatisierte Tests, statische Dateien | Sicherung und Wiederherstellung, Betriebsinfrastruktur, Geheimnisse |

Diese Demo ist eine **verkürzte Fassung zur Erläuterung des Arbeitsablaufs und der Oberfläche des Produkts**. Sie darf nicht zum Schreiben echter Behandlungsunterlagen, zur Verarbeitung personenbezogener Daten, zum Betrieb einer medizinischen Einrichtung, zum Nachweis eines Sicherheitsniveaus oder zum Deployment eines Produktivdienstes verwendet werden.

Die Grundsätze der Trennung von öffentlich und privat stehen unter [öffentlicher Umfang](docs/PUBLIC-SCOPE.md), die vereinfachte Struktur unter [Architektur](docs/ARCHITECTURE.md).
Lizenzhinweise zu den Symbolen stehen in [THIRD_PARTY.md](THIRD_PARTY.md). Hinweise zu Sicherheit und Datenschutz stehen in [SECURITY.md](SECURITY.md).

Führen Sie `npm run serve` aus, öffnen Sie `http://127.0.0.1:4173` und führen Sie `npm test` für die lokale Testsuite aus (Node.js 20+).

**Kein Medizinprodukt, kein elektronisches Patientendossier und keine produktionsreife Kliniklösung.** Nicht mit Patientendaten oder für klinische Entscheidungen verwenden.

### License

Der Code in **nur diesem Showcase-Repository** steht unter der [MIT License](LICENSE) zur Verfügung. Der Name IDEONQ und kennzeichnende Marken werden nicht als Markenrechte eingeräumt. Diese Lizenz gilt nicht für separate private IDEONQ-Repositories oder Code Dritter.
