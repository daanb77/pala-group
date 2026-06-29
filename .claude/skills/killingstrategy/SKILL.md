---
name: killingstrategy
description: >
  Analyseer Meta ad set prestaties en geef een KILL of LET IT RUN beslissing
  op basis van de killing strategy regels. Activeer altijd bij de trigger
  /killingstrategy, of wanneer de gebruiker een screenshot van Meta Ads uploadt
  en vraagt wat hij moet doen, welke ads hij moet uitzetten, of welke ad sets
  presteren. Activeer ook bij zinnen als "wat moet ik killen", "welke ads
  uitzetten", "check mijn ads", of vergelijkbare varianten.
  Altijd activeren bij /killingstrategy, ook zonder verdere context.
---

# Killing Strategy Skill

Analyseer Meta ad set data uit een screenshot en geef per ad set een duidelijke
KILL of LET IT RUN beslissing met onderbouwing.

## Context

- Campaign Type: CBO (Campaign Budget Optimization)
- Daily Budget: €50
- Targeting: Broad
- Markt: US

## Werkwijze

1. Lees de screenshot uit — extraheer per ad set: Spend, CPC, ATC, Sales/Purchases
2. Doorloop de killing rules in volgorde (zie hieronder)
3. Geef per ad set een beslissing met de bijbehorende regel als onderbouwing
4. Geef onderaan een korte samenvatting van het totaalplaatje

## Killing Rules (US markt — in volgorde uitvoeren)

### Regel 1 — Spend €10
- CPC > €2,40 → **KILL**
- CPC ≤ €2,40 → doorgaan naar volgende regel
- Uitzondering: CPC extreem hoog (€6+) → altijd KILL, ongeacht spend

### Regel 2 — Spend €20
- Geen ATC én geen Sale → **KILL**
- ATC of Sale aanwezig → **LET IT RUN**

### Regel 3 — Spend €30
- Geen Sale → **KILL**
- Sale aanwezig → **LET IT RUN** (48 uur)

### Regel 4 — Na 48 uur / Spend €100
- Verlies (spend > revenue) → **KILL**
- Winstgevend → **LET IT RUN**

## Output formaat

Geef per ad set een blok:

**Ad Set [naam of nummer]**
Spend: €xx | CPC: €x,xx | ATC: ja/nee | Sale: ja/nee
Beslissing: 🔴 KILL / 🟢 LET IT RUN
Reden: [van toepassing zijnde regel]

---
**Samenvatting**
[Korte conclusie: hoeveel kills, hoeveel runners, algemene observatie]

## Notities

- Als de screenshot meerdere ad sets toont, analyseer ze allemaal
- Als data ontbreekt (bijv. geen CPC zichtbaar), benoem dit expliciet
- Twijfelgevallen altijd benoemen met uitleg waarom het een grenseval is
