# Bis Alles

Overzicht van alles wat Sjoerd gemaakt heeft: een lokaal dashboard op zijn Mac plus een dagelijkse
online statuscontrole. De README beschrijft alle velden en knoppen in detail; dit bestand is de
korte versie voor Claude.

## Werkafspraken

- **Praat Nederlands** met Sjoerd, ook als een overdracht of foutmelding Engels is. Commitberichten
  ook in het Nederlands, in de stijl van de bestaande log (`Dashboard: …`).
- Sjoerd is geen ontwikkelaar: leg uit wat er verandert en wat hij moet doen (dubbelklikken,
  herladen), niet hoe de code werkt.
- Commit en push pas als Sjoerd erom vraagt. Een push naar `main` start de online
  statuscontrole en is zichtbaar via de knop "Bijwerken" in het dashboard.
- Houd het bij standaard-Python 3.9 (de Python van macOS) en losse HTML/JS/CSS: geen packages,
  geen build-stap. Let op 3.9: geen `match`, geen `X | Y` in types, `fromisoformat` leest geen `Z`.

## Waar alles staat

- Repo: `~/Desktop/claude/Bis Alles/bis-alles` (let op: één map dieper dan je zou verwachten),
  GitHub `SjoerdjeBis/bis-alles`.
- Alle projecten die het dashboard toont, staan als mappen in `~/Desktop/claude`.

| Pad | Wat |
|---|---|
| `projects.json` | Online projecten (met repo of live URL). In git. |
| `lokaal/projecten-lokaal.json` | Lokale projecten en aanvullingen, categorievolgorde (`categorieen`) en `negeren`. **Niet in git** (`.gitignore`), staat alleen op de Mac. |
| `lokaal/dashboard.py` | Lokale server op http://localhost:8787, scant `~/Desktop/claude`. |
| `lokaal/index.html`, `lokaal.js`, `lokaal.css`, `style.css` | De dashboardpagina. |
| `lokaal/Bis Alles.command` | Dubbelklik om het dashboard te starten. |
| `scripts/check.mjs` | Online statuscontrole, schrijft `site/status.json`. |
| `.github/workflows/status.yml` | Draait de controle dagelijks en bij push naar `main`, publiceert `status.json` op Pages, opent/sluit het issue "⚠️ Statusalarm". |

## Belangrijk om te weten

- **Cloudsessies hebben `projecten-lokaal.json` niet.** Wijzigingen aan de lokale indeling
  (categorie, hoofdknop, naam van een lokaal project) kunnen alleen in een sessie op de Mac.
  Een cloudsessie die zo'n wijziging doet, moet een kant-en-klare JSON-snippet teruggeven.
- `projecten-lokaal.json` is één regel JSON. Pas het aan met een klein Python-script
  (`json.load` → wijzigen → `json.dump(..., ensure_ascii=False, separators=(",",":"))`)
  en controleer daarna met `python3 -m json.tool lokaal/projecten-lokaal.json`.
- De hoofdknop van een project zet je met `start` (en `startLabel`), een tweede knop met
  `start2`. Mogelijke waarden staan in de README onder "Hoofdactie".
- De pagina onthoudt filter en sortering in `localStorage` (`bis-lokaal-filter`,
  `bis-lokaal-sort`). Verdwijnt een categorie, dan zet de pagina het filter terug op "Alles".
- Toont het dashboard "Niets gevonden." of niets: controleer eerst
  `curl -s localhost:8787/api/projects | head -c 500`. Komen daar projecten uit, dan zit het
  probleem in de pagina (console, localStorage, zoekbalk, statusknoppen); anders in de JSON of
  de server.

## Testen

- Dashboard starten vanuit een sessie: `cd lokaal && python3 dashboard.py` (op de achtergrond),
  daarna `curl` op `/api/projects` of de pagina openen. Een gewijzigde JSON wordt bij elke
  aanvraag opnieuw gelezen; een gewijzigd `dashboard.py` vraagt een herstart.
- Statuscontrole lokaal: `node scripts/check.mjs`.
