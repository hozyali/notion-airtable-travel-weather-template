# Import into Airtable

1. Download `airtable-travel-planner.csv` (12 sample trips with real
   climate data) or `airtable-travel-planner-blank.csv` (headers only).
   Field names are plain ASCII so formulas stay simple.
2. In Airtable, create a base (or open an existing one), click
   **Add or import** → **CSV file**, and select the file. Airtable creates
   a table with one record per trip and guesses field types.
3. Adjust field types to match the table below (click a field header →
   **Edit field**). In particular set Start/End date to Date, the climate
   columns to Number, and Climate guide URL to URL.
4. Optional: import `climate-reference-158-destinations.csv` as a second
   table ("Climate reference") — all 158 destinations × 12 months. Filter
   by Destination + Month to fill a new trip row, or sort by
   `Comfort score 1-10` to find a destination's best months. You can also
   link the two tables with a Linked record field if you prefer lookups
   over copied values.

## Suggested field types

| Column | Notion type | Airtable type | Notes |
|---|---|---|---|
| Trip | Title | Single line text (primary) | e.g. "Bali honeymoon" |
| Destination / Country / Month | Select | Single select | Month = January…December |
| Status | Status or Select | Single select | Idea / Planned / Booked / Done |
| Start date / End date | Date | Date | Leave blank until booked |
| Avg high/low, Rain, Rainy days, Humidity, Sunshine, Comfort score | Number | Number | Real climate normals for that destination-month |
| Weather verdict | Select or Formula | Single select or Formula | Excellent/Good/Mixed/Challenging/Harsh (see formula below) |
| Packing notes | Text | Long text | Threshold-based starter list — edit freely |
| Climate guide URL | URL | URL | Full month guide on worldweatherweb.com |
| Notes | Text | Long text | Your own planning notes |

## Optional formula: Weather verdict from Comfort score

Change `Weather verdict` to a Formula field:

```
IF({Comfort score 1-10} >= 8, "Excellent", IF({Comfort score 1-10} >= 6, "Good", IF({Comfort score 1-10} >= 4, "Mixed", IF({Comfort score 1-10} >= 2, "Challenging", "Harsh"))))
```

## Views worth adding

- **Kanban by Status** — Idea → Planned → Booked → Done.
- **Calendar by Start date** — once trips are booked.
- **Best weather first** — grid sorted by Comfort score, descending.

Data: WorldWeatherWeb Climate Normals, https://worldweatherweb.com — underlying data NASA POWER and Meteostat, CC BY 4.0. Full guides: https://worldweatherweb.com
