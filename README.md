# Airline Operations & Flight Performance Dashboard (Power BI)

Interactive Power BI report on **1.04M+ US flight records**: how many flights left on time, who was delayed, and why flights were cancelled.

| 1.04M+ | 14 | 322 | 56% / 40% / 4% |
|:---:|:---:|:---:|:---:|
| flight records | airlines | airports | on time / delayed / cancelled |

![Operations page](Operations.png)

## What the data shows

- **Weather causes most cancellations:** about 28K of 41K cancelled flights (70%).
- **Late-arriving aircraft are the largest delay cause:** 5.2M delay minutes, against 3.1M for the air system and 0.8M for weather.
- **Southwest has the most delayed flights (99K).** It also flies the most (221K), so compare airlines by delay rate and not by count.
- **Chicago and Atlanta are the busiest cities,** with 68K and 67K flights.

## Report pages

| Page | Answers |
|---|---|
| **Flight Overview** | Where and with whom do people fly? Map by city, flights by airline, filters for airline and city |
| **Operations** | How many flights were on time, delayed or cancelled, by city, airline, reason and weekday? |
| **On-time Performance** | How do delays change by month, and what causes them? |

Two extra tooltip pages show airport and flight details on hover.

![Flight Overview](<Flight _Overview.png>)
![On-time Performance](<On-time Performance.png>)

## Data model

Star schema: `flights` as the fact table, with `airlines`, `airports`, `cancellation_codes` and `Date` as dimensions. Measures sit in their own table: total flights, on-time, delayed and cancelled counts, and the percentage of each.

![Data model](Model.png)

## Data and scope

Historical US airline operations data covering **1 January to 10 March 2015**. It is not a full year, so the report does not support seasonal conclusions.

## Tools

Power BI Desktop · Power Query · DAX · star schema modeling · Esri map visual

## Files

- `Final_Airline.pbix`: the full report, open it in Power BI Desktop
- `airlines.xlsx`: airline lookup table
- Four screenshots
