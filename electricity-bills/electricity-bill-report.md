# Electricity bill report

> **Indicative usage across both MPANs:** 3,206.7 kWh day and 5,398.1 kWh night (8,604.8 kWh total) over approximately a year. The MPAN periods differ, so this is not a total for one shared year. It may be a reasonable guide if autumn heating use was similar in both years, but the bills do not show whether it is substantially out: 2832's autumn 2026 use is missing, while extra autumn 2025 use is included. The missing 1459 bill's usage is recovered from smart readings.

## Coverage

- **MPAN 1459:** 11 November 2025–10 November 2026. The bill for **11 March–10 April 2026 is missing**, but smart readings on either side give **342.5 kWh day and 278.6 kWh night** for that gap. Its charges and rates cannot be confirmed from the supplied bills.
- **MPAN 2832:** 11 September 2025–13 September 2026, with no gaps in the supplied charges. Bills after 13 September 2026 are missing.
- There is **no complete common 12-month billing period** for both MPANs. In particular, the first 2832 bill combines September–December 2025, so it cannot be split precisely at 11 November.

## Usage totals

| MPAN | Period | Day kWh | Night kWh | Total kWh |
|---|---|---:|---:|---:|
| 1459 | 11 Nov 2025–10 Nov 2026 | 2,895.3 | 2,213.2 | 5,108.5 |
| 2832 | 11 Sep 2025–13 Sep 2026 | 311.4 | 3,184.9 | 3,496.3 |
| Indicative sum | Different periods above | 3,206.7 | 5,398.1 | 8,604.8 |

The indicative sum is **not a household total for one shared year**: the periods differ. The 1459 total includes the reading-derived missing month. Summed billed figures differ from endpoint readings by up to 0.1 kWh per register, consistent with displayed rounding.

### MPAN 1459 by billing month

| Period | Day kWh | Night kWh |
|---|---:|---:|
| 11 Nov–10 Dec 2025 | 220.3 | 179.7 |
| 11 Dec 2025–10 Jan 2026 | 485.1 | 251.4 |
| 11 Jan–10 Feb 2026 | 425.6 | 227.6 |
| 11 Feb–10 Mar | 384.3 | 242.6 |
| 11 Mar–10 Apr | 342.5 | 278.6 |
| 11 Apr–10 May | 174.8 | 162.2 |
| 11 May–10 Jun | 129.4 | 143.5 |
| 11 Jun–10 Jul | 100.8 | 128.6 |
| 11 Jul–10 Aug | 105.4 | 126.7 |
| 11 Aug–10 Sep | 108.5 | 124.3 |
| 11 Sep–10 Oct | 125.9 | 150.9 |
| 11 Oct–10 Nov | 292.7 | 197.1 |

The March–April row is calculated from readings, not a supplied bill. Night usage is **substantial**, not small: 43.3% of this period's total, including more than 120 kWh in each summer billing month shown.

### MPAN 2832 by billed period

| Period | Day kWh | Night kWh |
|---|---:|---:|
| 11 Sep–11 Dec 2025 | 64.6 | 648.4 |
| 12 Dec 2025–13 Mar 2026 | 147.9 | 1,721.5 |
| 14–31 Mar 2026 | 29.0 | 362.7 |
| 1 Apr–10 Jun | 67.0 | 441.4 |
| 11–30 Jun | 0.0 | 0.0 |
| 1 Jul–13 Sep | 2.9 | 10.9 |

This pattern is consistent with seasonal heating: **91.1% night use**, heavy winter consumption and almost none in summer. It is not exclusively night usage, however: the bills show **311.4 kWh day use**. The last two bills print blank register labels; the CSV identifies day and night from the rates and corresponding readings.

The bills alone do not prove which appliances are connected to either MPAN or that night rates begin at 00:30. Ask Octopus to confirm the register wiring and switching hours.

## Tariffs and standing charges

Rates below are **pence, excluding VAT**, as printed. Dates are periods evidenced by the supplied charge sections, not necessarily the complete tariff validity period.

| MPAN | Billed period | Tariff | Day p/kWh | Night p/kWh | Standing p/day |
|---|---|---|---:|---:|---:|
| 1459 | 11 Nov 2025–10 Mar 2026 | Fixed | 28.69 | 13.38 | 53.26 |
| 1459 | 11 Apr–10 Jun 2026 | Fixed | 25.35 | 10.04 | 53.26 |
| 1459 | 11–23 Jun | Flexible | 28.01 | 13.06 | 54.55 |
| 1459 | 24 Jun–10 Nov | Fixed | 29.07 | 13.55 | 54.55 |
| 2832 | 11 Sep 2025–31 Mar 2026 | Fixed | 28.69 | 13.38 | 53.26 |
| 2832 | 1 Apr–10 Jun 2026 | Fixed | 25.35 | 10.04 | 53.26 |
| 2832 | 11–30 Jun | Flexible | 28.01 | 13.06 | 54.55 |
| 2832 | 1 Jul–13 Sep | Flexible | 29.70 | 13.85 | 58.49 |

Both MPANs had matching rates in the earlier supplied bills, but later diverged. Each has its **own standing charge**, including when usage is zero. The 1459 rate during the missing March–April bill is unconfirmed.

Most sections show **5% VAT**, but the 1459 sections from **1 October–10 November 2026 show 0% VAT**. This is worth checking with Octopus; the reason has not been assumed.

[Detailed CSV](./electricity-bill-data.csv) — includes source PDFs, readings, charge periods and the separately labelled derived row. All PDFs were processed locally with Apple PDFKit; no software was downloaded.

## Notes on heating and night usage

### Storage heater

- The RAJ50 storage heater is reported to have a **2.55 kW element** charging for up to seven hours off-peak. At full power, that is up to **17.85 kWh per night**. It is believed to be connected to MPAN 2832, although the wiring has not been confirmed.
- From 12 December 2025 to 13 March 2026, MPAN 2832 recorded **1,721.5 kWh at night**, averaging **18.7 kWh per night**. This is broadly consistent with a storage heater charging heavily in winter.
- The recorded usage is **79.3 kWh** above the heater's theoretical maximum of 1,642.2 kWh over those 92 days: approximately **0.86 kWh per night**, or 4.6% of the recorded night use. At the billed night rate of 13.38p/kWh, this difference costs about **£11.14 including 5% VAT**. It is not necessarily rogue usage: if the heater charged for less than seven hours on some nights, other loads could account for more.
- At the latest recorded 2832 night rate of **13.85p/kWh before VAT**, a full 17.85 kWh charge costs approximately **£2.60 including 5% VAT**, excluding the standing charge. A partial charge costs less; the rate may have changed since the September bill.

### Hot-water immersion heater

- MPAN 1459 is reported to include a **3 kW immersion heater** on a 120-litre cylinder, timed to run for two hours at night. If the element runs continuously, it uses **6 kWh per night**. Its thermostat may switch it off sooner.
- MPAN 1459 averaged approximately **6.1 kWh of night usage per day** over its reported year, so the immersion heater could explain much of it. Similar figures alone do not prove how much the immersion actually used.
- In ideal conditions, 6 kWh can raise 120 litres of water by roughly **43°C**, ignoring heat loss. Two hours may be enough, especially if some hot water remains, but this depends on starting temperature and usage.
- Check that the cylinder reaches its intended temperature. Hot water is normally stored at around **60°C** to reduce Legionella risk; an installer can check the thermostat and scald protection.

Confirm the actual off-peak switching times and which circuits are connected to each MPAN with Octopus or a qualified electrician.
