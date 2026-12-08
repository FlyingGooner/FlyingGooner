# Överlämning – 2026-11-28

Till nästa session. Regler: `CLAUDE.md` och `STANDARD.md` här, och varje apps egen `CLAUDE.md`.

## Läge
| App | Repo | Gren | Version |
|---|---|---|---|
| Fitness buddy | `simple-nutrition` | master | 0.14.238 |
| Task buddy | `Stress-control` | main | 0.2.168 |
| Budget buddy | `budget-buddy` | main | 0.12.214 |
| Football, not soccer | `Football-not-soccer` | main | 0.16.118 |
| Shopping buddy | `Shopping-buddy` | main | 0.1.26 |
| Power buddy (ny) | `Power-buddy` | main | 0.1.46 |

Alla tester gröna 2026-11-28 (enhet, `*.node.mjs`, UI i Chromium).

## Köra testerna i en molnsession (ingen Edge, ingen PowerShell)
Verktygen ligger i repot `Template` (`../template/tools/`) (kopiera inte in dem i apparna):
- **UI:** `node ../template/tools/ui-run.js $PWD <app>.html` från appens mapp. Låser datum från `today.txt`, läser `ui-seed.json`, laddar `ui-before.js`, stoppar nätet.
- **Enhet, moduler** (Task, Budget, Shopping): `node tools/node-unit.mjs tools/tests/unit.test.js`.
- **Enhet, vanliga skript:** Football `node ../template/tools/unit-plain.mjs tools/tests/unit.test.js version.js store.js`; Fitness `node ../template/tools/unit-plain.mjs tools/tests/unit.test.js data/foods.js`.
- **Säkerhet:** `node ../template/tools/security.mjs` från appens mapp (fel = exit 1). Granskning av alla appar: agenten `sakerhet`.
- Skärmbilder: Playwright (`require('playwright')`), 400–412 px, ljust och mörkt. Titta på dem innan något kallas klart.

## Gjort i den här sessionen (kort)
- **Shopping buddy** byggd från noll (spec → 0.1.0 → 18 förbättringsrundor → 0.1.24): listor per butik/tillfälle, gångordning, katalog med ca 380 generiska varor, förslag, egna mallar (inga färdiga), Handla-läge, Historik med statistik, dela/QR, markera listor, krypterad backup. Färg klar orange `#f57c00`. GitHub Action för single-HTML avstängd (bot-commits); bygg om filen i varje commit.
- **Task buddy:** Kalender-flik (månad, prickar, kommande ärenden, svep, + Nytt ärende på vald dag, filter), läsläge för ärenden, färgens betydelse i väljaren, ram runt om.
- **Fitness buddy:** viktprognos i Vecka/Månad (trend + veckodagsmönster, tak 1 %/v, "väntat vid start"), generiska livsmedelsnamn (inga märken), Ta bort vikt, Bakåt stänger dialoger.
- **Granskning av alla appar** med buggfixar (se respektive git-logg 2026-11-27/28).
- `STANDARD.md` och `CLAUDE.md` här är **rekonstruerade** ur apparna – originalen fanns bara på datorn. Ersätt om de finns kvar.

## Power buddy (2026-11-28)
- Elpris (kvartspris SE1–SE4) och "Planen": t.ex. "Disk fr. 22:45" = tidigaste start inom programmets startfönster vars snitt ligger högst 10 % (min 2 öre) över bästa. Frågar bara elområde (postnummer eller val) och debitering (kvart förval / timme / månadssnitt / fast). Idag = dashboard med alla zoner. Gul `#ffcc00`. Spec: `Power-buddy/docs/SPEC.md`.
- Priser hämtas av GitHub Action `prices.yml` (elprisetjustnu.se, ca 13:35/15:05/18:05) till `data/prices/SEx/ÅÅÅÅ-MM.json`; appen läser bara egen sida (`connect-src 'self'`, inget U-undantag). Provkörd 2026-11-28: OK. Default workflow-behörighet i repot = läs; filen anger själv `contents: write`. Källhänvisning till Elpriset just nu.se.
- Byggd i separat session (bara power-buddy som källa – fick inte skrivrätt till andra repon; flerrepo-steg görs därför från en session som startats med alla repon).

## Säkerhet (2026-11-28)
- `../template/tools/security.mjs` och agenten `.claude/agents/sakerhet.md`. Första granskningen: inga höga fynd.
- Kvar från granskningen: Budget buddy `rates.yml` `git pull --rebase -X theirs` kan skriva över samtidiga ändringar (Medel); `actions/checkout@v4` olåst i Task/Fitness/Budget/Football (Låg); Budget `update-rates.mjs` saknar storleksgräns/`redirect: 'error'` (Låg); flyinggooner.github.io skriv ut `connect-src 'none'` (Låg). Ej granskat fullt: Radera all data i Task/Fitness/Budget/Shopping, `validate()` i sin helhet, krypton i `backup.js`, git-historik.

## Session 2026-11-28 kväll (Power buddy 0.1.2 → 0.1.16)
- Idag: priset nu som egen ruta (ram runt, aldrig kantfärg), plan "Bäst att starta allt fr. 22:00" när en tid duger för alla (`planAll` i store.js), "Sätt timern på X h", % och ca kr mot att starta nu, rader "22:00–00:00". Kortet "Med appen senaste 12 månaderna" (bakåttest `backtest()`, planens tid mot att starta när fönstret öppnar). Ritas om exakt på kvartsslaget.
- Förval: Hushållsel (disk, tvätt, torktumlare, dusch; `note`) + Ladda bil; gamla oförändrade Disk+Tvätt slås ihop. Typisk effekt `KW_GUESS` när kW saknas (sägs i appen).
- Välkommen: inget förval för debitering (Månadssnitt först, vanligast).
- Vecka/Månad stramare, svep var som helst ovanför menyn; Månad har "Om du följt planen".
- Historik 2022-11 → idag inne för alla zoner. Backfill-fixar: "alla zoner identiska" bara senaste veckan; tidsbytesdagar tål källans time_end ±1 h; hela månader committas även om backfill stoppar.
- Alla appar: `install.js` visar "Öppna i Chrome/Safari" i Messenger m.fl. inbyggda webbläsare (osynkad data annars). Ej provat i riktig Messenger.
- Förslag ej gjort: Ladda bil 18–07 (natten billigast 02–04) – användaren avböjde för nu.

## Session 2026-11-28 sen kväll (Power buddy 0.1.16 → 0.1.46)
- Flikar: Dag, Månad, Zoner, Inst. (Vecka borttagen). Dag = en dag i taget, svep/‹ › bakåt i historiken och fram till imorgon, rubriken → idag. `touch-action: pan-y` på hela sidan (krävs för svep på riktig telefon).
- Dag överst: tidslinje Nu → 🌙 billig start (▼ %) → när priset vänder uppåt (▲ %), `cheapUntil()` = 10 % över nattens botten. Annan dag: börjar med dagens dyraste timme. Under: Pris per timme (staplar, höjd efter pris). Inga kronor, inga programrader vid gemensam tid, "spotpris" bytt mot "utan skatt och avgifter".
- Zoner: egen flik, bara SE1–SE4 (inga stadsnamn). Månad: "Om du följt planen" i %.
- Användaren vill ha få ord, pilar/färger/emojis, ram runt kort (aldrig kantfärg), öre/kWh.

## Session 2026-12-08 (50 förbättringar)
- Gemensamt i `template/`: `apps.js` (Alla mina appar), `boot-guard.js` med `data-prefix` i alla appar, `build-single.mjs` behåller data-attribut, `tools/i18n-check.mjs`, `tools/test-all.mjs` (`node template/tools/test-all.mjs --ui [app]` från mappen ovanför apparna). `ui-run.js` ger nu felkod vid fel (dolde fel förut).
- `single-html.yml` borttagen i alla appar; bygg HTML-filen själv. Budget `rates.yml`: låst checkout-version, ingen `-X theirs`.
- Fitness: feltolerant sök, senaste först, rätt → inköpslista. Task: 💤 orörda ärenden (14 d), veckovy, sök i Ärenden. Budget: kopiera avvikelser från förra månaden, kortet Jämfört (snitt, samma månad i fjol). Football: matchdetaljer, logocache (`fns-logos`), nästa match för favoritlaget, lägg i kalendern (.ics). Shopping: pris per vara och summa, skanna QR. Power: årsvy, kostnad med egen förbrukning (kWh).
- Ej gjort: fiber (saknas i data), fält/status/upprepning i Task (borttaget av användaren), textexport Budget (borttagen), slutspelsträd Football (ESPN nås inte härifrån), riktig telefon.
- Password buddy: spec borttagen.

## Öppet
- `presentation`/"Så ser de ut" på flyinggooner.github.io har bara skärmbilder av fyra appar; README där säger "One template, four apps". Lägg till Shopping buddy när den har skärmbilder och `docs/presentation.html`.
- Power buddy: inte provad fullt på riktig telefon (användaren testar löpande).
- Startsidans första bild säger "Fem appar" med fyra ikoner (Shopping och Power saknas).
