# India FinTech Power BI Dashboard

A Power BI project (PBIP) telling the story of Indian fintech startups. Group C12 project for Data Visualisation and Storytelling, SPJIMR PGPM. The CSV files are in `data/`.

# How to open this project

1. Install Power BI Desktop (June 2025 or newer). In **File > Options > Preview features**, tick **Power BI Project (.pbip) save option** and **Store reports using enhanced metadata format (PBIR)**, then restart.
2. Double-click `C12_Group_Assignment.pbip`.
3. If the data fails to load: **Home > Transform data > Edit parameters**, set `DataFolder` to the folder that holds the three CSVs (keep the trailing `\`), then **Refresh**.
4. **File > Save as** a normal `.pbix` if you want a single file to share.

# Story pages (left to right)

| # | Page | Notes |
|---|------|-------|
| 1 | Page 1 (cover) | your original, plus a "Start the story" button |
| 2 | The Landscape | your original |
| 3 | Follow the Money | your original ("47%" text corrected to 50%) |
| 4 | The Startup Funnel | funnel, unicorn table with green/red profit colours |
| 5 | The Profitability Reality | stacked bar, scatter with break-even line |
| 6 | Winners vs Casualties | four outcome charts in one consistent order |
| 7 | Who Builds Winners | serial founders vs outcome, founder-role matrix |
| 8 | Sector Scorecard | two matrices (sub-sector metrics, city by outcome) |
| 9 | Growth Trajectory | revenue 2022-2025 |
| 10 | Teams and Jobs | like-for-like headcount trend, revenue per employee, team size vs profit |
| 11 | The Verdict | eight findings |

Every story page has **Back / Next** buttons top right. Pages 4-6 share a synced Sub-Sector slicer and a live "selection summary".

# Drill-through and tooltips (hidden pages)

- **Sub-Sector Deep Dive**, **City Deep Dive**, **Company Profile**: in Desktop, right-click a sub-sector, city or company name (for example in the unicorn table, scatter, top-employer bar or either matrix) > **Drill through**. In presentation mode the same right-click works. Each page has a Back button.
- **Insight Tooltip**: hover a bar on pages 4, 5, 6, 7, 8 or 10 for count, funding, profitable share and average score.

# Model notes

- Relationships match your .pbix: `Founders_Clean[Domain]` and `Trends_5Year[Domain]` point to `Companies_Clean[Domain]`.
- `Trends_5Year.csv` includes the `Domain` column your model expects.
- Original 7 measures keep their exact DAX; new measures sit in `ALL_measures`.
- Calculated columns used for sorting: `Funnel_Stage` (by `Stage_Order`), `Outcome_Label` (by `Outcome_Rank`), `Team_Size_Band` (by `Team_Size_Order`). Do not set the original text columns to sort by columns derived from themselves (circular).
- "LFL" (like-for-like) measures use only companies that report both headcount and revenue in 2022 and 2025, so growth is not inflated by more companies reporting.
- Theme: `FinTechStory` (registered custom theme) replaces Frontier.

# Known quirks

- Your original pages 2 and 3 have a few overlapping visuals (line chart over treemap, callout over funnel). They were left untouched.
- The Is_Profitable colouring and the scatter break-even line were written by hand from the file format; if either does not show, set it in the Format / Analytics pane (30 seconds).
