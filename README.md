# EU packaging waste vs the 2025 recycling targets: an Excel dashboard

The EU wants 65% of all packaging waste recycled by 2025. How close are the member states, and which materials are lagging? I explored 10 years of Eurostat data (2014–2023) and built an interactive Excel dashboard with pivot tables, charts and a year slicer.

![Recycling rate by EU member state in 2023, with the 65% target](images/dashboard_countries_2023.jpg)

🎥 [Watch the 1-minute dashboard walkthrough](video/eu_packaging_dashboard_walkthrough.mp4)

## Key findings

1. **The EU as a whole has passed the 2025 target, but only about half the countries have.** The EU-27 recycled 67.4% of its packaging in 2023. 12 of the 23 member states with 2023 data are above 65%.
2. **Plastic is the only material below its 2025 target**, at 41.7% against 50%. Paper and cardboard (87.0%), metal (77.2%), glass (74.9%) and wood (37.7% against 25%) are all above theirs.
3. **Sweden dipped, then recovered.** Its recycling rate fell from 71.7% in 2017 to 65.0% in 2018, right at the target line, and down to 59.6% in 2021, before rising to 68.5% in 2023.
4. **Read the dip with care.** Most of Sweden's material-level rates are flagged with breaks in series in 2020–2021, when new EU calculation rules started. So part of the dip may come from method changes rather than less recycling.

![EU-27 recycling rate by material in 2023, against the 2025 targets](images/dashboard_materials.jpg)

![Recycling rate 2014–2023 for the EU-27, Sweden, Belgium and Romania](images/dashboard_trend_sweden.jpg)

## What I did

1. **Downloaded** packaging waste by waste management operation (`env_waspac`) from Eurostat for 2014–2023
2. **Reshaped the data.** The original download stacked 36 blocks (6 materials × 2 operations × 3 units) with years as columns. I unpivoted them into one row per country, year, material, operation and unit, about 9,600 rows.
3. **Kept the data quality flags** (break in series, estimated, provisional, definition differs) next to each value, and left missing values blank rather than as zero
4. **Built pivot tables** by country, by material and over time, and added the 2025 targets
5. **Built the dashboard:** recycling rate by country with the 65% target line and Sweden highlighted, rate by material against each target, and a 10-year trend, all linked to a year slicer

## Files

| File | What it is |
|---|---|
| `data/eu_packaging_waste_dashboard.xlsx` | My workbook: the cleaned data, pivot tables, the dashboard with its slicer, and notes |
| `data/eurostat_env_waspac_raw.xlsx` | The original Eurostat download, before cleaning |
| `video/eu_packaging_dashboard_walkthrough.mp4` | A 1-minute walkthrough of the dashboard |
| `images/` | Screenshots of the dashboard |

Open the workbook in Excel to use the slicer. GitHub can't preview `.xlsx` files, so download it first.

## Data source

Eurostat, *Packaging waste by waste management operations* (`env_waspac`), extracted 12 October 2026 (data last updated 11 May 2026). Recycling rates use the calculation method for the 2025 targets. EU targets come from Directive 94/62/EC as amended by Directive (EU) 2018/852: 65% of all packaging by 2025 and 70% by 2030.

## Limitations

- No 2023 data for Bulgaria, Croatia, Hungary and Poland, so they are missing from the country comparison
- Breaks in series and changed definitions mean some year-to-year changes are partly about method, not performance
- The metal target shown is the one for ferrous metals (70%); the target for aluminium is 50%
- The 2025 targets apply to 2025 data, so 2023 shows the direction of travel, not whether a country will meet them

## Tools

Excel (data reshaping, pivot tables, pivot charts, slicers) · Eurostat

---

*A self-directed learning project by Sumera Sulaiman S, MSc Science for Sustainable Development, Linköping University.*
