# Stil: Material 3 (strikt)

Beslut 2026-11-23: alla appar följer Googles Material Design 3 (m3.material.io) så exakt som möjligt. Apple-stilen (HIG med Liquid Glass, 2026-11-21) togs bort 2026-11-22 och ersätts helt av detta. Referens i kod: lagret "Material 3 – strikt (2026-11-23)" sist i `styles.css` i varje app – samma lager i alla appar, ändra det likadant överallt.

## Princip
- Bara M3:s färgroller (`--primary`, `--on-primary`, `--primary-container`, `--secondary-container`, `--surface`, `--surface-container`, `--surface-container-high`, `--on-surface`, `--on-surface-variant`, `--outline`, `--outline-variant`, `--error` …). Inga egna färger för kontroller.
- Färg bara där den betyder något: appens färg på knappar, länkar och vald flik; grönt/rött för resultat. Allt annat är neutrala ytor.
- Inga avvikelser från M3-komponenterna (knappordning, knapptyper, navigeringsrad) utan uttryckligt beslut.
- Kontrast: text minst 4,5:1, resultatfärger och etiketter helst 7:1. Kontrollera ljust och mörkt läge.

## Färger
Varje app har ett M3-schema från en seed-färg (ljust och mörkt i `:root` / `prefers-color-scheme: dark`):

| App | Seed | `--primary` ljust | `--primary` mörkt |
|---|---|---|---|
| Task buddy | `#6750a4` | `#6750a4` | `#d0bcff` |
| Fitness buddy | `#2f7d5b` | `#1f6c4c` | `#8cd5b0` |
| Budget buddy | `#2a6fb0` | `#1f60a4` | `#a4c9ff` |
| Football, not soccer | `#4c8c2b` | `#3a6a1e` | `#a5d88a` |

Neutrala ytor (samma i alla appar, 2026-11-17): ljust `--surface` `#f1f1f4`, `--surface-container` `#ffffff`, `--surface-container-high` `#e8e8ed`; mörkt grått/svart, utan färgton.

## Typografi (M3 type scale)
- `--font: Roboto, "Roboto Flex", system-ui, -apple-system, "Segoe UI", sans-serif`.
- Dialogrubrik = Headline small (24/32, vikt 400). Knappar = Label large (14/20, vikt 500, spärrning 0,1 px). Flikar = Label medium (12/16, vikt 500). Brödtext i dialoger = Body medium (14/20) i `--on-surface-variant`.

## Former
- Skala: `--r-xs` 4, `--r-sm` 8, `--r-md` 12, `--r-lg` 20, `--r-xl` 28 (dialoger), `--r-full` 999 (knappar, chips, pill).
- Kort: fyllda kort (`--surface-container`) utan skugga.
- Kantfärg (2026-12-03): aldrig en färgad kant bara på en sida (t.ex. `border-left` som accent på kort eller rutor). Ska något ha en färgad kant går den alltid runtom (`border` eller `box-shadow: inset 0 0 0 …`). Avdelare mellan segment (`.seg + .seg`) räknas inte.

## Knappar (Common buttons)
- Helt rundade, ingen skugga i vila. Välj typ efter vikt:
  - **Fylld** (`--primary` / `--on-primary`): huvudhandlingen, högst en per vy eller dialog.
  - **Tonad** (`--secondary-container`) eller **outlined** (1 px `--outline`): mellanviktiga val.
  - **Text** (`--primary`, ingen ram, 12 px sidoluft): minst viktiga val, t.ex. Avbryt, Hoppa över. Röd text (`--error`) för Ta bort/Radera.
- Tryck/hover: state layer i `--primary` (8 % hover, 12 % tryck).

## Dialoger (Basic dialog)
- `--surface-container-high`, hörn 28 px, 24 px luft, bredd 280–560 px.
- Knapparna högerställda, 8 px mellanrum: **Avbryt först, bekräftelsen längst till höger** (t.ex. "Avbryt  Radera"). Ordningen gäller i HTML, inte via CSS.
- Bakom dialogen en scrim `rgb(0 0 0 / .32)`, ingen suddighet.

## Navigeringsrad (Navigation bar)
- Solid `--surface-container` i hela bredden, fast nertill, minst 80 px hög plus säker yta.
- Ikon över etikett; aktiv flik = pill 64 × 32 px i `--secondary-container` bakom ikonen, etiketten i `--on-surface`; övriga i `--on-surface-variant`.
- Inget glas, ingen skugga, ingen ram.

## Övrigt
- Fokus: 3 px ram i `--primary`, 2 px avstånd.
- Ingen markering (2026-11-29): text som inte är klickbar eller skrivbar ska inte gå att markera (långt tryck). Regeln `body { user-select: none }` med undantag för `input`, `textarea`, `select`, `[contenteditable]` och backupkoden (`.pwd-show`) ligger i M3-lagret i alla appar, före Fokus.
- Rörelse: M3 Expressive (fjäderrörelse på dialoger och tryckform på knappar) får finnas; stängs av vid `prefers-reduced-motion`.
- Ikoner: emojier eller egna SVG.
- Tryckytor minst 48 × 48 px.

## Resultatfärger (Football, not soccer)
- Matchkort: vinnarens halva grön, förlorarens röd (container-toner), oavgjort neutral; kontrast ≥ 7:1. Live = röd etikett med minuten.

## Undantag
- Fitness buddy: temat Griffeltavla (`html[data-theme="chalk"]`) är medvetet inte M3.

## Finputs (polish.css, 2026-12-11)
Gemensam fil från template, laddas sist i alla appar (efter `styles.css` och `motion.css`); ändra bara i `template/` och kopiera ut oförändrad.
- 16 px sidomarginal (även vid skärmens rundade hörn), tal i jämn bredd (`tabular-nums`), skarp kantutjämning.
- Vyrubrik = Headline small (24/32). Grupperna i Inställningar är fyllda kort (52 px höga, hörn `--r-lg`) med en tunn vinkel som vrids mjukt i stället för ▸.
- Tryck på rader och kort: de ger efter lite (`scale: .985`) och fjädrar tillbaka. Scrim bakom dialoger tonar in. Byte ljust/mörkt tonar.
- Allt rörligt stängs av vid "minska rörelse".

### Design v2 (2026-12-11, användarens beslut: "som en dyr designbyrå")
Medvetna avvikelser från strikt M3, alla i `polish.css`:
- **Ordmärke:** appens namn 21 px, vikt 700, tät spärrning, med en 12 px märkesruta i `--primary` (ljusring 18 %). Versionen är en diskret etikett med hårfin ram.
- **Bakgrundssken:** ett mjukt radiellt sken av `--primary` (16 %) högst upp, fast bakom innehållet.
- **Kort:** hörn 24 px och en hårfin kant (`outline` i `--outline-variant` 55 %), ingen skugga.
- **Vyrubrik:** 28/36, vikt 600, spärrning −0,025 em. Sektionsrubriker i versaler: vikt 600, spärrning 0,06 em.
- **Flytande huvudknapp** (Nytt ärende, Ny lista): färgad skugga (M3 FAB, elevation 3).
- **Navigeringsraden:** hårfin linje överst, vald etikett i vikt 700.

### Design v4 (2026-12-12, användarens beslut: "som ett miljardbolag")
Gemensamt i `template/`: `polish.css` (lagret "Design v4") och den nya `polish.js` (vanligt skript efter `motion.js`, i `ASSETS`).
- **Menyraden:** egna linjeikoner (SVG, 24 px, linje 1,75; vald flik 2,1 och fylld form för stjärna, blixt, hjärta) i stället för emojier. Emojin ligger kvar som dold text (textContent och tester oförändrade). Ny flik med ny emoji → lägg till den i `MAP`/`ICONS` i `polish.js`.
- **Glidande markering:** den valda flikens pill glider till nästa flik med fjäder och sträcks lite i farten; ikonen studsar in.
- **Bläddringspilar** ◀ ▶ ‹ › blir tunna vinklar (tecknet finns kvar som dold text).
- **Tryck:** knappar ger efter (0,94, breda 0,975) och fjädrar tillbaka.
- **Djup:** kort har en mjuk lagrad skugga (inre kort utan), dialoger en djup skugga.
- **Ljus:** två sken av `--primary` högst upp som andas långsamt (18 s); märkesrutan fjädrar in vid start.
- Kontroller i appens färg (`accent-color`), rubriker bryts jämnt (`text-wrap: balance`).
- Allt rörligt stängs av vid "minska rörelse" och under automatiska tester (`self.M3_FORCE = true` slår på).
