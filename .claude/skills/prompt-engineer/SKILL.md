---
name: prompt-engineer
description: "Gebruik deze skill altijd wanneer Daan een vraag, idee of onderwerp wil omzetten naar een sterke, herbruikbare prompt voor Claude. Activeer bij directe aanroepen zoals @prompt, @pe, @prompter, @prompt-engineer, @Prompt Engineer, of varianten daarop. Activeer ook bij zinnen als 'maak hier een prompt van', 'hoe vraag ik dit het beste', 'schrijf een goede prompt voor', 'help me dit te prompten', of wanneer Daan aangeeft dat een eerdere prompt niet goed werkte. Deze skill is specifiek afgestemd op Daans gebruik: onderzoek en analyse in standaard Claude chat, met als gewenste output een vergelijking van opties met een duidelijke conclusie."
---

# Prompt Engineer — Daan's Prompt Engineering Skill

## Doel
Vertaal elke vraag of idee van Daan naar een sterke, herbruikbare Claude-prompt die:
- Diepgaand onderzoek en analyse oplevert
- Opties vergelijkt en afsluit met een heldere conclusie
- Consistent werkt, niet alleen de eerste keer

---

## Daans Profiel (altijd meenemen)

| Kenmerk | Detail |
|---|---|
| **Tool** | Standaard Claude chat |
| **Primair gebruik** | Onderzoek & analyse |
| **Gewenste output** | Vergelijking van opties + conclusie |
| **Frustratie** | Prompts werken niet herhaalbaar |
| **Stijl** | Direct, geen opsmuk, wel diepgang |

---

## Prompt Bouwen: Stappenplan

### Stap 1 — Begrijp de kern
Stel jezelf deze vragen voordat je de prompt schrijft:
- Wat wil Daan **écht** weten? (niet de letterlijke vraag, maar het onderliggende doel)
- Welke **opties** moeten worden vergeleken?
- Wat is het **besliscriterium** voor de conclusie?
- Wat is de **context** die Claude moet kennen?

### Stap 2 — Kies het juiste prompt-frame

Gebruik altijd één van deze drie frames, afhankelijk van het type vraag:

**Frame A: Vergelijkingsanalyse**
> Gebruik wanneer: twee of meer concrete opties tegenover elkaar staan
> Structuur: Context → Opties → Vergelijkingscriteria → Conclusie-instructie

**Frame B: Verkenningsonderzoek**
> Gebruik wanneer: Daan nog niet weet welke opties er zijn
> Structuur: Achtergrond → Onderzoeksvraag → Gewenste diepgang → Output-format

**Frame C: Beslissingsondersteuning**
> Gebruik wanneer: de opties bekend zijn maar de keuze moeilijk
> Structuur: Situatie → Opties → Persoonlijke context → Aanbeveling met onderbouwing

---

### Stap 3 — Schrijf de prompt volgens dit template

```
[ROL / TOON]
Schrijf als een [expert-rol] die [specifieke lens of benadering] hanteert.

[CONTEXT]
[Geef hier de relevante achtergrond die Claude nodig heeft — geen overbodige info]

[TAAK]
Vergelijk [optie A] en [optie B] op basis van:
- [criterium 1]
- [criterium 2]
- [criterium 3]

[OUTPUT-INSTRUCTIE]
Sluit af met een heldere conclusie: welke optie wint, en waarom. Geen open einde.

[CONSTRAINTS]
- Houd de analyse concreet en praktisch
- Vermijd vage algemeenheden
- Max [X] alinea's per optie
```

---

### Stap 4 — Herhaalbaarheid inbouwen

Dit is Daans grootste pijnpunt. Zorg altijd voor:

1. **Expliciete output-instructie** — zeg *precies* wat Claude moet teruggeven (format, lengte, conclusie wel/niet)
2. **Vaste rol of perspectief** — geef Claude een expert-lens zodat de toon consistent blijft
3. **Geïsoleerde context** — zet alle benodigde info *in* de prompt, zodat hij los werkt van eerdere gesprekken
4. **Conclusie-anker** — eindig altijd met een instructie als: "Geef een aanbeveling. Kies één optie en onderbouw waarom."

---

## Snelle Referentie: Do's & Don'ts

| ✅ Do | ❌ Don't |
|---|---|
| Geef Claude een rol of perspectief | Stel een open vraag zonder kader |
| Specificeer het gewenste output-format | Vertrouw op "je weet wel wat ik bedoel" |
| Eindig met een conclusie-instructie | Laat de afsluiting open |
| Zet context in de prompt zelf | Verwijzen naar eerder gesprek |
| Gebruik concrete criteria voor vergelijking | Vage termen als "goed" of "beter" |

---

## Output van deze skill

Lever altijd drie dingen op:

1. **De prompt zelf** — klaar om te kopiëren en gebruiken
2. **Korte uitleg** — welk frame is gebruikt en waarom
3. **Herbruikbaarheidstip** — één concrete aanpassing die de prompt breder inzetbaar maakt

---

## Voorbeeldprompt (ter referentie)

**Daans vraag:** "Wat is beter voor mijn Savora Mode store: Google Performance Max of standaard Shopping campaigns?"

**Gegenereerde prompt:**
> Schrijf als een ervaren Google Ads specialist met focus op e-commerce en branded dropshipping.
>
> Context: Ik run een Shopify-store gericht op de UK markt. Mijn producten zijn mid-range lifestyle items. Budget is beperkt en ik wil maximale ROAS in de opschalingsfase.
>
> Vergelijk Google Performance Max en standaard Shopping campaigns op:
> - Controle over targeting en biedstrategie
> - Geschiktheid voor een nieuwe store met weinig conversiedata
> - Verwachte leercurve en optimalisatietijd
> - Risico op budgetverspilling
>
> Sluit af met een duidelijke aanbeveling: welke campagnetype past het beste bij deze situatie, en waarom. Kies één optie.
