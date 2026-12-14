# Playbook: Marke & Design (Markenkonzept, Logo, Fahrzeugbeschriftung, Druckdaten)

Stand: 13.12.2026 · Quelle: `Gastromatec` (Markenkonzept für einen Gastronomie-Technik-Betrieb: 3 Stilrichtungen, Markenhandbuch, SVG-Druckdaten; Beispiel `brand/stilrichtungen.html`, `brand/markenhandbuch.html`, `tools/build-assets.js`, `tools/render-png.js`, `docs/bildauftraege-ki.md`).
Kundenmarke ≠ EXION-Marke: in Kundenprojekten nie EXION-Orange, EXION-Navy oder Montserrat verwenden.

## EXION-Marke (Farben)

- Schwarz/Dunkelgrau auf Weiß, Schrift Montserrat (lokal eingebunden).
- **Navy `#14213D`** ist feste Markenfarbe (steckt in der Netzwerk-Grafik). (Project Studio, CI-1, 13.12.2026)
- **Orange `#C14705`** nur als dünne Linie, Rahmen, Markierung – nie Fläche oder Text. Ausnahme: Füllung des Fortschrittsbalkens im Project Studio (E4).
- **Farben je Anforderungsart, nur im Project Studio** (CI-2): Ziel `#1D6A86`, Muss `#14213D`, Soll `#4C6A9A`, Kann `#6E7A8C`, Tabu `#9B3440`, Vorbild `#8E6E1E`. Nur für Streifen und Zeichen, **nie als Schriftfarbe** (Kann und Vorbild erreichen als Text keine 4,5:1). Immer zusätzlich Zeichen und Text, nie Farbe allein. Kontrast nach WCAG AA prüfen (`exion-project-studio\werkzeuge\kontrast.mjs`). (13.12.2026)

## Vorgehen

- **Markenkonzept in zwei Schritten:** Zuerst eine Tabelle „Was der Kunde braucht → wie die Marke es belegt“ aufstellen (z. B. Notdienst → Notdienst-Leiste auf jeder Seite, Nummer groß auf dem Auto). Beim alten Logo festhalten, woran man es wiedererkennt (Farben per Pixel messen, siehe `software-projekte.md`). Dann **3 klar verschiedene Stilrichtungen auf einer HTML-Seite** zeigen: je Logo-Entwurf, Farben, Schrift, Startseiten-Ausschnitt und Fahrzeug. Mischungen ausdrücklich anbieten. Erst nach der Auswahl das Markenhandbuch bauen, so geht keine Detailarbeit verloren. (Gastromatec, `brand/stilrichtungen.html`, `brand/markenhandbuch.html`, 03.12.2026)
- **Inhalt des Markenhandbuchs (bewährte Gliederung):** Markenkern (Claim, Leitsatz, Belege), Logo (Varianten, Schutzraum, Mindestgrößen, „So nicht“), Farben (HEX/RGB/CMYK/RAL als Richtwerte + Kontrasttabelle nach WCAG), Schrift (frei lizenziert, lokal eingebunden), Bildsprache (Fotoliste), Texte („Statt / Besser“), Homepage (Seitenstruktur, Startseiten-Aufbau), Fahrzeuge, Datenschutz & AI Act, Dateiübersicht. (Gastromatec, 03.12.2026)

## Druckdaten und Vorzeige-Bilder

- **Druckdaten ohne Grafikprogramm:** Logo und Fahrzeugbeschriftung als SVG per Node-Skript mit npm `opentype.js@1.3.4` erzeugen. Texte werden in Formen umgewandelt, damit Folierer und Druckerei keine Schrift brauchen. Freie Schriften (OFL) als TTF direkt aus dem GitHub-Repo `google/fonts` (`ofl/<schrift>/`) laden, OFL.txt beilegen. Farben und Texte stehen an einer Stelle, `npm run build` erzeugt alle Varianten neu (positiv, negativ, einfarbig, Zeichen, App-Symbol, Fahrzeugseiten). In SVG-Entwürfen im Browser gehen Texte per `foreignObject` schneller, aber nicht für Druckdaten. (Gastromatec, `tools/build-assets.js`, 03.12.2026)
- **Vorzeige-Bilder und KI-Beispielfotos:** siehe `dokumente-erzeugen.md` (Abschnitt Bilder) und `arbeitsumgebung.md` (lange Seiten prüfen, PNGs per Skript).

## Fahrzeugbeschriftung

- **Regeln:** Fahrzeugfarbe erfragen (silberne Transporter sind häufig) und den Kontrast darauf prüfen. Auf der Beifahrerseite liegt die Schiebetür, deshalb Logo und Nummer **komplett auf die Tür** setzen, keine Fuge durch Text. Am Heck die Nummer auf einem Türflügel, nicht über die Mittelfuge. Faustregel: 1 cm Buchstabenhöhe reicht für etwa 3 m Leseabstand, Telefonziffern mindestens 15 cm. Statt „44 Jahre“ das **Gründungsjahr** auf die Folie, das veraltet nicht. Die SVG-Ansichten sind Gestaltungsvorlagen, keine Maßpläne: Der Folierer braucht Modell und Radstand. (Gastromatec, `brand/markenhandbuch.html` Kap. 8, 03.12.2026)

## Recht

- Fotos und Namen von Mitarbeitenden nur mit schriftlicher Einwilligung; KI-Personen nie als Team ausgeben → `datenschutz-recht.md`.
- Neues Logo: Eintragung als Marke empfehlen (rein KI-erzeugte Logos sind urheberrechtlich meist nicht geschützt, siehe `datenschutz-recht.md`) → Fachanwalt für Markenrecht.
