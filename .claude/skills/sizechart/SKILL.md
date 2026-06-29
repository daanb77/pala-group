---
name: sizechart
description: Converteert een screenshot of foto van een maattabel naar tab-gescheiden platte tekst, klaar om te plakken in BF Size Charts (Shopify app). Activeer altijd bij de trigger /sizechart, of wanneer de gebruiker een afbeelding van een maattabel uploadt en vraagt deze te converteren, kopieerbaar te maken, of te importeren in een size chart app. Activeer ook bij zinnen als "zet deze maattabel om", "converteer deze size chart", "maak dit kopieerbaar voor BF Size Charts", of vergelijkbare varianten.
---

# Sizechart Skill

Converteert elke maattabel-screenshot naar het exacte formaat dat BF Size Charts (en vergelijkbare Shopify size chart apps) accepteert.

## Producttitel meegeven (altijd eerst)

Begin de output altijd met de producttitel waar de maattabel bij hoort, als een eigen kopieerbaar code block, direct bóven de overige code blocks. Zo kan Daan de titel los kopiëren en direct in BF Size Charts of Shopify plakken.

Bepaal de titel in deze volgorde van voorrang:

1. **Titel zichtbaar op de afbeelding** — Kijk altijd eerst of er op de geüploade screenshot/foto een producttitel staat (bijv. een productpagina-header zoals **MAEVE | VINTAGE WESTERN BOOTS** bovenaan de pagina). Staat die er duidelijk? Neem hem dan over als titel, netjes geformatteerd in het formaat `Naam | Subtitel` (dus met normale hoofdletters, niet de schreeuwende all-caps van de pagina). Dit is de primaire bron.
2. **Titel die Daan in zijn bericht meegeeft** — Geeft Daan zelf expliciet een titel mee? Die overschrijft alles, ook een titel op de foto.
3. **Laatst besproken product in de conversatie** — Geen titel op de foto en geen titel in het bericht? Pak de laatst besproken producttitel uit de lopende conversatie (meestal net daarvoor behandeld via /productpage).
4. **Niets gevonden** — Vraag dan kort welke producttitel erbij hoort, of zet een duidelijke placeholder **[Producttitel onbekend, vul aan]** zodat Daan ziet dat hij hem nog moet invullen.

De volledige output is dus: eerst de producttitel als eigen code block, dan de drie code blocks (de vaste zin, de originele tabel, de geconverteerde tabel).

## Outputformaat (altijd exact zo)

- Tab-gescheiden waarden (TSV)
- Eerste rij = kolomkoppen in **ALLE HOOFDLETTERS**, inclusief eenheid (bijv. `CHEST (CM)` of `CHEST (IN)`)
- Volgende rijen = data, exact overgenomen uit de afbeelding
- Geen markdown, geen pipes, geen extra opmaak
- Meerwoordige kolomkoppen blijven op één regel (bijv. `SLEEVE LENGTH (CM)`)

## Twee tabellen: origineel én geconverteerd

Geef altijd **twee aparte code blocks** met maattabeldata:

1. **Originele tabel** — exact zoals in de afbeelding, kolomkoppen in hoofdletters inclusief de oorspronkelijke eenheid
2. **Geconverteerde tabel** — dezelfde data omgerekend naar de andere eenheid (cm → inch of inch → cm), kolomkoppen aangepast met de nieuwe eenheid

### Conversieregels
- cm naar inch: deel door 2.54, rond af op 1 decimaal
- inch naar cm: vermenigvuldig met 2.54, rond af op 1 decimaal
- Bereikwaarden (bijv. `86-91`): converteer beide getallen afzonderlijk, schrijf als `33.9-35.8`
- De eenheid staat altijd in de kolomkop, nooit in de cel zelf

## Werkwijze

1. Bepaal de producttitel: kijk eerst of er een titel op de afbeelding staat, anders volg de voorrangsvolgorde uit de sectie "Producttitel meegeven"
2. Zet de producttitel in een eigen code block (geen vetgedrukte regel)
3. Lees de afbeelding en identificeer alle kolommen en rijen
3. Zet kolomkoppen om naar HOOFDLETTERS inclusief eenheid
4. Neem alle waarden exact over voor de originele tabel
5. Bereken de geconverteerde waarden voor de tweede tabel
6. Output als de vetgedrukte producttitel, gevolgd door drie losse code blocks, elk tab-gescheiden

## Voorbeeld output

**Origineel (cm):**
```
SIZE	CHEST (CM)	WAIST (CM)	HIPS (CM)
S	86-91	81-86	91-97
M	91-97	86-91	97-102
```

**Geconverteerd (inch):**
```
SIZE	CHEST (IN)	WAIST (IN)	HIPS (IN)
S	33.9-35.8	31.9-33.9	35.8-38.2
M	35.8-38.2	33.9-35.8	38.2-40.2
```

## EU→US schoenmatenconversie (dames)

Als de maattabel EU-schoenmaten bevat (herkenbaar aan nummers 34–46 in de maatkolom, of een kolomnaam als "EU maat", "EU Size", "Größe", "Storlek"), voeg dan een **US SIZE**-kolom toe op basis van deze vaste conversietabel:

| EU | US (dames) |
|----|------------|
| 34 | 4          |
| 35 | 5          |
| 36 | 6          |
| 37 | 7          |
| 38 | 8          |
| 39 | 9          |
| 40 | 10         |
| 41 | 11         |
| 42 | 12         |
| 43 | 13         |
| 44 | 14         |
| 45 | 15         |
| 46 | 16         |

### Werkwijze bij schoenmaten

- Detecteer automatisch of de tabel schoenmaten bevat (EU-nummers in de maatkolom)
- Voeg `US SIZE` toe als **eerste kolom** in zowel de originele als de geconverteerde tabel
- Zet de EU-maat als tweede kolom (`EU SIZE`)
- Daarna volgen de overige kolommen (bijv. voetlengte in cm / inch)
- De US-maat staat nooit in de kolomkop met eenheid, gewoon `US SIZE`

### Voorbeeld output bij schoenmaten

**Origineel (cm):**
```
US SIZE	EU SIZE	FOOT LENGTH (CM)
5	35	21.5 - 22
6	36	22.5 - 23
7	37	23.5 - 24
```

**Geconverteerd (inch):**
```
US SIZE	EU SIZE	FOOT LENGTH (IN)
5	35	8.5 - 8.7
6	36	8.9 - 9.1
7	37	9.3 - 9.4
```

### Herenschoenen (EU→US)

Als de tabel herenschoenen bevat (herrenmode-signalen in de context, of maten 39–48):

| EU | US (heren) |
|----|------------|
| 39 | 6.5        |
| 40 | 7.5        |
| 41 | 8          |
| 42 | 9          |
| 43 | 10         |
| 44 | 10.5       |
| 45 | 11.5       |
| 46 | 12         |
| 47 | 13         |
| 48 | 14         |

Bij twijfel over dames/heren: gebruik de damesconversie en vermeld dit kort onder de tabel.

## Randgevallen

- **Lege cellen:** laat leeg (twee tabs naast elkaar)
- **Genummerde maten (36, 38, 40...) zonder voetlengte-context:** overnemen als EU SIZE en US SIZE toevoegen op basis van bovenstaande tabel
- **Alleen letters als maat (XS/S/M...):** gewoon overnemen, geen US-kolom toevoegen
- **Afbeelding met meerdere tabellen:** vraag de gebruiker welke tabel hij wil, of converteer ze allemaal apart met een duidelijke scheiding
- **Tabel al in inches:** origineel in inches, geconverteerd naar cm

## Na de output

Geef elke tabel in een eigen code block zodat de tabs behouden blijven bij kopiëren. Voeg geen uitleg of commentaar toe ná de code blocks, tenzij er iets onduidelijk was in de afbeelding.

## Volledige outputvolgorde

De volledige output bestaat altijd uit, in deze volgorde:

1. Een code block met de producttitel (kopieerbaar, geen vetgedrukte regel)
2. Een code block met de vaste zin
3. Een code block met de originele tabel
4. Een code block met de geconverteerde tabel

## Vaste zin bóven de maattabellen

Stuur altijd, vóór de twee code blocks met maattabeldata, de volgende zin in een eigen apart code block zodat de gebruiker hem los kan kopiëren:

```
If you're in between sizes, we recommend going one size up for extra comfort.
```

Nooit weglaten, nooit aanpassen. Altijd als eigen code block, direct boven de twee maattabellen, en direct onder het code block met de producttitel.
