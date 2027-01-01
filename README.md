# Tijdproportionele regeling in Home Assistant > Deel 1

Met deze automation kun je een apparaat, bijvoorbeeld een elektrische verwarming, regelen zonder het vermogen daadwerkelijk te verlagen. In plaats daarvan schakelt Home Assistant het apparaat gedurende een bepaalde tijd in en uit. Dit noemen we een **tijdproportionele regeling (TPC)**.

De regeling werkt met een vaste cyclus van **10 minuten (600 seconden)**. Via een schuifregelaar (`input_number.verwarming_vermogen`) stel je het gewenste percentage in tussen **0 en 100%**.

## Voorbeelden

| Instelling | Verwarming aan | Verwarming uit |
|---|---|---|
| 0% | 0 minuten | 10 minuten |
| 25% | 2,5 minuten | 7,5 minuten |
| 50% | 5 minuten | 5 minuten |
| 75% | 7,5 minuten | 2,5 minuten |
| 100% | 10 minuten | 0 minuten |

De automation berekent automatisch de inschakeltijd op basis van het ingestelde percentage. Iedere 10 minuten begint een nieuwe cyclus. Een wijziging van het percentage wordt bij de volgende cyclus toegepast.

### helper

```yaml
input_number.verwarming_vermogen
  min: 0
  max: 100
  step: 1
  unit_of_measurement: "%"
  icon: mdi:radiator
  mode: slider
```

> **Let op:** Niet ieder apparaat is geschikt voor regelmatig in- en uitschakelen. Controleer of het apparaat en de gebruikte schakelaar hiervoor geschikt zijn. Bij verwarming zijn onafhankelijke temperatuurbeveiligingen belangrijk.

## Licentie

Dit project is beschikbaar onder de Creative Commons
Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0).

Je mag dit project gratis gebruiken, kopiëren, aanpassen en delen,
mits je Henk Hoekema als oorspronkelijke maker vermeldt.

Commercieel gebruik is niet toegestaan zonder voorafgaande
schriftelijke toestemming.

Licentievoorwaarden:
https://creativecommons.org/licenses/by-nc/4.0/
