# Erkenntnisse und Stolpersteine

Kurz, datiert, neueste oben. Format: **Thema** – was passiert ist → was wir seitdem tun. (Projekt)
Wird über `/logbuch` gepflegt. Ausführliches gehört in das passende Playbook.
Eingangskorb, keine Dauerablage: Bewährtes wandert ins Playbook. Zuletzt aufgeräumt am 18.11.2026 (Einträge „Dokumente erzeugen“ und „White-Label“ → neues Playbook `dokumente-erzeugen.md`).

## 2026-12

- **Marke – Markenkonzept in zwei Schritten:** Zuerst eine Tabelle „Was der Kunde braucht → wie die Marke es belegt“ aufstellen (z. B. Notdienst → Notdienst-Leiste auf jeder Seite, Nummer groß auf dem Auto). Beim alten Logo festhalten, woran man es wiedererkennt (Farben per Pixel messen, siehe `software-projekte.md`). Dann **3 klar verschiedene Stilrichtungen auf einer HTML-Seite** zeigen: je Logo-Entwurf, Farben, Schrift, Startseiten-Ausschnitt und Fahrzeug. Mischungen ausdrücklich anbieten. Erst nach der Auswahl das Markenhandbuch bauen, so geht keine Detailarbeit verloren. (Gastromatec, `brand/stilrichtungen.html`, `brand/markenhandbuch.html`, 03.12.2026)
- **Marke – Druckdaten ohne Grafikprogramm:** Logo und Fahrzeugbeschriftung als SVG per Node-Skript mit npm `opentype.js@1.3.4` erzeugen. Texte werden in Formen umgewandelt, damit Folierer und Druckerei keine Schrift brauchen. Freie Schriften (OFL) als TTF direkt aus dem GitHub-Repo `google/fonts` (`ofl/<schrift>/`) laden, OFL.txt beilegen. Farben und Texte stehen an einer Stelle, `npm run build` erzeugt alle Varianten neu (positiv, negativ, einfarbig, Zeichen, App-Symbol, Fahrzeugseiten). In SVG-Entwürfen im Browser gehen Texte per `foreignObject` schneller, aber nicht für Druckdaten. (Gastromatec, `tools/build-assets.js`, 03.12.2026)
- **Marke – Fahrzeugbeschriftung:** Fahrzeugfarbe erfragen (silberne Transporter sind häufig) und den Kontrast darauf prüfen. Auf der Beifahrerseite liegt die Schiebetür, deshalb Logo und Nummer **komplett auf die Tür** setzen, keine Fuge durch Text. Am Heck die Nummer auf einem Türflügel, nicht über die Mittelfuge. Faustregel: 1 cm Buchstabenhöhe reicht für etwa 3 m Leseabstand, Telefonziffern mindestens 15 cm. Statt „44 Jahre“ das **Gründungsjahr** auf die Folie, das veraltet nicht. Die SVG-Ansichten sind Gestaltungsvorlagen, keine Maßpläne: Der Folierer braucht Modell und Radstand. (Gastromatec, `brand/markenhandbuch.html` Kap. 8, 03.12.2026)

## 2026-11

- **Vertrieb – Demo im Erstgespräch zweigeteilt zeigen:** Eine Ergebnisseite mit der KI-Auswertung direkt nach dem Absenden wirkte wie Technik und wäre im echten Einsatz falsch, weil der Absender sie sähe. → Erst „So sieht es Ihr Kunde“ (nur Danke-Seite), dann „und jetzt schauen wir zu Ihnen ins Büro“ (neue Zeile im Sheet, Antwortentwurf im Postfach). Der Interessent sieht sein eigenes System statt einer Technik-Seite. (Pilote, `docs/anleitung.md` Abschnitt 3, 26.11.2026)
