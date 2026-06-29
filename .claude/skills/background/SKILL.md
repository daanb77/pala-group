---
name: background
description: Genereer Canva achtergrond-prompts voor productfoto's. Activeer altijd bij de trigger /background, of wanneer de gebruiker een productfoto uploadt en vraagt om een achtergrond prompt, Canva achtergrond, of background prompt. Activeer ook bij zinnen als "wat is een goede achtergrond voor dit product", "geef me een Canva prompt voor de achtergrond", "maak een background prompt", of vergelijkbare varianten. Altijd activeren bij /background, ook zonder verdere context.
---

# /background — Canva Achtergrond Prompt Generator

Genereer direct bruikbare Engelse prompts voor de **Canva Achtergrond Generator** op basis van een productafbeelding.

> **Belangrijk:** De gebruiker stuurt altijd een productfoto mee. Bekijk die foto aandachtig voordat je prompts genereert. Als er geen foto is meegestuurd, vraag er dan eerst om: "Stuur even een foto van het product mee, dan kan ik de beste achtergrond bepalen."

## Werkwijze

### Stap 1 — Analyseer de meegestuurde foto
Kijk naar:
- Producttype (kledingstuk, accessoire, etc.)
- Kleur(en) en materiaal
- Sfeer / niche (luxury, casual, sportief, zomers, etc.)
- Aantal varianten (als zichtbaar of vermeld)

### Stap 2 — Bepaal de achtergrondstrategie
- **Drukke producten** (patronen, strepen, prints) → rustige, egale achtergronden
- **Neutrale producten** (zwart, wit, beige) → iets rijkere of textuurdragende achtergrond mag
- **Meerdere kleurvarianten** → geef altijd een universele optie die voor álle varianten werkt
- **Nooit puur wit** → te klinisch, haalt premium feel eraf
- **Warme ondertonen** → verhogen de perceived value van het product

### Stap 3 — Output format

Geef altijd **3 opties** in het **Engels**, direct kopieerbaar voor het Canva prompt-veld:

```
**Option 1 — [Sfeer/stijl label] (aanbevolen)**
> [Prompt tekst]

**Option 2 — [Sfeer/stijl label]**
> [Prompt tekst]

**Option 3 — Safe & universal**
> [Prompt tekst]
```

Sluit af met een **1-regel advies**: welke optie te starten en waarom.

---

## Prompt schrijfregels

Goede Canva achtergrond prompts bevatten altijd:
1. **Oppervlak of setting** — wat staat het product op of voor
2. **Lichtbeschrijving** — soft daylight / diffused studio light / warm afternoon light
3. **Sfeer** — minimalist / editorial / luxury / coastal / etc.
4. **Negatieve instructies** — "no patterns", "no busy details", "no props"

**Maximaal 20 woorden per prompt** — Canva's AI werkt beter met beknopte, concrete beschrijvingen.

---

## Voorbeelden per productcategorie

### Kledingstuk — neutraal/luxury
> Warm greige linen surface, soft diffused studio light, minimalist editorial, no patterns, no props

### Kledingstuk — zomers/mediterraan
> Weathered white wooden yacht deck, soft summer daylight, coastal atmosphere, no busy details

### Accessoire (cap, tas, riem)
> Wet dark wooden dock planks, overcast natural light, moody urban atmosphere, shallow depth of field

### Gestreept / druk patroon
> Soft sand-colored linen surface, warm diffused summer light, no patterns, calm beach atmosphere

### Meerdere kleurvarianten (universeel)
> Warm off-white wall, soft studio daylight, quiet luxury editorial aesthetic, no patterns, no props

---

## Extra tip voor de gebruiker

Na het genereren van de achtergrond in Canva:
1. Gebruik **"Achtergrond wissen"** op de productfoto om de witte achtergrond te verwijderen
2. Plaats de productfoto bovenop de gegenereerde achtergrond
3. Gebruik **Positie** in de toolbar om uit te lijnen (X/Y coördinaten voor exacte plaatsing)
4. Gebruik **rechtermuisknop → "Maak achtergrond"** alleen als je de productfoto zelf als achtergrond wil — niet bij vrijstaande producten
