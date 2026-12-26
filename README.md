# Notion / Airtable Travel Planner Template (with real climate data)

![WorldWeatherWeb](https://img.shields.io/badge/WorldWeatherWeb-climate%20data-0b3d66) ![License](https://img.shields.io/badge/license-see%20LICENSE-green) ![Destinations](https://img.shields.io/badge/destinations-158-blue)

> Free travel-weather tools and climate data from [WorldWeatherWeb](https://worldweatherweb.com) · [WordPress plugin](https://wordpress.org/plugins/worldweatherweb-climate-widget/) · [Widget picker](https://worldweatherweb.com/widget/)


Plan trips in Notion or Airtable with the weather already filled in.
Instead of an empty template, every sample row carries **real monthly
climate normals** — average high/low, rainfall, rainy days, humidity,
sunshine hours and a 1–10 comfort score — for that destination and month,
compiled by [WorldWeatherWeb](https://worldweatherweb.com) from NASA POWER and Meteostat.

## Files

| File | What it is |
|---|---|
| `notion-travel-planner.csv` | Notion-ready planner with 12 sample trips (Bali honeymoon in June, Kyoto in May, Reykjavik in February…) |
| `notion-travel-planner-blank.csv` | Same columns, no rows |
| `airtable-travel-planner.csv` | Airtable-ready version (plain-ASCII field names), same 12 sample trips |
| `airtable-travel-planner-blank.csv` | Same columns, no rows |
| `climate-reference-158-destinations.csv` | Reference table: all 158 destinations × 12 months (1,896 rows) to import alongside and look values up from |
| `NOTION-IMPORT.md` | Step-by-step Notion import + property types + verdict formula |
| `AIRTABLE-IMPORT.md` | Step-by-step Airtable import + field types + verdict formula |

## Columns

Trip, Destination, Country, Month, Status (Idea/Planned/Booked/Done),
Start/End date, Avg high/low (°C and °F), Rain (mm), Rainy days,
Humidity (%), Sunshine (h/day), Comfort score (1–10; method:
https://worldweatherweb.com/guides/how-our-comfort-score-works/), Weather verdict
(Excellent…Harsh), Packing notes, Climate guide URL, Notes.

The sample trips are starting points — rename, re-date or delete them.
To plan a new trip, find its destination-month in the climate reference
table, copy the climate columns across, and open the guide URL for the
full month breakdown.

Normals describe typical conditions, not a forecast. Country/US-state
rows in the reference table represent the named locality, not a national
average.

## Licence

Template structure and docs: MIT (see `LICENSE`). Climate data:
CC BY 4.0 — attribute WorldWeatherWeb, NASA POWER and Meteostat
(see `DATA-LICENSE.md`):

> WorldWeatherWeb Climate Normals, https://worldweatherweb.com — underlying data NASA POWER and Meteostat, CC BY 4.0.

## Links

- Destination climate guides: https://worldweatherweb.com
- WordPress plugin (climate widget for your own site): https://wordpress.org/plugins/worldweatherweb-climate-widget/
- Comfort-score method: https://worldweatherweb.com/guides/how-our-comfort-score-works/