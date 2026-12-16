# Spec: Design v6 (Liquid Glass, inspirerad av Instagram på iOS) och 100 förbättringar

Status: **beslutat 2026-12-16** ("Ersätt M3 helt, kör alla mönster, börja med Power buddy"). A–B finns i `STIL.md` och i `glass.css`/`glass.js`; övriga punkter är en arbetslista.

Gäller alla sex apparna: Power buddy, Football not soccer, Fitness buddy, Task buddy, Budget buddy, Shopping buddy. Gemensamt arbete görs i `template/` och kopieras ut.

---

## 0. Bakgrund och ramar

**Liquid Glass har provats förut.** Apple-stilen (HIG med Liquid Glass) infördes 2026-11-21 och togs bort dagen efter, 2026-11-22. Den ersattes av strikt M3, och senare Design v2, v4 och v5. Det står inte varför den togs bort. Specen gör därför två saker annorlunda:
1. Glas bara på det som flyter ovanpå innehållet: menyraden, toppraden, flytande knappar, sheets och menyer. **Aldrig på kort, listor eller innehåll** (Apples egen regel för Liquid Glass).
2. Ett lager i en fil (`template/glass.css`) i stället för ytterligare ett lager ovanpå de gamla. De gamla designlagren (v2–v5) tas bort, se C1.

**"Inspirerad av Instagram" betyder mönster, inte kopia.** Vi tar Instagrams sätt att bygga ett gränssnitt: innehållet först, svartvitt med en accentfärg, cirklar överst, raster, sheets, dubbeltryck och svep. Inget varumärke tas med: ingen logga, inte deras regnbågsövertoning, inga ikoner eller typsnitt från dem och inga namn som "Stories" eller "Reels". Varje app behåller sin nyckelfärg.

**Vad webben klarar (PWA på iPhone, Safari):**
| Liquid Glass-del | Webben | Hur |
|---|---|---|
| Suddig, genomskinlig yta | Ja | `backdrop-filter: blur() saturate()` (Safari, Chrome) |
| Ljuskant (spekulär kant) | Ja | inre `box-shadow`, gradient i `border-image` eller `::before` |
| Ljusbrytning (linseffekt) i kanten | Bara Chrome | SVG-filter `feDisplacementMap` i `backdrop-filter`; Safari visar vanligt glas |
| Glaset formar om sig (morph) | Delvis | View Transitions (Safari 18+), annars FLIP i `motion.js` |
| Följer telefonens lutning | Nej | Rörelsesensorer kräver tillstånd i Safari, inte värt det |
| SF Pro | Ja, på iPhone | `-apple-system`/`system-ui`; inget typsnitt laddas (CSP) |
| SF Symbols | Nej | Apples licens tillåter dem bara i appar för Apples plattformar. Vi ritar egna linjeikoner i samma stil |
| Haptik | Nej | Safari stöder inte `navigator.vibrate` |

**Säkerhet och integritet är oförändrade.** CSP, `connect-src` och regeln om inga externa typsnitt, bilder eller skript gäller fortfarande. Allt glas är CSS och inbyggd SVG.

---

## A. Designsystem: Liquid Glass (1–25)

1. **`template/glass.css` ersätter `polish.css`.** En gemensam fil laddas sist i alla appar. Den har tokens, material och komponenter.
2. **Materialtokens:** `--glass-regular` (blur 20 px, saturate 180 %, fyllnad 55 % ljust / 45 % mörkt), `--glass-clear` (blur 12 px, fyllnad 20 %, bara över bilder och grafer), `--glass-tint` (appens färg 12 %).
3. **Ljuskant:** 1 px inre kant som ljusnar uppåt (`inset 0 1px 0 rgb(255 255 255 / .5)`) och en svag yttre skugga. Det ger glaset tjocklek.
4. **Ljusbrytning i Chrome:** ett inbyggt SVG-filter (`#lg-refract`) på menyraden och på flytande knappar, bara när `CSS.supports('backdrop-filter','url(#x)')` stöds. Övriga webbläsare får vanligt glas.
5. **Flytande menyrad (tab bar):** en kapsel med 16 px luft till kanterna och ovanför säker yta, 64 px hög och helt rund. Den ersätter M3:s helbreddsrad med pill.
6. **Menyraden krymper vid skroll:** när man rullar nedåt blir den en mindre kapsel med bara ikonerna. Rullar man uppåt eller trycker på den växer den tillbaka (som iOS 26).
7. **Vald flik:** en glaslins (ljusare kapsel) bakom ikonen som glider mellan flikarna med fjäder. Ikonen fylls och etiketten blir fet.
8. **Toppraden (navigation bar):** genomskinlig ovanför innehållet. Stor rubrik (34 pt, fet) som krymper till en liten centrerad rubrik med glas bakom när man rullar.
9. **Knappar i toppraden:** runda glasknappar, 44 × 44, med bara en ikon. Grupper (t.ex. ‹ ›) delar en kapsel.
10. **Sheets ersätter dialoger:** de glider upp nerifrån med ett handtag (grabber), har 38 px hörn som telefonens och halv eller full höjd. De stängs genom att man drar ner, med fjäder.
11. **Bekräftelser (Radera …) blir action sheets:** knapparna står staplade med det farliga valet i rött och **Avbryt** separat längst ner. Det ersätter M3-regeln "Avbryt först, högerställt".
12. **Menyer (long press / ⋯):** en glasruta som växer ut från knappen och har ikon till höger på varje rad (iOS-kontextmeny).
13. **Snackbar → toast:** en glaskapsel överst under toppraden som försvinner efter 4 s. Ångra finns kvar som knapp i den.
14. **Segmentväljare:** iOS-segment med glidande glaslins i stället för M3-segment med ✓.
15. **Sökfält:** en kapsel i glas, 36 px hög, med förstoringsglas och rensaknapp. Det fäller in under toppraden när man drar nedåt (som Instagram och iOS).
16. **Brytare (switch):** iOS-stil 51 × 31 med grönt för på. Gäller alla `<input type="checkbox" role="switch">`.
17. **Listor:** iOS inset grouped (rundade grupper, 10 px hörn, avdelare med indrag från vänster), för Inställningar och långa listor.
18. **Kort:** fyllda och ogenomskinliga (inget glas på innehåll), 16 px hörn och ingen skugga. Tät rytm som i Instagrams flöde.
19. **Färger:** neutralt svart och vitt som grund (vit #fff ljust, svart #000 mörkt), som Instagram. Appens nyckelfärg är accent: vald flik, huvudknapp, länkar och data som betyder något. M3:s tonade ytor tas bort.
20. **Typografi:** iOS-skalan (Large Title 34, Title 1 28, Headline 17 semibold, Body 17, Callout 16, Subheadline 15, Footnote 13, Caption 12) med systemtypsnittet. Dynamic Type via `font: -apple-system-body` på iPhone.
21. **Ikoner:** en egen ikonuppsättning (linje 1,5 px, rundade ändar) som ersätter Material Symbols i `polish.js`. Kontur som standard och fylld när den är vald. Ritas inbyggt som SVG, som i dag.
22. **Rörelse:** fjädrar med iOS-värden (respons 0,35 s, dämpning 0,85) i `motion.js` och glaset "studsar" lätt vid tryck (skala 0,96). Allt stängs av vid "minska rörelse".
23. **Minska genomskinlighet:** respekterar `prefers-reduced-transparency` och `prefers-contrast: more` och har en egen brytare under Inställningar → Allmänt → Utseende. Glaset blir då en solid yta.
24. **Kontrast på glas:** text på glas är alltid minst 4,5:1 mot de mörkaste och ljusaste bakgrunder som kan ligga bakom. Fyllnaden ökas automatiskt (`@supports not (backdrop-filter: blur(1px))` → solid).
25. **Prestanda för glas:** högst 3 glasytor samtidigt på skärmen. Ingen `backdrop-filter` på element som animeras i storlek. `will-change` bara under animering. Mål: 60 bilder/s vid skroll på iPhone 12.

## B. Mönster från Instagram (26–40)

26. **Toppraden som Instagram:** appens namn som ordmärke till vänster (systemtypsnitt, fet, ingen bubbla) och 1–2 ikonknappar till höger (t.ex. Lägg till, Inställningar).
27. ~~**Cirkelrad överst ("höjdpunkter")**~~ – borttagen i alla appar 2026-12-16 på användarens begäran. Komponenten (`.g-stories`) finns kvar i glass.css men används inte.
28. **Rutnät som Instagrams profil:** 3 kolumner med kvadrater för översikter, t.ex. Fitness månad (dag = ruta färgad efter mål), Power månad och Budget år.
29. **Flöde av kort:** huvudvyn är ett lodrätt flöde av fullbreddskort med samma rytm (rubrikrad, innehåll, handlingsrad).
30. **Dubbeltryck:** gilla/favorit med ett hjärta som poppar (Football: följ lag, Fitness: spara rätt som favorit, Shopping: vara till favoriter).
31. **Långt tryck = förhandsvisning:** kortet lyfts i en glasruta med en meny under (peek and pop).
32. **Svep mellan flikar:** man sveper sidledes över innehållet, med följsam glidning (finns delvis, görs lika i alla appar).
33. **Dra nedåt för att uppdatera:** en egen indikator (snurra) för Football (matcher) och Power (priser). Övriga appar har inget att hämta och får inte funktionen.
34. **Skelett vid laddning:** grå former som pulserar i stället för text som "Laddar…" (Football, Power).
35. **Profilsida:** fliken Inställningar blir en "profil" med sammanfattning överst (siffror i tre kolumner, t.ex. dagar loggade / mål / serie i Fitness) och inställningarna under.
36. **Flikrad med understrykning inne i vyer:** t.ex. Football Matcher / Tabell och Fitness Dag / Vecka / Månad, som rutnät/reels/taggade hos Instagram.
37. **Tomma lägen:** en stor linjeikon i en cirkel, en rubrik, en mening och en knapp, som Instagrams "Inga inlägg än".
38. **Mörkt läge som Instagram:** helt svart bakgrund (#000) med kort i #121212 och avdelare i #262626, vilket är bra för OLED.
39. **Bildväxling med prickar:** för kort med flera sidor (Power idag/imorgon, Football matchdetaljer) med prickar under.
40. **Aktivitetsvy:** samlade händelser ("Idag", "Den här veckan") som Instagrams notiser, för Task (förfallna), Budget (avvikelser) och Football (resultat för följda lag).

## C. Kod: struktur och gemensamma filer (41–60)

41. **C1: Rensa designlagren.** Varje `styles.css` har M3-lager, "strikt"-lager och tokens ovanpå varandra med 145–293 `!important` per app (Football 293). Ta bort allt som v6 ersätter. Målet är under 20 `!important` per app.
42. **Gemensam `base.css` i template** för det som i dag är kopierat in i varje `styles.css`: dialog, snackbar, kortet Data, Inställningar, Hjälp, lösenordsruta och "inget bredare än skärmen". Appens `styles.css` behåller bara sitt eget.
43. **CSS Cascade Layers:** `@layer base, glass, app;` så att ordningen styrs utan `!important`.
44. **Gemensam `ui-core.js`** (ES-modul + vanlig variant via build) med `el()`, `svg()`, sheet, toast, Ångra, bekräftelse och tomt läge. I dag finns sex varianter av samma hjälpare.
45. **Gemensam `nav.js`:** fyra appar har egna kopior av samma lagerlogik (`topLayer`, `closeTop`). Flytta kärnan till template och låt appen bara ange `ORDER`.
46. **Gemensam `data-card.js`:** kortet Data (backup, påminnelse, import med Ångra, Radera) är nästan likadant i alla appar. Gör en modul som tar `validate`, `pack` och `unpack`.
47. **Gemensam `settings-shell.js`:** Allmänt (språk, utseende, Alla mina appar, version, Ladda ner HTML) ritas likadant överallt.
48. **`sw.js` från en mall:** sex nästan lika filer skiljer sig bara i prefix och `ASSETS`. Gör template-filen styrd av `self.SW_CONFIG` (prefix, assets, nätet-först-mönster för Power och Football).
49. **Generera `ASSETS` och `modulepreload`** med ett verktyg (`tools/assets.mjs`) i stället för att skriva dem för hand. Testet varnar om en fil saknas.
50. **Football och Budget till ES-moduler** som de andra fyra. Då försvinner det globala scopet och skriptordningen i `index.html` slutar vara känslig.
51. **Ett mönster för `render()`:** alla appar ritar om hela vyn (`replaceChildren`) vid varje tryck. Behåll det, men lägg till `renderPart(id)` för de vanligaste små ändringarna (bocka i, ändra antal) så att skroll och fokus inte hoppar.
52. **Händelser via `data-act` överallt:** samma klickhanterare-mönster i alla appar (Power och Shopping har det, Football har en blandning).
53. **Typkontroll utan byggsteg:** JSDoc-typer och `// @ts-check` i `store.js` och `nav.js`, kontrollerade med `tsc --noEmit` i testerna (bara som verktyg, inget beroende i appen).
54. **Enhetligt `CONFIG`:** samma nycklar för gemensamma saker (`prefix`, `color`, `repo`, `tabs`) så att template-filerna kan läsa dem i stället för att gissa från DOM:en.
55. **`polish.js` slutar leta efter emojier** i menyraden. Flikarna anger ikonnamnet direkt (`data-icon="bolt"`) och emojierna tas bort.
56. **Ta bort död kod** efter v2–v5: `.brand::before`, `.version`-bubblor, sken (`body::before`) och glasrester som v5 stängde av med `!important`.
57. **`docs/presentation-en.js`** (770–830 rader i varje repo, nästan lika) flyttas till `flyinggooner.github.io`. Den används inte av apparna.
58. **`i18n.js`:** översätt vid ritning (`t()` i `el()`) i stället för att en MutationObserver går igenom hela sidan efter varje `render()`. Behåll observern som reserv för fast HTML.
59. **Gemensamma tester av template-filerna** (`template/tools/tests/`) i stället för att varje app testar `backup.js` och `i18n.js` på egen hand.
60. **Lint utan beroenden:** ett eget litet skript som hittar `innerHTML`, `style=`-attribut, `console.log` och oanvända exporter (bygg ut `security.mjs`).

## D. Prestanda och effektivitet (61–80)

61. **Ikonerna:** `icon-512.png` är 260 kB och alla ikoner tillsammans 300–390 kB per app. Optimera PNG:erna (oxipng/zopfli, 256 färger). Målet är under 40 kB för alla ikoner.
62. **Single-HTML-filen** är 460 kB–1 MB. Bädda in ikonerna optimerade (D61) och minifiera CSS och JS i `build-single.mjs` (enkel, säker minifiering: kommentarer och blanksteg). Målet är 40 % mindre.
63. **Fitness `data/foods.js` (1 558 rader):** packa som kolumner (arrayer per fält) i stället för objekt per livsmedel. Det ger ungefär hälften så stor fil och snabbare tolkning.
64. **Lat inläsning av vyer:** `import()` av vyer som inte är startvyn (Inställningar, Hjälp, Data, Historik). `modulepreload` behålls bara för startvyn.
65. **Hjälpen (manualen) inbakad i `index.html`:** ladda den först när Hjälp öppnas (`<template>` finns redan, men den tolkas ändå).
66. **`render()` utan onödig omritning:** jämför en enkel nyckel (vy + data-version) och hoppa över omritningen om inget ändrats, t.ex. efter `visibilitychange`.
67. **Power `setInterval(60 s)` och Football `setInterval(30 s)`:** pausa när appen är dold (`document.hidden`) och synka till hel minut/kvart i stället för fast intervall.
68. **Football: inga omritningar av hela vyn under live.** Uppdatera bara resultat och minut i de berörda korten.
69. **Football: cacha ESPN-svar** i minnet med ETag/Last-Modified om API:et stöder det, och avbryt gamla anrop vid byte av liga (`AbortController`).
70. **Power: prisfilen för månaden** hämtas en gång per dag (cache-tid i service workern) i stället för varje gång appen visas.
71. **`localStorage` skrivs samlat:** en skrivning per händelse (debounce 300 ms + `pagehide`) i stället för flera `setItem` direkt efter varandra.
72. **`content-visibility: auto`** på långa listor (Fitness historik, Shopping katalog, Task arkiv) så att det som inte syns inte ritas.
73. **Sök i Fitness och Shopping:** ett förberäknat index (normaliserade namn utan å/ä/ö) en gång vid start i stället för vid varje tangenttryck.
74. **Grafer (Power, Fitness, Budget):** rita SVG en gång och uppdatera bara attribut vid byte. Inga nya noder per stapel vid varje `render()`.
75. **`motion.js`:** stäng av FLIP-mätningar för listor med fler än 50 rader (mätningen kostar mer än den ger).
76. **Glas och skroll:** menyraden och toppraden får egna lager (`transform: translateZ(0)` / `isolation`) så att skroll inte målar om dem.
77. **Teckensnittsfria siffror:** `font-variant-numeric: tabular-nums` bara på tal, inte på hela `body` som i dag (lättare textlayout).
78. **Service worker:** `navigationPreload` och svar från cachen direkt med uppdatering i bakgrunden (stale-while-revalidate) för `index.html`.
79. **Startskydd och första målning:** mät tiden till första ritningen i testerna (`performance.mark`). Målet är under 300 ms på en mellannivåtelefon (CPU-strypning 4× i Playwright).
80. **Prestandabudget i testerna:** `test-all.mjs` larmar om single-HTML växer mer än 5 % eller om första ritningen blir långsammare.

## E. Tester och verktyg (81–90)

81. **Skärmbildstester (visuell regression):** Playwright tar bilder av varje vy i ljust och mörkt läge, 390 px, och jämför mot sparade bilder. Det behövs inför en så stor designändring.
82. **Testa glaset utan glas:** kör UI-testerna även med `prefers-reduced-transparency` och `prefers-contrast: more`.
83. **Kontrasttest:** räkna kontrasten för alla textfärger mot de ytor de kan ligga på (ljust, mörkt, glas över vitt och svart) och fäll testet under 4,5:1.
84. **Tillgänglighetstest:** axe-core körs lokalt i Playwright (bara i testerna, inte i appen) och fäller vid nya fel.
85. **Webkit i testerna:** kör UI-testerna i Playwright WebKit (närmast Safari på iPhone) och inte bara i Chromium.
86. **En kommando för allt:** `node template/tools/test-all.mjs` kör enhet, node:test, i18n, säkerhet, UI, skärmbilder och storlek, och skriver en tabell per app.
87. **`release.mjs` i Node:** ersätter `release.ps1` (PowerShell finns inte i molnet). Den höjer versionen, bygger single-HTML och kör testerna i ett steg.
88. **Kopiera template-filer med ett verktyg:** `template/tools/sync.mjs` kopierar gemensamma filer till alla appar och kontrollerar att de är oförändrade.
89. **Testdata per app** (`ui-seed.json`) med realistiska mängder (hundratals poster), så att prestandan testas på riktigt.
90. **Testa Bakåt i alla lager** automatiskt: varje sheet, meny och vy öppnas och stängs med Bakåt i UI-testet.

## F. Per app (91–100)

91. **Power buddy:** dygnsgrafen är huvudkortet i flödet. Toppraden visar elområdet som en glaskapsel och cirkelraden visar SE1–SE4 med pris just nu i ringen.
92. **Power buddy:** "Bäst att starta" som kortrad med programmets ikon, tid och sparad summa. Dubbeltryck på ett program startar en påminnelse i appen.
93. **Football:** följda lag i cirkelraden (klubbmärke i ringen, röd ring vid live). Matchkort i flödet med glasmärke för minut under live.
94. **Football:** tabellen som iOS inset grouped-lista med följt lag markerat och svep sidledes mellan ligor.
95. **Fitness buddy:** dagens ring (kalorier/protein) högst upp som en profilbild med ring. Måltiderna är kort i flödet, och man lägger till med en flytande glasknapp.
96. **Fitness buddy:** månadsvyn som rutnät med 3 eller 7 kolumner (Instagram-profil). Temat Griffeltavla behålls som undantag och får inget glas.
97. **Task buddy:** ärenden som flöde med dubbeltryck för Klar och svep vänster för Ta bort (iOS-svep). Kalendern visas som sheet.
98. **Budget buddy:** månadens saldo stort i toppen (Large Title) och poster i grupperade listor. Avvikelser visas i aktivitetsvyn (B40).
99. **Shopping buddy:** butikerna i cirkelraden. Handla-läget visas i helskärm med stora rader och ett tryck för att bocka av, och glasraden nertill visar kvar/klart.
100. **Alla mina appar:** en rad med appikonerna i cirklar (som Instagrams kontobyte), högst upp i Inställningar i alla appar.

---

## Ordning (förslag)

| Steg | Innehåll | Varför först |
|---|---|---|
| 1 | E81, E85, E87, E88 | Skärmbilder, WebKit och verktyg behövs för att se vad som ändras |
| 2 | C41–C43, C56 | Städa CSS:en innan nytt lager läggs på (annars samma problem som v2–v5) |
| 3 | A1–A25 i template, prov i **Power buddy** | En app först, du testar på telefonen |
| 4 | Resten av A och B i Football och Fitness | De appar du använder mest |
| 5 | A och B i Task, Budget och Shopping | Samma lager, kopieras ut |
| 6 | C44–C60, D, övriga E | Kodförbättringar, en app i taget, utan synlig ändring |
| 7 | F | Finslipning per app |

Varje steg ger en ny version per app och en ärlig rapport om vad som är testat (Playwright, WebKit, 390 px, ljust och mörkt) och vad som inte är det (riktig iPhone).

## Öppna frågor

1. **Ska v6 ersätta Material 3 helt i `STIL.md`?** Det betyder ett nytt utseende på Android också (glaset fungerar där, men det ser ut som iOS).
2. **Varför togs Liquid Glass bort 2026-11-22?** Om det var prestanda, läsbarhet eller utseende påverkar det A2–A4 och A25.
3. **Hur långt mot Instagram?** Mönstren i B (cirkelrad, rutnät, dubbeltryck och flöde) förändrar hur apparna fungerar, inte bara hur de ser ut. Välj alla, några eller bara utseendet (A).
4. **Fitness buddys tema Griffeltavla:** ska det vara kvar som undantag?

---

## Läge 2026-12-16 (efter andra omgången)

Alla sex apparna har v6 (glass.css/glass.js från template). Cirkelraden (27) är borttagen i alla appar på användarens begäran. Alla tester gröna: enhet, node:test, i18n, säkerhet, lint, ASSETS, storlek, UI, UI utan glas, kontrast och första ritningen (`node template/tools/test-all.mjs --ui --perf`).

**Gjort**
- A: 1–3, 5–8, 10, 11, 13–19, 21–24. Delvis: 9, 20 (iOS-skalan finns, ingen Dynamic Type), 25 (inte mätt på riktig iPhone).
  - 8: liten rubrik i toppraden när vyns stora rubrik rullat under (centrerad, eller till vänster om något i toppraden är i vägen).
  - 15: förstoringsglas i sökfälten.
  - 24: kontrasttest (E83) och rättade färger i Power, Football och Task.
- B: 26, 33 (Power, Football), 34 (Football: skelett i stället för "Laddar…"), 35 (Power, Fitness), 37 (Football Följer, Task Ärenden), 38.
- C: 41 delvis (M3-lagren borttagna; Football har kvar 151 `!important`, lint varnar), 49 (`assets.mjs` kontrollerar ASSETS), 55 delvis, 56 (död kod borttagen: oanvända exporter, `#team-empty`), 59 delvis (gemensamma verktyg testas via test-all), 60 (`lint.mjs`).
- D: 61, 62 (minifiering i build-single och WebP-bilder i Hjälp: single-HTML 16–33 % mindre, t.ex. Task 691 → 508 kB, Football 751 → 547 kB), 66 (Task, Fitness, Shopping ritar inte om när appen visas igen om inget ändrats), 67 delvis, 75 (FLIP mäts inte för listor över 50 rader), 79 (`perf.js`: första ritningen 132–168 ms med 4× strypt CPU), 80 (budget i `template/tools/budget.json`).
- E: 81 (`visual.js --shots`, bilderna i `tools/tests/.shots/`, inte i git), 82 (UI-testerna även med hög kontrast och minskad genomskinlighet), 83 (`visual.js --contrast`), 86 (test-all med tabell), 87 (`release.mjs`), 88 (`sync.mjs`, kontrolleras i test-all).
- F: 91 delvis, 93, 95 delvis.

**Görs inte (med skäl)**
- A4 ljusbrytning: SVG-filter i `backdrop-filter` fungerar inte i Safari, och CSP stoppar `data:`-filter.
- A12 och B31 kontextmenyer/långt tryck: varje meny blir ett lager som måste in i appens Bakåt-logik (`nav.js`). Görs per app när en meny behövs.
- B27, B30 och F97–F100: cirkelraden borttagen på begäran; dubbeltryck och appcirklar hörde till samma mönster.
- B28, B32, B36, B39, B40, F92, F94, F96: nya funktioner, var och en sin egen ändring. Tas när de efterfrågas.
- C42–C48, C51–C54, C58: stora omskrivningar av fungerande kod (gemensam base.css, ui-core, sw-mall, lager, typkontroll). Risken är större än vinsten nu; `nav.js` är 15–54 rader och olika i varje app.
- C43 Cascade Layers: ändrar specificiteten för all befintlig CSS i alla appar.
- C50 Football och Budget till ES-moduler: hela appen skrivs om; skriptordningen kontrolleras redan av testerna.
- C57 presentation-filerna: varje app länkar till sin egen `docs/presentation.html` (README, standard.html); en flytt bryter publicerade länkar.
- D63 Fitness `foods.js` som kolumner: filen byggs av `tools/data.ps1` (PowerShell), som inte finns i molnet.
- D64 lat inläsning av vyer: single-HTML paketerar alla moduler, och startvyn ritas redan på 132–168 ms.
- D65, D68–D74, D76–D78: liten eller ingen mätbar vinst i nuvarande appar (listorna har redan "Visa fler", siffror behöver tabular-nums i tabellerna, service workern är redan cache först med versionerad cache).
- E84 axe-core och E85 WebKit: kräver beroende respektive webbläsare som inte finns här (bara Chromium).
- E89 och E90: större testdata och Bakåt i alla lager – nästa steg för testerna.

**Verktyg (template/tools)**
- `node template/tools/test-all.mjs [--ui] [--shots] [--perf] [--update-budget] [app]` – allt i alla appar, tabell sist.
- `node ../template/tools/release.mjs [--no-bump] [--no-ui]` i en app – höjer versionen, bygger single-HTML och Hjälp, kör testerna.
- `node template/tools/sync.mjs [--check]` – kopierar gemensamma filer (listan i `apps.mjs`) till alla appar.
