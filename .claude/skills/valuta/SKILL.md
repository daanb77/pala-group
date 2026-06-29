---
name: valuta
description: >
  Converteer valuta in real-time met actuele wisselkoersen. Activeer altijd bij
  de trigger /valuta, of wanneer de gebruiker een bedrag wil omrekenen tussen
  valuta. Activeer ook bij zinnen als "wat is dit in euro's", "hoeveel is X
  dollar in", "converteer dit bedrag", "wisselkoers", "P&L conversie", of
  vergelijkbare varianten. Altijd activeren bij /valuta, ook zonder verdere
  context.
---

# Valuta Skill

Converteer bedragen tussen valuta met live wisselkoersen via de Frankfurter API
(ECB-referentiekoersen, dagelijks bijgewerkt rond 16:00 CET, geen API key nodig).

## Werkwijze

1. Parseer het bedrag en de bronvaluta uit de invoer
2. Bepaal de doelvaluta (standaard: EUR als bron niet EUR is, anders USD)
3. Haal de live wisselkoers op via:
   `https://api.frankfurter.dev/v1/latest?base={FROM}&symbols={TO}`
4. Extraheer de rate uit de response (pas op: API kan redirecten met `amount=10`
   als base — deel de rate dan door 10 om de echte 1-eenheid koers te krijgen)
5. Bereken zelf: bedrag × rate — gebruik NOOIT de `amount`-parameter in de URL
6. Rond de koers af op 4 decimalen, het eindbedrag op 2 decimalen

## Output formaat

**$99,90 USD → €85,74 EUR**
Wisselkoers: 1 USD = 0,8585 EUR
Koersdatum: 2026-05-18 (ECB referentiekoers)

Altijd tonen:
- Origineel bedrag + valutacode
- Omgerekend bedrag (2 decimalen)
- Koers (4 decimalen)
- Peildatum uit de API response

## Valutacodes (meest gebruikt)

USD, EUR, GBP, JPY, CHF, CAD, AUD, DKK, NOK, SEK, PLN, CNY

## Foutafhandeling

- API onbereikbaar → meldt dit expliciet, geef geen geschatte koers
- Onbekende valutacode → vraag om verduidelijking
- Weekend/feestdag → API geeft automatisch de vorige werkdag terug; vermeld dit

## Notities

- Geschikt voor P&L-berekeningen en zakelijke calculaties
- ECB-referentiekoers is de standaard die accountants en belastingdienst hanteren
- Niet geschikt voor real-time trading
- Ondersteunt 30+ valuta
