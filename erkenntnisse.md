# Erkenntnisse und Stolpersteine

Kurz, datiert, neueste oben. Format: **Thema** – was passiert ist → was wir seitdem tun. (Projekt)
Wird über `/logbuch` gepflegt. Ausführliches gehört in das passende Playbook.
Eingangskorb, keine Dauerablage: Bewährtes wandert ins Playbook. Zuletzt aufgeräumt am 03.12.2026 (Einträge „Marke“ → neues Playbook `marke-design.md`).

## 2026-12

- **CSS – Bild zu hoch trotz `aspect-ratio`:** `width`/`height` im `<img>` (gut gegen Springen beim Laden) überschreiben `aspect-ratio` im CSS → zusätzlich `height: auto` setzen. (justluxx-website, `design/prototyp/runde3/runde3.css`, 14.12.2026)
- **Unbelegte Zahl im Entwurf:** In einen Prototyp war „160 / 190 lm/W“ geraten, belegt war nur „bis 190 lm/W“ → Produktwerte in Prototypen vor jeder Review-Runde gegen das Faktenregister prüfen, Unklares als `[OFFEN: …]` stehen lassen. Review-Pakete (ZIP für GPT) sind nur Kopien → per `.gitignore` aus Git heraushalten. (justluxx-website, 14.12.2026)

## 2026-11

- **Vertrieb – Demo im Erstgespräch zweigeteilt zeigen:** Eine Ergebnisseite mit der KI-Auswertung direkt nach dem Absenden wirkte wie Technik und wäre im echten Einsatz falsch, weil der Absender sie sähe. → Erst „So sieht es Ihr Kunde“ (nur Danke-Seite), dann „und jetzt schauen wir zu Ihnen ins Büro“ (neue Zeile im Sheet, Antwortentwurf im Postfach). Der Interessent sieht sein eigenes System statt einer Technik-Seite. (Pilote, `docs/anleitung.md` Abschnitt 3, 26.11.2026)
