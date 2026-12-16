# Stil: Design v6 – Liquid Glass med mönster från Instagram på iOS

Beslut 2026-12-16 (användaren: "Ersätt M3 helt, kör alla mönster"). Ersätter Material 3 (Design v5, 2026-12-12) i alla appar.
Spec och bakgrund: `SPEC-V6.md`. Referens i kod: de gemensamma filerna `glass.css` och `glass.js` från template (ersätter `polish.css`/`polish.js`),
laddas sist i alla appar. Ändra bara i `template/` och kopiera ut oförändrade.

## Princip
- **Innehållet först, glas bara på det som flyter ovanpå:** menyraden, toppraden när innehållet rullar under, sheets, toast och menyer. Aldrig glas på kort, listor eller innehåll.
- **Svartvitt med en accent:** neutrala iOS-ytor (vitt / svart), appens nyckelfärg (`--primary`) på vald flik, huvudknapp, länkar och det som betyder något. Grönt/rött för resultat.
- **Rent och minimalistiskt** (2026-12-12, gäller fortfarande): visa bara det som behövs.
- Inspirerat av Instagram betyder mönster, inte kopia: ingen logga, övertoning, ikon, typsnitt eller namn från Instagram.
- Kontrast: text minst 4,5:1 i ljust och mörkt läge, även på glas.

## Färger
- Neutrala ytor (glass.css): ljust `--surface` `#fff`, `--surface-container` `#f2f2f7`, `--surface-container-high` `#e5e5ea`; mörkt `#000` / `#1c1c1e` / `#2c2c2e`. Text `--on-surface` svart/vit, `--on-surface-variant` `#636366` / `#98989f`.
- Appens accent i `:root` överst i appens `styles.css` (`--primary`, `--on-primary`, `--primary-text` för text i appens färg).

| App | `--primary` |
|---|---|
| Power buddy | `#ffcc00` (text `--primary-text`, aldrig gult som text på ljust) |
| Football, not soccer | grön `#4c8c2b`-familjen |
| Fitness buddy | `#2f7d5b`-familjen |
| Task buddy | `#6750a4` |
| Budget buddy | `#2a6fb0`-familjen |
| Shopping buddy | `#f57c00` |

## Glas (material)
- `--g-fill` (menyrad), `--g-fill-strong` (sheets, toast, topprad), `--g-blur` (`blur(14px) saturate(180%)`), ljuskant `--g-hi`, glans `--g-gloss`, skugga `--g-shadow`.
- **Minska genomskinlighet** (`prefers-reduced-transparency`), **Öka kontrast** (`prefers-contrast: more`), webbläsare utan `backdrop-filter` och appens brytare **Genomskinligt glas** (`html[data-glass="off"]`, sparas i `<prefix>.glass`) → solida ytor.
- Ljusbrytning i kanten (Chrome-filter) används inte: Safari stöder det inte och CSP stoppar `data:`-bilder.

## Komponenter
- **Menyraden:** flytande glaskapsel 12 px från kanterna (som menyn 2026-11-17/21), ikon över etikett, vald flik i appens färg med en lins (`.g-lens`) som glider med fjäder. Krymper till bara ikoner när man rullar nedåt, växer vid skroll uppåt eller tryck. Storleken följer skrollet (2026-12-16): 90 px nedåt krymper den hela vägen, uppåt växer den lika mycket, nära toppen är den alltid hel; släppt mitt emellan glider den till närmaste läge. Etiketten tonas snabbare än kapseln krymper, ikonerna syns hela tiden och linsen följer fliken bild för bild.
- **Toppraden:** appens namn som ordmärke till vänster (24 px, fet), knappar till höger. Glas när innehållet rullar under. Versionen står som en liten etikett i toppraden (och i Inställningar).
- **Rubriker:** iOS-skalan – vyrubrik 34 px fet, sektionsrubrik 17 px halvfet, brödtext 17/15 px.
- **Kort:** ogenomskinliga, `--surface-container`, 16 px hörn, ingen skugga eller ram.
- **Knappar:** helt runda. Fylld (`--primary`) för huvudhandlingen, högst en per vy. Text i `--primary-text`. Röd (`--error`) för Ta bort/Radera.
- **Sheets:** alla `<dialog>` glider upp nerifrån med handtag och stängs genom att dra nedåt (skickar `cancel`). Knapparna som action sheet: bekräftelsen överst, **Avbryt sist** (HTML-ordningen Avbryt först är oförändrad, CSS vänder). `dialog.g-center` undantas.
- **Toast:** glaskapsel överst under toppraden (ersätter snackbaren), Ångra som knapp i den.
- **Segment:** iOS-segment (vit platta på grå botten). **Brytare:** iOS-switch för `input[type=checkbox][role=switch]`. **Fält:** 12 px hörn, ingen understrykning. **Inställningar:** iOS inset grouped med vinkel till höger.
- **Ikoner:** egna linjeikoner i `glass.js` (24 × 24, 1,6 px, kontur – fylld på vald flik). Emojin ligger kvar som dold text. Ny flik: `data-icon="namn"` eller ny emoji i `MAP`.

## Mönster från Instagram (glass.css + appen)
- **Cirkelrad** (`.g-stories`): används inte (borttagen i alla appar 2026-12-16 på användarens begäran). Lägg inte till den igen utan att fråga.
- **Profilhuvud** (`.g-profile`) överst i Inställningar: appens ikon i en ring och tre tal.
- **Dra nedåt för att uppdatera:** bara appar som hämtar data (Power, Football), `html[data-ptr]` + händelsen `glass:refresh`.
- **Dubbeltryck** (`[data-dbl]` → hjärta + `glass:dbltap`), **skelett** (`.g-skel`), **tomt läge** (`.g-empty`), **flikrad med understrykning** (`.g-subtabs`).

## Övrigt (oförändrat)
- Kantfärg (2026-12-03): aldrig en färgad kant bara på en sida; går runtom eller inte alls.
- Ingen markering (2026-11-29): text som inte är klickbar eller skrivbar går inte att markera.
- Fokus: 3 px ram, 2 px avstånd. Tryckytor minst 44 × 44 px.
- Rörelse: fjädrar (`--g-spring`), tryck ger efter (skala .96). Allt rörligt stängs av vid "minska rörelse" och under automatiska tester (`navigator.webdriver`, `self.M3_FORCE = true` slår på).
- Rendering bara med `textContent`/`el()`/SVG; inga `style`-attribut i HTML (glass.js sätter bara `style`-egenskaper för rörelse).

## Resultatfärger (Football, not soccer)
- Matchkort: vinnarens halva grön, förlorarens röd, oavgjort neutral; kontrast ≥ 7:1. Live = röd etikett med minuten.

## Undantag
- Fitness buddy: temat Griffeltavla (`html[data-theme="chalk"]`) är medvetet inte v6 och får inget glas.
