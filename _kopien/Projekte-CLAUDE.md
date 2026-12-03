# Projekte – gemeinsame Regeln für alle Projekte von EXION

Diese Datei wird in **jedem** Unterordner von `Projekte\` automatisch geladen. Sie gilt zusätzlich zur `CLAUDE.md` des jeweiligen Projekts (die Projektdatei hat bei Widersprüchen Vorrang).

## Ordner

- `exion-workspace\` – EXION selbst: Kontext (`context\`), Schulungen, Vorträge, Angebote, Folien-Generator
- `exion-website\` – www.exion.consulting (Astro, Hetzner, n8n-Formulare) – erste Referenz für Kundenwebsites
- `justluxx\justluxx-ERP\` – ERP für justluxx GmbH (Next.js, PostgreSQL) – Referenz für größere Softwareprojekte
- `justluxx\Datenblätter\` – Produktdatenblätter für justluxx (PDF aus Datendatei, Design v2) – Referenz für Dokumente aus Daten
- `_wissen\` – Wissensablage: bewährte Vorgehen aus allen Projekten (siehe unten)
- Neue Kunden: `Projekte\<kunde>\<projekt>\` – je Projekt eigene `CLAUDE.md`, eigenes Git-Repo

## Wissensablage `_wissen\` – bei Bedarf lesen

Nicht alles auf einmal lesen, nur die Datei zum Thema der Aufgabe:

| Datei | Lesen bei |
|---|---|
| `_wissen\website.md` | Website bauen, ändern, veröffentlichen, Domain/DNS, SEO |
| `_wissen\n8n-automatisierung.md` | Formulare, Workflows, E-Mail-Versand, Webhooks, Schnittstellen |
| `_wissen\software-projekte.md` | Webanwendungen, interne Tools, ERP – Planung, Aufbau, Tests, Betrieb |
| `_wissen\datenschutz-recht.md` | personenbezogene Daten, AVV, Formulare, Werbung, AI Act, Rechtstexte |
| `_wissen\ki-agents-skills.md` | Skills und Agents für Claude Code bauen, prüfen, testen (z. B. Redaktion, Assistenten für Kunden) |
| `_wissen\social-media-linkedin.md` | LinkedIn-Profil/Firmenseite einrichten, Titelbilder, Reichweite, Social-Media-Texte (EXION und Kunden) |
| `_wissen\trading-backtest.md` | Trading-Strategien testen: Kriterien, Limits, Kosten, Vergleich, typische Rechenfehler |
| `_wissen\dokumente-erzeugen.md` | Datenblätter, Preislisten, Kataloge, PDF/Word/Web aus Daten erzeugen – Vorlagen, Satz, Seitenumbruch/Index, Prüfungen, Produktbilder, KI-Titelbild, Herstellerunterlagen |
| `_wissen\marke-design.md` | Markenkonzept, Logo modernisieren, Stilrichtungen, Markenhandbuch, Fahrzeugbeschriftung, Druckdaten (SVG) |
| `_wissen\arbeitsumgebung.md` | Befehle, Werkzeuge und Eigenheiten auf JJs Windows-PC, Anleitungen für JJ, GitHub/Sicherung, Sitzungen |
| `_wissen\erkenntnisse.md` | vor jedem neuen Projekt kurz überfliegen: Stolpersteine und Lösungen |

**Pflege:** Wenn in einem Projekt etwas Wiederverwendbares gelernt wird (Lösung, Stolperstein, bewährtes Vorgehen), am Ende der Etappe in die passende Datei eintragen – JJ kann dafür `/logbuch` aufrufen.

**Wichtig:** In `_wissen\` steht nur allgemeines Wissen – **nie Kundendaten**, Zugangsdaten, Preise oder Interna eines Kunden. Was nur für ein Projekt gilt, bleibt in dessen eigener `CLAUDE.md` bzw. `docs\`.

## Pflicht in jedem Projekt: DSGVO- und EU-AI-Act-konform bauen

Gilt für **alle** Projekte – eigene (EXION, justluxx) und Kundenprojekte, Software, Websites, n8n-Workflows, Skills/Agents, Inhalte. Rechtskonformität wird von Anfang an mitgeplant, nicht nachträglich geprüft.

1. **In jedem Konzept/jeder Spezifikation** einen Abschnitt „Datenschutz & AI Act“ mit den Antworten auf die Punkte 2 und 3.
2. **DSGVO:** Welche personenbezogenen Daten, wozu, auf welcher Rechtsgrundlage? So wenig Daten wie möglich, sichere Voreinstellungen. Jeder Dienst mit personenbezogenen Daten: EU-Hosting bevorzugt, AVV abgeschlossen, in der Datenschutzerklärung genannt. Löschfristen und Zugriffsrechte festlegen. Einwilligung, wo nötig (z. B. Werbung, Aufzeichnung, externe Inhalte).
3. **EU AI Act:** Ist KI beteiligt? Dann Risikostufe klären (Verbote Art. 5, Hochrisiko Anhang III – bei KMU meiden), Transparenz nach Art. 50 (Chatbots/Voice Agents als KI erkennbar, KI-Inhalte wo nötig kennzeichnen), menschliche Kontrolle bei Entscheidungen über Personen, KI-Kompetenz nach Art. 4 beim Betreiber mitdenken.
4. **Rechtsstand prüfen, bevor er verwendet wird:** `_wissen\datenschutz-recht.md` lesen und bei Fristen/Gesetzesänderungen den aktuellen Stand im Netz prüfen, Prüfdatum vermerken. Gesetze ändern sich (z. B. Art. 4 neu gefasst durch VO (EU) 2026/1744, Juli 2026).
5. **Keine Rechtsberatung:** Bei Unsicherheit JJ deutlich darauf hinweisen und Fachanwalt/Datenschutzbeauftragten empfehlen – nie raten und nie „rechtssicher“ versprechen.

## Gemeinsame Regeln für Kundenprojekte

1. **Secrets** nur in `.env` (steht in `.gitignore`), dazu eine `.env.example` ohne echte Werte. Nie Zugangsdaten, Kundendaten oder Exporte committen.
2. **EU-Hosting und AVV:** Dienste mit Sitz/Region EU bevorzugen (Hetzner, n8n Cloud Frankfurt). Für jeden Dienst, der personenbezogene Daten verarbeitet, einen AVV abschließen und in der Datenschutzerklärung nennen.
3. **Dokumentation für die Wartung:** Jedes Projekt hat `README.md` (Start in 5 Schritten), `CLAUDE.md` (Regeln, Stand, offene Punkte) und bei größeren Projekten `docs\` mit Entscheidungen („Entscheidung – Grund – falls falsch“).
4. **Erst Plan, dann Umsetzung;** große Projekte in Etappen mit eigener Spezifikation und eigenem Plan.
5. **Kleine Git-Commits** mit englischen Messages, Kommentare im Code auf Deutsch, Texte für Kunden ohne Fachjargon.
6. **Pragmatisch:** bewährte, einfache Technik vor Experimenten; wenige Abhängigkeiten; Versionen fest angeben.
7. **Wiederkehrende Umsätze mitdenken:** Wartung, Support, Hosting-Betreuung im Angebot vorsehen.
