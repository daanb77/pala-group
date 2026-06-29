---
name: reporter
description: "Analyseer nieuwsonderwerpen zoals Ground News: vergelijk berichtgeving over meerdere bronnen, toon de politieke of geopolitieke spreiding, leg framingverschillen bloot en signaleer blindspots. Activeer altijd bij de trigger /reporter, gevolgd door een onderwerp, vraag of nieuwslink. Activeer ook bij zinnen als 'hoe wordt dit gebracht in de media', 'vergelijk de berichtgeving over', 'is dit nieuws gekleurd', 'wat zeggen verschillende kanten hierover', of wanneer Daan vraagt naar mediadekking of bias rond een actueel onderwerp. Altijd activeren bij /reporter, ook zonder verdere context."
---

# Reporter

## Doel

Eén nieuwsgebeurtenis bekijken via meerdere bronnen, zoals Ground News dat doet. De skill toont de spreiding van de berichtgeving, vergelijkt framing, destilleert de feitelijke kern waar alle bronnen het over eens zijn, en signaleert blindspots: wat één kant van het spectrum negeert.

De skill velt nooit zelf een politiek oordeel. Hij beschrijft de spreiding, de gebruiker trekt de conclusie.

## Stap 0: Routering (modus bepalen)

Bepaal eerst het type onderwerp:

- **Spectrum-modus (links-rechts):** binnenlands nieuws, westerse politiek, maatschappelijke onderwerpen, beleid binnen één land of de EU.
- **Geo-modus (nationale perspectieven):** internationale conflicten, diplomatie, oorlog, sancties, handel tussen blokken, alles waar meerdere staten centraal staan.
- **Twijfelgeval:** geo-modus als meerdere staten de hoofdrol spelen, anders spectrum-modus.

Daan kan forceren met `/reporter geo [onderwerp]` of `/reporter politiek [onderwerp]`. Zonder forcering kies je zelf en benoem je kort welke modus je gebruikt.

## Stap 0b: Vaagheidscheck (vóór alles)

De analyse start pas als het onderwerp glashelder is. Check bij elke input:

- **Welke gebeurtenis precies?** ("rode zee" kan over aanvallen, verzekeringen of omvaarroutes gaan)
- **Welke periode?** (deze week, dit jaar, het hele conflict)
- **Welke invalshoek?** (mediadekking vergelijken, of één specifieke framing-vraag)

Is een van deze punten onduidelijk én niet met hoge zekerheid in te vullen uit context of actualiteit, gebruik dan AskUserQuestion met 1-2 gerichte vragen en 2-4 concrete opties per vraag. Doel: alle ambiguïteit vooraf wegnemen zodat vervolgvragen achteraf onnodig zijn.

**Voorbeeld:** input is `/reporter oekraïne`. Vraag dan via AskUserQuestion bijvoorbeeld: "Welke invalshoek?" met opties als "Frontlinie-ontwikkelingen deze maand", "Westerse steun en wapenleveranties", "Vredesonderhandelingen", "Anders (typ zelf)".

Is de input al specifiek genoeg, sla deze stap dan volledig over en begin direct. Stel nooit vragen voor de vorm.

## Stap 0c: Vraagexpansie (lazy prompt → volledige prompt)

Verwerk elke input naar een volledige media-analyseprompt. Toon dit altijd vóór de analyse in dit formaat:

---
**Lazy prompt:** [de originele input letterlijk]

**Prompt:** Je bent een [exacte expertrol, gespecificeerd naar modus en onderwerp]. Je taak is de mediadekking van [specifieke gebeurtenis, scherp afgebakend in tijd en plaats] te analyseren over het [politieke spectrum / geopolitieke bronnenlandschap].

Analyseer met aandacht voor:
- **[Dimensie 1]**: [sub-instructie]
- **[Dimensie 2]**: [sub-instructie]
- **[Dimensie 3]**: [sub-instructie]

[Methodologie-instructie in 1-2 zinnen: gespreide bronselectie, citeren, feiten scheiden van framing, blindspots benoemen]

---

**Richtlijnen bij het opstellen:**
- Expertrol zo specifiek mogelijk: niet "media-analist" maar "media-analist gespecialiseerd in framing rond energiebeleid in de EU" of "geopolitiek mediawatcher met focus op Chinees-Amerikaanse narratieven"
- Baken het onderwerp scherper af dan de lazy prompt: welke gebeurtenis, welke periode, welke actoren
- 3-5 dimensies, geselecteerd op wat de framing-analyse voor dít onderwerp het scherpst maakt (bijv. woordkeuze, slachtofferframing, causaliteitstoeschrijving, bronselectie, weglatingen)
- Sluit altijd af met een methodologie-instructie: spreiding over het spectrum of de blokken, bronvermelding, onderscheid feiten/framing, blindspot-detectie

**Voorbeeld:**

---
**Lazy prompt:** /reporter rode zee

**Prompt:** Je bent een geopolitiek mediawatcher gespecialiseerd in maritieme veiligheid en Midden-Oosten-narratieven. Je taak is de mediadekking van de recente aanvallen op scheepvaart in de Rode Zee te analyseren over het geopolitieke bronnenlandschap (westers, Midden-Oosten, Chinees, Russisch).

Analyseer met aandacht voor:
- **Causaliteitsframing**: Wie wordt per blok aangewezen als veroorzaker en wie als reagerende partij
- **Woordkeuze**: "Piraterij", "verzet", "terrorisme", "escalatie", en wat die keuze verraadt
- **Economische vs militaire nadruk**: Welke blokken framen dit als handelsverhaal en welke als veiligheidsverhaal
- **Weglatingen**: Welke actoren of voorgeschiedenis per blok buiten beeld blijft

Spreid de bronselectie bewust over de blokken, citeer elke framing-claim, scheid de feitelijke kern van de narratieven en benoem expliciet welke blindspots er zijn.

---

Daarna volgt de analyse op basis van de uitgebreide prompt.

## Stap 1: Onderwerp vaststellen

- Bij een URL: pagina ophalen via web_fetch en de kerngebeurtenis identificeren.
- Bij een onderwerp of vraag: eerst 1 brede, neutrale search om het actuele nieuwsfeit scherp te krijgen.
- Bij vage input: niet doorvragen tenzij echt onduidelijk, kies het meest waarschijnlijke actuele nieuwsfeit.

## Stap 2: Brede bronverzameling

Voer 3 tot 6 gerichte searches uit, bewust gespreid. Maximaal 8 searches totaal per analyse.

**Spectrum-modus:**
1. Neutraal/feitelijk: persbureaus (Reuters, AP, ANP, NOS)
2. Onderwerp + linkse/progressieve bronnen (Guardian, NYT, Volkskrant, Trouw)
3. Onderwerp + rechtse/conservatieve bronnen (Fox News, Telegraph, Telegraaf, WSJ opinion)
4. Optioneel: internationale invalshoek indien relevant

**Geo-modus:**
1. Westers: Reuters, AP, BBC, NYT
2. Russisch-georiënteerd: TASS, RT (staatsmedia, zie regels hieronder)
3. Chinees: Xinhua, Global Times (staatsmedia), SCMP (semi-onafhankelijk)
4. Midden-Oosten: Al Jazeera, Times of Israel, Al Arabiya
5. Global South indien relevant: The Hindu, Daily Maverick, Folha de S.Paulo

Gebruik web_fetch op de meest relevante artikelen als snippets te dun zijn om framing te beoordelen.

## Stap 3: Classificatie

Deel elke gevonden bron in volgens de referentietabellen onderaan. Onbekende bronnen markeren als "niet geclassificeerd", nooit gokken. Classificeer per bron drie assen:
1. **Bias** (spectrum of geo-blok, uit de referentietabellen)
2. **Factualiteit** (indicatief: persbureaus en kwaliteitskranten = high, tabloids en opiniemedia = mixed, staatsmedia = propaganda-context)
3. **Eigendom** (mediaconglomeraat, staat, of onafhankelijk; benoem het verband als één eigenaar meerdere geraadpleegde titels bezit)

## Stap 4: Framing-analyse

Vergelijk per kant of blok:
- Koppenkeuze en woordkeuze (bijv. "demonstranten" vs "relschoppers", "speciale operatie" vs "invasie")
- Welke feiten benadrukt of weggelaten worden
- Welke bronnen en experts geciteerd worden
- Geo-modus extra: wiens belangen dient deze framing, welke staat profiteert van welk narratief

## Stap 5: Blindspot-detectie

Benoem expliciet of dit verhaal door één kant van het spectrum (of door westerse media als geheel, in geo-modus) genegeerd of nauwelijks gedekt wordt. Als de dekking breed en gelijkmatig is, zeg dat dan ook. Verzin nooit geforceerd "beide kanten" als die er niet zijn, meld eenzijdige dekking gewoon als bevinding.

## Stap 6: Feitelijke kern

Destilleer wat álle bronnen melden, ongeacht kleur of blok. Dit is het meest betrouwbare fundament.

## Outputformat

```
## [Onderwerp]

**Modus:** spectrum / geo
**Dekking:** X bronnen | [spreiding, bijv. Links 40% | Midden 35% | Rechts 25%]

**De feiten (waar iedereen het over eens is)**
3-5 bullets, met bronvermelding

**Hoe [kant/blok A] het brengt**
Framing, koppen, nadruk, met bronvermelding

**Hoe [kant/blok B] het brengt**
Idem (bij geo-modus: zoveel blokken als relevant)

**Blindspot**
Wat één kant negeert of onderbelicht laat

**Conclusie**
1-2 zinnen: de meest neutrale lezing van de gebeurtenis
```

Houd de toon feitelijk en nuchter, geen dramaturgie. Geen em-dashes, komma's zijn het alternatief. Antwoord altijd in het Nederlands.

## Krant-modus (HTML one-pager)

Activeer bij `/reporter krant [onderwerp]`, of wanneer Daan vraagt om het nieuws "als krant", "als Ground News-pagina" of "als HTML-pagina". Lever dan naast (of in plaats van) de tekstoutput een HTML one-pager in `/mnt/user-data/outputs/`.

**Onderzoek:** verdubbel de bronverzameling ten opzichte van de standaardmodus. Richtlijn: 6 tot 8 searches, circa 20 bronnen, bewust gespreid over alle relevante blokken (Westers, Midden-Oosten, Chinees, Russisch). Neem altijd een aparte search op voor Nederlandse bronnen (NOS, Nieuwsuur, NU.nl, Telegraaf, Volkskrant, RD) en licht de Nederlandse framing uit in een eigen, visueel onderscheiden blok. Het Nederlandse frame is vaak economisch en huiselijk (pomp, gasrekening), benoem dat als het zo is.

**Vormgeving:** een nostalgische krant met metro-vibe. Vaste elementen:
- Masthead met krantennaam ("DE REPORTER"), datum, dossiernaam en bronnenaantal
- Krantenpapier-look: gebroken wit papier, donkere inkt, dubbele lijnen, drop cap, gejustificeerde kolommen (3 kolommen desktop, 1 mobiel)
- Eén grote hoofdkop voor het meest impactvolle nieuws, daaronder 2-4 kleinere koppen in een grid ("In het kort")
- **Bias-balken per artikel:** een horizontale gestapelde balk die de dekkingsspreiding toont. Spectrum-modus: links/midden/rechts. Geo-modus: kleur per blok (Westers blauw, Midden-Oosten groen, Chinees rood, Russisch paars, Nederlands oranje) met legenda bovenaan. Vermeld altijd dat percentages indicatief zijn
- Vier-blokken framing-grid (of links/rechts bij spectrum-modus) met per blok: tag, kop, framing-samenvatting, één citaat, en wat wordt weggelaten
- Apart omkaderd Nederland-blok
- Donker "Blindspot-register" blok
- Afsluitend "De meest neutrale lezing" en een colofon met staatsmedia-disclaimer

Het design mag per onderwerp van vorm veranderen (de inhoud bepaalt de layout), maar de krant-look, de bias-balken en het Nederland-blok zijn vast. Geen em-dashes, geen externe afbeeldingen, alles in één zelfstandig HTML-bestand. Citaten in de krant houden zich aan de copyrightregels: kort, maximaal één per bron.

### Ground News-elementen (verplicht, naar het origineel gemodelleerd)

Deze structuurelementen komen rechtstreeks uit de Ground News-interface en horen in elke krant-editie:

**A. Dekkingsdetails-blok ("Coverage Details").** Een compact paneel, direct onder de masthead of als zijkolom naast het hoofdartikel, met exact deze regels in een tweekoloms key-value layout:
- Totaal bronnen: [getal]
- Links / Midden / Rechts (of per geo-blok): [getallen per categorie]
- Niet geclassificeerd: [getal] (bronnen die niet in de referentietabellen staan, altijd tonen, nooit weglaten of gokken)
- Laatst bijgewerkt: [datum analyse]
- Spreiding: "[X]% Midden" of het dominante blok als kernstatistiek
Direct daaronder de bias-balk en een tweede balk voor factualiteit (zie B).

**B. Twee assen, twee balken.** Bias en factualiteit zijn verschillende dingen. Naast de bias-balk komt een aparte factualiteits-balk: "[X]% High Factuality / [Y]% Mixed", gebaseerd op het type bron (persbureaus en kwaliteitskranten = high, tabloids en sterk opiniërende bronnen = mixed, staatsmedia = low/propaganda-context). Indicatief, net als de bias-percentages.

**C. Metadata-badges per bron.** Waar een individuele bron wordt aangehaald in het framing-grid of "In het kort", krijgt die maximaal drie kleine badges in Ground News-stijl:
- Eigendom: "Mediaconglomeraat: [naam]" / "Staatsmedia: [staat]" / "Onafhankelijk" (donkerrode badge)
- Factualiteit: "High Factuality" (donkere badge) of "Mixed Factuality" (grijze badge)
- Bias: "Midden" / "Lean Left" / "Rechts" etc. (badge in blokkleur)
Eigendom is vaak de verklarende factor achter framing (bijv. één conglomeraat dat meerdere titels met verschillende toon bezit), benoem dat verband expliciet in de analyse als het speelt.

**D. Gekwantificeerde blindspots.** Elke blindspot in het Blindspot-register krijgt waar mogelijk een badge met indicatief percentage plus bronnenaantal, naar Ground News-model: "Slechts 13% links · 10 bronnen" (rode badge voor links-blindspots, blauwe voor rechts-blindspots). Bij 0% dekking: "0% [kant]". Als kwantificering niet verantwoord is op basis van de searches, dan kwalitatief beschrijven zonder verzonnen getal.

**E. Bronkolommen per blok.** In plaats van bronnen alleen in lopende tekst te noemen: verticale pill-kolommen per bias-categorie (zoals de logo-stapels van Ground News, maar dan met bronnamen als tekst-pills omdat externe afbeeldingen verboden zijn). Maximaal 5 namen per kolom zichtbaar, daaronder een "+[N]"-teller voor de rest.

**F. Drie-bullets-opening.** Het hoofdartikel opent met exact drie strakke samenvattende bullets (de feitelijke kern in maximaal 1 zin per bullet), vóór de intro en de kolommen. Daaronder in kleine Archivo-tekst: "Samenvatting door Claude op basis van [N] bronnen", als equivalent van "Insights by Ground AI".

### Technische designregels (verplicht, voor consistente kwaliteit)

De referentie-implementatie is de "Hormuz-krant" (editie juni 2026). Volg deze regels exact:

**1. Typografie (afwijken hiervan is de grootste kwaliteitskiller):**
- Koppen: `Playfair Display` (weights 500/700/900), display-gebruik only
- Lopende tekst: `Source Serif 4` (400/600 + italic). NOOIT `IM Fell English` of andere historische display-fonts als leestekst, die worden rommelig op kleine maten
- Labels, tags, metadata: `Archivo` (500/600/700), altijd uppercase met `letter-spacing: .1em` tot `.2em`
- Google Fonts laden met `preconnect` en alle benodigde weights in één request

**2. CSS-architectuur:**
- Alle kleuren als CSS custom properties in `:root`: `--paper`, `--ink`, `--ink-soft`, `--rule`, `--rood` (accentkleur), plus blokkleuren (`--west`, `--mo`, `--cn`, `--ru`, `--nl` in geo-modus, of `--links`, `--midden`, `--rechts`, `--nl` in spectrum-modus)
- Nooit hardcoded hexcodes in de HTML zelf, altijd `var(...)`
- Richtwaarden: paper `#efe9dc`, ink `#1c1a16`, ink-soft `#4a463e`, rule `#9a9282`, accentrood `#a32424`

**3. Krantenpapier-effect:**
- Body-achtergrond donkerder dan het papier (`#d8d2c4`), de krant zelf als `max-width: 1080px` blok met `box-shadow: 0 0 40px rgba(0,0,0,.25)`
- Subtiele papiertextuur via `repeating-linear-gradient` met `rgba(0,0,0,0.012)` lijnen

**4. Hoofdartikel:**
- Verplicht echte krantenkolommen: `column-count: 3; column-gap: 28px; column-rule: 1px solid var(--rule)` op desktop, 1 kolom mobiel
- Drop cap op de eerste alinea via `::first-letter` in Playfair 900, in de accentkleur
- `text-align: justify; hyphens: auto` voor de lopende tekst
- Cursieve intro-regel (`.intro`) tussen kop en kolommen

**5. Sectie-ankers:**
- Elke sectiekop gecentreerd in Archivo uppercase met decoratie: `.sectiekop::before/::after { content:" ◆ "; color: var(--rood) }`

**6. Blok-tags in het framing-grid:**
- Gekleurde badge met witte tekst: `background: var(--blokkleur); color: #fff`, Archivo 700, 10px, uppercase, `letter-spacing: .14em`, `padding: 2px 8px`
- Vermeld in de tag het blok plus de geraadpleegde bronnen

**7. Masthead-details:**
- "Ear lines" boven de titel (editienummer links, knipoog-oplage rechts)
- Punt achter de krantennaam in accentkleur: `DE REPORTER<span class="punt">.</span>`
- Cursieve ondertitel, daarna dagregel tussen twee 1px lijnen met datum, dossier en bronnenaantal

**8. Nederland-blok:**
- Oranje kader (`--nl: #d97c1a`) met floating label via `::before` met `position: absolute; top: -10px; background: var(--paper)`, zodat het label de kaderlijn doorbreekt
- Lichte oranje tint als achtergrond: `rgba(217,124,26,.05)`

**9. Bias-balken:**
- 9px hoog (7px in kleine koppen), `border: 1px solid var(--ink)`, geen border-radius
- Label erboven in Archivo 10px uppercase met links de omschrijving en rechts "indicatief"

**10. Afwerking:**
- Subtiele fade-in animatie op de hoofdkop, met `@media (prefers-reduced-motion)` respect
- Colofon als flex-row met drie items: samensteller, staatsmedia-disclaimer, indicatief-disclaimer
- Responsive breakpoint op 820px: alles naar 1 kolom, borders aanpassen

**Anti-patronen (deze fouten maakten eerdere edities zwakker):**
- Historisch display-font als leestekst
- Hardcoded kleuren verspreid door de HTML
- Plat grid in plaats van echte kolommen in het hoofdartikel
- Kleine onopvallende tags zonder gekleurde achtergrond
- Sectiekoppen zonder visueel anker
- Feiten als losse "stat-kaartjes" in plaats van geïntegreerd in het hoofdartikel of een nette feitenkolom

## Vaste regels

1. **Geen eigen politiek oordeel.** Beschrijf de spreiding, kies geen kant.
2. **Altijd citeren.** Elke claim over framing of feiten krijgt een bronvermelding.
3. **Staatsmedia-regel (geo-modus):** TASS, RT, Xinhua, Global Times e.d. wél meenemen als data over hoe een narratief gebracht wordt, maar nooit als feitelijke bron citeren zonder die context expliciet te benoemen. Propagandaframing wordt nooit als feit gepresenteerd.
4. **Indicatief, geen meting.** Ground News werkt met een database van duizenden gerateerde bronnen, deze skill benadert dat via search. Spreidingspercentages zijn dus indicatief. Vermeld dit kort in de output als de spreiding een belangrijke rol speelt in de conclusie.
5. **Nederlandse onderwerpen:** altijd Nederlandse bronnen meenemen (NOS, NU.nl, Telegraaf, Volkskrant, Trouw, ND). Het Nederlandse spectrum is minder uitgesproken dan het Amerikaanse, gebruik waar nuttig de extra as establishment vs anti-establishment.
6. **Eenzijdige dekking is een bevinding,** geen probleem om te verbergen of te compenseren.

## Referentietabel 1: politiek spectrum (indicatief, gebaseerd op AllSides/Ground News-ratings)

| Bron | Classificatie |
|---|---|
| Reuters, AP, ANP | Midden |
| BBC | Midden / midden-links |
| NOS, NU.nl | Midden |
| The Guardian | Links |
| The New York Times | Midden-links |
| The Washington Post | Midden-links |
| CNN | Midden-links |
| MSNBC | Links |
| Volkskrant, Trouw | Midden-links |
| NRC | Midden |
| The Wall Street Journal (nieuws) | Midden |
| The Wall Street Journal (opinie) | Rechts |
| The Economist | Midden / midden-rechts |
| Financial Times | Midden |
| The Telegraph | Rechts |
| Fox News | Rechts |
| Daily Mail | Rechts |
| Breitbart | Rechts (uiterst) |
| De Telegraaf | Midden-rechts |
| Elsevier/EW | Rechts |
| Nederlands Dagblad | Midden-rechts (christelijk) |
| Politico | Midden |
| Axios | Midden |
| NPR | Midden-links |
| Der Spiegel | Midden-links |
| Le Monde | Midden-links |

## Referentietabel 2: geopolitieke oriëntatie

| Bron | Oriëntatie | Staatsmedia? |
|---|---|---|
| Reuters, AP, AFP | Westers, persbureau | Nee |
| BBC | Westers (VK) | Publiek gefinancierd |
| NYT, WaPo, CNN | Westers (VS) | Nee |
| TASS | Russisch | Ja |
| RT | Russisch | Ja |
| Xinhua | Chinees | Ja |
| Global Times | Chinees | Ja (partijkrant) |
| SCMP | Chinees/Hongkong | Nee (Alibaba-eigendom, let op) |
| Al Jazeera | Qatar/Midden-Oosten | Ja (Qatarese staat) |
| Al Arabiya | Saoedisch | Staatsgelieerd |
| Times of Israel, Haaretz | Israëlisch | Nee |
| The Hindu | Indiaas | Nee |
| Anadolu | Turks | Ja |
| Kyiv Independent | Oekraïens | Nee |
| Daily Maverick | Zuid-Afrikaans | Nee |
| Folha de S.Paulo | Braziliaans | Nee |
