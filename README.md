# Power BI Portfolio - Dinara Turarbekova

Power BI coursework from **"Power BI: Business Analysis" (Fall 2026, KBTU)**: four assignments built on one retail data model, plus a final project on Spotify streaming data.

![Final project: What Makes a Spotify Hit?](05-final-spotify-project/screenshots/01_what_makes_a_hit.png)

## Projects

| # | Project | Main skills |
|---|---|---|
| 01 | [Data Model Extension](01-data-model-extension/) | Power Query ETL, folder combine, Append, Merge, Unpivot, star schema |
| 02 | [Data Modeling & Measures](02-data-modeling-measures/) | Calendar table, relationships, core DAX measures, `DIVIDE()` vs `/` |
| 03 | [DAX & Sales Performance](03-dax-sales-performance/) | Time intelligence (YTD, QTD, SPLY, MoM), `CALCULATE`, `ALL`, `RANKX`, calculated columns |
| 04 | [Report Design](04-report-design/) | 4-page management report, synced slicers, report-page tooltip, page navigation |
| 05 | ⭐ [Final Project: Spotify Hits](05-final-spotify-project/) | End-to-end analysis: ETL with an AI-injected data issue, star schema, field parameter, bookmarks, drill-through, storytelling |

## Final project highlights

**Question:** what makes a song a Spotify hit?

- **Playlists drive streams, not the sound.** Playlist count correlates strongly with streams (r = 0.81). Danceability, energy and BPM show almost no correlation.
- **Old hits keep winning.** Songs released before 2020 average about 1.18bn streams. Songs from 2023 average about 147M.
- **Solo beats collaboration.** Solo songs average 551M streams, collaborations 421M.
- **Quality over quantity.** Arctic Monkeys average 1.39bn streams per song from 4 songs. Taylor Swift averages 401M from 36 songs.

➡️ [Full write-up and screenshots](05-final-spotify-project/)

## Tools
Power BI Desktop · Power Query (M) · DAX · Data modeling (star schema)

## How to open
1. Install the latest [Power BI Desktop](https://powerbi.microsoft.com/desktop/). It is free and runs on Windows only.
2. Download any `.pbix` file and open it. The data is saved inside the file, so you can explore the report without refreshing.
3. To refresh, point the data sources (*Transform data → Data source settings*) to the files in that project's `data/` folder.
