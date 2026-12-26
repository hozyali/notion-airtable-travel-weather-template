# Import into Notion

1. Download `notion-travel-planner.csv` (12 sample trips with real climate
   data) or `notion-travel-planner-blank.csv` (headers only).
2. In Notion, open the workspace/page where the planner should live and
   choose **Import** (left sidebar, or `Settings` → `Import`), then
   **CSV**, and select the file. Notion creates a database with one row
   per trip. (To add rows to an existing database instead, open it, click
   `•••` → **Merge with CSV**.)
3. Convert column types to match the table below (click a column header →
   **Edit property** → change type). `Trip` imports as the Title property.
4. Optional: import `climate-reference-158-destinations.csv` as a second
   database ("Climate reference") — all 158 destinations × 12 months — and
   look up any destination-month before adding a trip row. Filter by
   Destination + Month, or sort by Comfort score to find the best months.

## Suggested property types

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

Replace the Weather verdict column with a Formula property:

```
ifs(prop("Comfort score (1-10)") >= 8, "Excellent", prop("Comfort score (1-10)") >= 6, "Good", prop("Comfort score (1-10)") >= 4, "Mixed", prop("Comfort score (1-10)") >= 2, "Challenging", "Harsh")
```

## Views worth adding

- **Board by Status** — Idea → Planned → Booked → Done.
- **Calendar by Start date** — once trips are booked.
- **Best weather first** — table sorted by Comfort score, descending.

Data: WorldWeatherWeb Climate Normals, https://worldweatherweb.com — underlying data NASA POWER and Meteostat, CC BY 4.0. Full guides: https://worldweatherweb.com
