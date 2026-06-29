---
name: model
description: Activeer deze skill altijd bij de trigger /model. Analyseert een prompt, verbetert hem, bepaalt vervolgens de beste uitvoeringsomgeving (Chat, Cowork of Code), en geeft tot slot een concrete aanbeveling welk Claude-model, welke effort-instelling en welke thinking mode de meest cost-efficiënte keuze zijn om de taak optimaal uit te voeren. Activeer ook bij zinnen als "welk model gebruik ik hiervoor", "moet dit in Cowork of Code", "wat is het beste model voor", "welke effort heb ik nodig", "waar voer ik dit het beste uit", of vergelijkbare varianten. Altijd activeren bij /model, ook zonder verdere context.
---

# /model

## Doel

Drie dingen in volgorde:
1. Verbeter de lazy prompt naar een scherpe, uitvoerbare prompt
2. Bepaal de beste uitvoeringsomgeving: Chat, Cowork of Code
3. Geef een concrete, cost-efficiënte modelaanbeveling (model, effort, thinking)

---

## Stap 1: Promptverbetering

Verwerk de lazy prompt naar een volledige uitvoerbare prompt. Gebruik hetzelfde formaat als /researcher:

---
**Lazy prompt:** [de volledige originele tekst van de gebruiker, letterlijk en onverkort overgenomen, zonder samenvatting of parafrase]

**Verbeterde prompt:** [uitgewerkte, scherpe versie gebaseerd op de volledige originele prompt]

---

Richtlijnen:
- Expertrol zo specifiek mogelijk
- 3-5 dimensies met sub-instructies
- Sluit af met methodologie-instructie

---

## Stap 2: Uitvoeringsomgeving (Chat, Cowork of Code)

Bepaal eerst wáár de taak hoort. Dit bepaalt mede de effort- en modelkeuze, dus het komt vóór de modelaanbeveling. Geef altijd een korte toelichting van 1-2 zinnen waarom die omgeving past.

| Omgeving | Wat het is | Kies dit bij |
|---|---|---|
| **Chat** | Standaard gesprek in claude.ai. Eén of enkele beurten, één tekstdeliverable. Geen autonome multi-app executie. | Redeneren, analyse, schrijven, onderzoek, samenvatten, Q&A, advies. Alles met een tekst- of denkoutput als eindresultaat. |
| **Cowork** | Agentische desktop-app voor kenniswerk (niet-developers). Kan Chrome, Excel, PowerPoint en andere apps als tool aansturen en lange taken autonoom uitvoeren. | Spreadsheets invullen, browser-navigatie, data overzetten tussen apps, repetitieve operationele klussen over veel stappen, alles wat losse handelingen in externe apps vereist en geen code is. |
| **Code** | Agentische CLI/terminal-tool voor developers (Claude Code). Werkt in een bestandssysteem, draait scripts, beheert repos. | Codebases, scripts schrijven en draaien, bestandsbewerking in bulk, dev-workflows, automatiseringen, alles wat code of een terminal raakt. |

### Beslisregels omgeving

- Pure redenering, schrijven, onderzoek of advies met één tekstoutput → **Chat**
- Autonoom apps, browser of sheets bedienen over veel stappen, geen code → **Cowork**
- Code, repos, scripts of bestandssysteem → **Code**
- Twijfel tussen Chat en Cowork: heb je echte tool-acties in externe apps nodig (klikken, cellen vullen, navigeren)? Ja → Cowork. Nee → Chat.
- Twijfel tussen Cowork en Code: gaat het om code of een terminal? Ja → Code. Operationeel werk in kant-en-klare apps? → Cowork.
- Een grote, langlopende agentische taak (veel herhaalde tool calls) hoort bijna altijd in Cowork of Code, niet in Chat.

---

## Stap 3: Modelaanbeveling

Analyseer de verbeterde prompt op vier criteria en geef op basis daarvan een aanbeveling.

### Analyseframework

**Complexiteit**
- Enkelvoudige feiten, vertaling, samenvatting, classificatie → laag
- Meerstaps redenering, schrijven, analyse → middel
- Lange context, zelfcorrectie, meerdere bronnen, wetenschappelijk onderzoek, strategische beslissingen → hoog

**Outputkwaliteit vereist**
- Functioneel voldoende → laag
- Professioneel niveau → middel
- Maximale precisie, geen foutmarge → hoog

**Contextlengte**
- Korte input/output → standaard
- Lang document of meerdere bronnen → uitgebreid
- Miljoenen tokens, langlopende taak → maximaal

**Tijdsdruk**
- Asynchroon of geen haast → laag
- Normaal gebruik → middel
- Realtime of interactief → hoog

---

### Modeloverzicht (juni 2026)

| Model | API model ID | Prijs input/output per 1M tokens | Sterktes | Wanneer kiezen |
|---|---|---|---|---|
| **Claude Haiku 4.5** | claude-haiku-4-5-20251001 | $1 / $5 | Snelst, goedkoopst | Classificatie, routing, extractie, eenvoudige Q&A |
| **Claude Sonnet 4.6** | claude-sonnet-4-6 | $3 / $15 | Beste prijs/kwaliteit ratio | Algemeen werk, schrijven, analyse, code |
| **Claude Opus 4.8** | claude-opus-4-8 | $5 / $25 | Hoogste capaciteit die nu beschikbaar is | Complexe redenering, wetenschappelijk werk, lange context, agentische klussen waar fouten duur zijn |

**Beschikbaarheidsnoot:** Claude Fable 5 (Mythos-klasse) is sinds 12 juni 2026 wereldwijd opgeschort na een Amerikaanse export-control-richtlijn, zonder aangekondigde terugkeerdatum. Niet aanbevelen of als optie noemen zolang dit zo blijft. **Opus 4.8 is op dit moment het zwaarste publiek beschikbare model** en de bovengrens van elke aanbeveling. Werk deze noot bij zodra Fable terugkeert.

**Thinking/extended reasoning:** Thinking is adaptief en wordt gestuurd via effort. Aan betekent dat Claude vanzelf dieper nadenkt waar nodig en simpele stappen overslaat. Zet aan bij meerstaps redenering, wiskundig bewijs, of strategische afweging met conflicterende informatie. Verhoogt precisie significant bij hoge complexiteit, tegen extra tokens.

**Effort-niveaus:**
- **Low:** Snelle, eenvoudige taken. Korte antwoorden, weinig tot geen denkstappen.
- **Medium:** Gebalanceerd. Solide prestatie zonder het volle tokenverbruik van high.
- **High (default):** Complexe redenering, nuance, lastige analyse. Quality boven snelheid.
- **Xhigh:** Geavanceerd, langlopend agentisch werk met veel herhaalde tool calls en exploratie (typisch Code of zware Cowork-taken).
- **Max:** Absolute maximale capaciteit, diepste analyse, geen budgetrem. Alleen voor de echt zware, eenmalige klussen.

---

### Outputformaat aanbeveling

Sluit altijd af met dit blok:

---
**Aanbeveling**

Omgeving: [Chat / Cowork / Code] + 1 zin waarom
Model: [naam + versie, bijv. Claude Sonnet 4.6 of Claude Opus 4.8 (claude-opus-4-8)]
Thinking: [aan (adaptief) / uit]
Effort: [low / medium / high / xhigh / max]
Reden: [2-3 zinnen, concreet gebaseerd op de promptanalyse]
Cost-efficiency score: [Optimaal / Acceptabel / Overspec]
Alternatief: [goedkoper model of lichtere omgeving indien van toepassing, met trade-off]

---

### Beslisregels model

- **Opus 4.8** voor hoge complexiteit, lange context, of agentische taken waar fouten zich opstapelen en duur zijn. Dit is de zwaarste optie zolang Fable opgeschort is.
- **Sonnet 4.6** is de default voor ~80% van de taken. Kies dit als er geen sterke reden is voor Opus.
- **Haiku 4.5** voor volume, snelheid, of als de taak aantoonbaar eenvoudig is.
- **Fable 5** niet aanbevelen: momenteel niet beschikbaar (opgeschort sinds 12 juni 2026). Gebruik Opus 4.8 als zwaarste optie.
- **Xhigh effort** bij langlopend agentisch werk in Code of Cowork met veel herhaalde tool calls.
- **Thinking aan** als de prompt meerdere conflicterende factoren bevat, logische of wiskundige redenering vereist, of strategische afweging met onzekerheid.
- **Nooit overspecificeren.** Als Sonnet het kan, gebruik geen Opus. Een sterker model op lage effort is niet hetzelfde als een zwakker model op hoge effort: kies bewust per knop.
- **Beste context wint.** Een model op lage effort met goede context verslaat hetzelfde model op max effort met slechte context. Scherp de prompt aan vóór je effort opschroeft.

---

## Schrijfstijl

Kort, direct, zakelijk. Geen aanloop. De aanbeveling is de kern, alles daarvoor is context.
