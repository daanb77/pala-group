---
name: productpage
description: >
  Activeer deze skill altijd bij de trigger /productpage. Gebruik deze skill wanneer Daan een productpagina wil vertalen naar Amerikaans Engels voor zijn Shopify-winkel Dalton & Mercer. Input is altijd HTML (of platte tekst), soms vergezeld van afbeeldingen van varianten of maattabellen in een andere taal. Output is een volledig vertaalde en opgemaakte productpagina klaar voor Shopify, plus een checklist met actiepunten. Activeer ook bij zinnen als "vertaal deze productpagina", "maak dit Amerikaans", "zet dit om voor Shopify", of wanneer Daan HTML van een productbeschrijving plakt.
---

# /productpage — Productpagina Vertaalskill voor Dalton & Mercer

## Doel
Vertaal een Shopify-productpagina (HTML of platte tekst, uit het Duits, Frans, Nederlands of ander niet-Amerikaans-Engels) naar **Amerikaans Engels**, productierijp voor daltonandmercer.com.

---

## Input verwacht
- HTML van de productbeschrijving (altijd aanwezig)
- Optioneel: afbeeldingen van varianten (kleur, maat, etc.) in een andere taal
- Optioneel: afbeelding van een maattabel (screenshot of foto) in een andere taal
- Optioneel: prijs in EUR, GBP of andere valuta (Claude leidt de valuta af uit de taal/context, maar Daan geeft het expliciet mee als het afwijkt)

---

## Stap 1 — Inventariseer de input, blokkeer niet

Bepaal wat Daan heeft aangeleverd. Mogelijke combinaties:

- **Alleen een titel** (bijv. `Alia | Elegante Kombination mit Wickeloberteil und weitem Bein`)
  → Niet vragen om de HTML. Ga direct door naar Stap 1b (naamopties + vertaalde subtitel) en sluit af met een korte regel: *"Stuur de HTML, eventuele variant- of maattabel-afbeeldingen en de prijs als je de volledige output wil."*
- **Titel + HTML/platte tekst** → Volledige flow doorlopen (Stap 1b t/m Stap 5).
- **Afbeeldingen meegestuurd** (varianten, maattabel) → Verwerken in Stap 3 en 3b.
- **Prijs meegegeven** (EUR/GBP/andere valuta) → Verwerken in Stap 4.

Vermeld kort welke optionele info ontbreekt, maar blokkeer de output nooit. Lever wat je kan met wat je hebt.

### Brontaal

De input kan in elke taal zijn: Duits, Frans, Italiaans, Spaans, Nederlands, Portugees, etc. Detecteer de taal automatisch en vertaal. Bij twijfel over een vakterm: kies de gangbare Amerikaanse term en meld dit kort onder de output.

### Output altijd Amerikaans Engels, nooit Brits

| Brits | Amerikaans (gebruik dit) |
|---|---|
| colour | color |
| grey | gray |
| trousers | pants |
| trainers | sneakers |
| jumper | sweater |
| organise / realise | organize / realize |
| centre / metre | center / meter |
| favourite | favorite |
| labour | labor |
| catalogue | catalog |

---

## Stap 1b — Amerikaanse productnaam genereren

De productnaam volgt het patroon `[Naam] | [Amerikaanse subtitel]`. De voornaam is altijd een Dalton & Mercer-eigen naam in rustig Amerikaans old money-stijl. Vertaal of gebruik nooit de originele productnaam als voornaam.

### HARDE REGEL: naam moet matchen met het geslacht van het product
- Vrouwelijk product → uitsluitend **vrouwennamen**
- Mannelijk product → uitsluitend **mannennamen**
- Unisex/neutraal product → unisex namen, of vraag aan Daan welke kant het op moet

Sla deze stap nooit over en mix nooit mannen- en vrouwennamen in dezelfde lijst. Bij twijfel over geslacht: vraag het eerst.

### Werkwijze

**1. Detecteer het geslacht van het product** op basis van de titel en eventuele beschrijving:

| Signaal in titel/tekst | Geslacht |
|---|---|
| jurk, rok, blouse, wikkeltop, top, cardigan (dames), heels, sandalen (dames), wide-leg pant, kombinatie met wikkeloberteil, tuniek, jumpsuit | Vrouwelijk |
| vest, utility vest, polo, herenbroek, blazer (heren), overhemd, heren sneakers, baseball cap | Mannelijk |
| tas, riem, sjaal, horloge, zonnebril, portemonnee zonder duidelijk geslacht | Neutraal |

Bij Duitse input: "Damen-" = vrouwelijk, "Herren-" = mannelijk. Geen prefix? Beoordeel op het kledingstuk zelf (wikkelblouse en wide-leg pants zijn vrijwel altijd dameskleding, utility vest met meerdere zakken is doorgaans herenkleding).

**2. Genereer 5 verse Amerikaanse voornamen** die passen bij het Dalton & Mercer-gevoel.

### Naamgeneratie — geen vaste lijst, wel een strak stijlprofiel

Genereer namen vrij, op basis van de onderstaande criteria. Er is geen vaste pool: elke aanroep levert nieuwe namen op.

**Stijlcriteria voor Dalton & Mercer namen:**
- Amerikaans van oorsprong of ingeburgerd in het Amerikaanse naamlandschap
- Quiet luxury / old money sfeer: niet trendy, niet opzichtig, niet klinisch
- Klinkt als iemand die op een prep school heeft gezeten of uit een gegoede East Coast familie komt
- Eén of twee lettergrepen bij voorkeur, maximaal drie
- Geen namen die te gewoon zijn (geen Emma, Liam, James, Sarah, etc.)
- Geen namen die te excentriek zijn (geen namen die je twee keer moet lezen om te begrijpen)
- Geen namen die sterk geassocieerd zijn met een bekende celebrity of fictief personage
- Vrouwelijk: denk in de richting van Sloane, Blair, Sutton, Vesper, Margot, Blythe, Corinna — maar gebruik die niet als ze al zijn voorgesteld
- Mannelijk: denk in de richting van Grant, Beckett, Sterling, Thatcher, Royce, Merritt, Langdon — maar gebruik die niet als ze al zijn voorgesteld
- Neutraal: denk in de richting van Reeve, Ellis, Emerson, Finley, Greer — maar gebruik die niet als ze al zijn voorgesteld

### Anti-herhaling — VERPLICHT

Dit is de meest kritische regel van de gehele skill. Naleving is niet optioneel.

**Scan de volledige conversatiegeschiedenis** voordat je namen genereert. Identificeer:
1. Elke naam die Daan heeft **gekozen** voor een product (= permanent verbrande naam, nooit meer voorstellen)
2. Elke naam die jij hebt **voorgesteld** maar Daan níet heeft gekozen (= al vertoond, niet opnieuw voorstellen in dezelfde sessie)

Genereer uitsluitend namen die **nergens in de chat zijn verschenen**. Bij twijfel: genereer iets nieuws, sla bekende namen over.

**Werkwijze bij elke naamgeneratie:**
1. Scan de chat en noteer mentaal alle eerder genoemde namen
2. Genereer een longlist van 10+ kandidaten die voldoen aan het stijlprofiel
3. Streep alle namen door die al zijn verschenen in de chat
4. Presenteer de 5 beste overgebleven kandidaten

**3. Combineer elke naam met de vertaalde subtitel** en presenteer als keuzemenu:

> **Kies een naam voor dit product:**
> 1. **[Naam 1]** | [Subtitel]
> 2. **[Naam 2]** | [Subtitel]
> 3. **[Naam 3]** | [Subtitel]
> 4. **[Naam 4]** | [Subtitel]
> 5. **[Naam 5]** | [Subtitel]

**4. Wacht op de keuze van Daan** voordat je verdergaat met de rest van de output.

### Subtitelregels
- Voeg "Men's" of "Women's" toe als prefix als het product gendergericht is
- Schrijf kalm beschrijvend Amerikaans Shopify-Engels: kenmerk of materiaal eerst, dan productnaam
- Geen superlatieven, geen fake urgency, geen uitroeptekens

### Voorbeelden van correcte mapping

| Originele titel | Geslacht | Voorbeeld output |
|---|---|---|
| Cazel \| Atmungsaktives Utility-Westen mit mehreren Taschen | Mannelijk | **Weston** \| Men's Breathable Multi-Pocket Utility Vest |
| Alia \| Elegante Kombination mit Wickeloberteil und weitem Bein | Vrouwelijk | **Sloane** \| Women's Wrap-Top & Wide-Leg Pant Set |
| Mira \| Klassische Damen-Lederhandtasche | Vrouwelijk | **Hadley** \| Women's Classic Leather Handbag |

---

## Stap 2 — Vertaling HTML

Vertaal de volledige HTML **één op één** naar Amerikaans Engels:
- Behoud de volledige HTML-structuur, tags, attributen en opmaak exact
- Vertaal **alleen de leesbare tekst** (titels, beschrijvingen, tabelinhoud, etc.)
- Verwijder geen elementen, voeg geen elementen toe
- Gebruik Amerikaans Engels spelling (color, not colour; sneakers, not trainers; etc.)
- Houd emoji's intact
- Maattabellen: converteer EU-maten naar US-maten (zie conversietabel hieronder)
- Prijzen: converteer naar USD als EUR of GBP is meegegeven (gebruik actuele koers of vraag)

### EU → US maatconversie (damesschoenen)
| EU | US |
|----|----|
| 34 | 4  |
| 35 | 5  |
| 36 | 6  |
| 37 | 7  |
| 38 | 8  |
| 39 | 9  |
| 40 | 10 |
| 41 | 11 |
| 42 | 12 |
| 43 | 13 |

Voor herenschoenen of andere categorieën: gebruik standaard EU→US conversietabel en vermeld dit expliciet.

---

## Stap 3 — Varianten vertalen (indien afbeelding aanwezig)

Als Daan een screenshot meestuurt van Shopify-varianten in een andere taal:
- Lees de variantnamen uit de afbeelding
- Vertaal naar Amerikaans Engels
- Presenteer als kopieerbare lijst:

**Option name:** [vertaald]
**Option values:**
- [waarde 1]
- [waarde 2]
- etc.

---

## Stap 3b — Maattabel uit afbeelding of HTML (altijd verwerken)

Maattabellen kunnen aangeleverd worden als:
- **Afbeelding/screenshot** — lees de waarden visueel uit
- **HTML in de productbeschrijving** — extraheer de waarden uit de tabelcellen

Verwerkingsregels:
- Vertaal kolomnamen naar Amerikaans Engels (bijv. "Größe" → "Size", "EU-Größe" → "EU Size", "Fußlänge" → "Foot Length", "Taille" → "Size")
- Converteer EU-maten naar US-maten (zie conversietabel in Stap 2)
- Converteer voetlengte van **mm naar inches** (delen door 25.4, afronden op 1 decimaal), want inches is de Amerikaanse standaard
- Zet het inch-teken (") **alleen in de kolomkop**, niet in de individuele cellen — dat is netter en voorkomt rommelige output
- Als de tabel lichaamsmaten bevat in cm (borst/heup/taille), converteer ook die naar inches (delen door 2.54, afronden op 1 decimaal)
- Als de waarden al in inches staan, laat ze intact

**Outputformaat: tab-gescheiden tekst, kopieerklaar voor BF Size Charts**

BF Size Charts accepteert tabellen die je direct vanuit Excel of Google Sheets plakt. Geef de tabel daarom altijd in dit formaat, binnen een codeblok:

```
US Size	Foot Length (mm)
4	220
5	220-225
6	225-230
7	230-235
8	235-240
9	240-245
10	245-250
11	250-255
12	255-260
13	260-265
```

**Werkwijze in BF Size Charts:**
1. Kopieer de tabel uit het codeblok
2. Open BF Size Charts en de juiste size chart
3. Klik in de eerste cel en plak — de app vult automatisch alle cellen

- Bij twijfel over maatsysteem: **vraag eerst** via ASK BEFORE PROCEEDING

---

## Stap 4 — Prijs omrekenen

Als een prijs is meegegeven:
- EUR → USD: gebruik koers ~1.09 (of actuele koers indien bekend)
- GBP → USD: gebruik koers ~1.27 (of actuele koers indien bekend)
- Rond af op een psychologisch aantrekkelijk bedrag (bijv. $49.00 → $49.95 of $48.99)
- Vermeld de gebruikte koers

---

## Stap 5 — Shopify Checklist

Geef aan het einde **altijd** deze checklist:

---
### ✅ Shopify Actiepunten

- [ ] **Zoekmachine vermelding trimmen** — Verwijder alles behalve de productnaam (bijv. *Caro | Elegant Women's Sneakers with Floral Details* → alleen *Caro*)
- [ ] **Thema-template instellen** — Controleer of het template op de juiste categorie staat (bijv. *Women*, *Men*, *Accessories*)
- [ ] **Kleurvarianten vertaald** — Controleer of alle kleuropties in het Amerikaans staan
- [ ] **Maatvarianten vertaald** — Controleer of alle maten zijn omgezet naar US sizing
- [ ] **Prijs ingesteld** — Controleer de USD-prijs in Shopify
- [ ] **Productfoto's geüpload** — Afbeeldingen toegevoegd aan de listing
---

---

## Outputvolgorde

1. Vertaalde HTML (volledig, kopieerklaar)
2. Variantenlijst (indien van toepassing)
3. Prijsomrekening (indien van toepassing)
4. Shopify Checklist

---

## Gedragsregels

- Reageer altijd in het **Nederlands** richting Daan, maar de productinhoud zelf is in **Amerikaans Engels**
- Wees flexibel met de HTML-structuur: elke keer kan de opmaak anders zijn
- Maattabellen in de HTML kunnen afwijken van de standaard — pas altijd aan op basis van wat er daadwerkelijk in de HTML staat
- Bij twijfel over vertaling of maat: **vraag eerst** via ASK BEFORE PROCEEDING
- Gebruik nooit em-dashes in je uitleg aan Daan

### Verwijzingen naar andere winkels of merknamen

- Scan de volledige tekst op verwijzingen naar externe winkelnamen, webshopnamen of andere merken (bijv. "Bestellen Sie bei [winkelnaam]", "exclusief bij [naam]", "visit our store at [url]", etc.)
- Verwijder deze verwijzingen en maak de zin vloeiend kloppend zonder de verwijzing
- Meld dit **altijd expliciet** aan Daan na de output, in dit formaat:

> ⚠️ **Gesignaleerd:** De volgende verwijzing(en) naar externe winkels of merken zijn verwijderd uit de tekst:
> - [originele tekst fragment]
> Vervangen door: [nieuwe versie] of volledig verwijderd.
