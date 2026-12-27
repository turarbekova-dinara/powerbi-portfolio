# 05 — Final Project: What Makes a Spotify Hit? 🎧

An interactive Power BI report built on the **Most Streamed Spotify Songs 2023** dataset ([Kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/top-spotify-songs-2023), 953 songs, 24 columns). The report looks at whether hits are driven by how a song sounds, or by where and how it is released.

![What Makes a Spotify Hit?](screenshots/01_what_makes_a_hit.png)

## Key insights
1. **Playlists drive streams, not sound.** Spotify playlist count has a strong correlation with streams (r = 0.81). Danceability, energy and BPM show almost none (≈ 0).
2. **Old hits keep winning.** Songs released before 2020 average about 1.18bn streams. Songs from 2023 average about 147M. The 151 songs from the 2010s generated 178bn streams.
3. **Solo beats collaboration.** Solo songs average 551M streams vs 421M for collaborations (+31%) and make up 67% of all streams.
4. **Quality over quantity.** Taylor Swift has the most songs (36) but averages 401M per song. Arctic Monkeys average 1.39bn from just 4 songs. Major-key songs average 10% more streams than minor-key songs.

**Recommendations:** invest in playlist placement before release · release fewer, stronger songs · use collaborations strategically · promote catalog hits.
**Limitations:** the dataset contains only the top songs of 2023 (survivorship bias), and correlation is not causation. Songs released before 2000 are excluded, since Spotify launched in 2008.

## ETL & the AI-injected data issue
As required, an AI tool was used to deliberately damage the dataset (see [`data/injected_issues_log.txt`](data/injected_issues_log.txt)):

| Issue | Example | Fix in Power Query |
|---|---|---|
| Inconsistent artist casing | `taylor swift`, `TAYLOR SWIFT`, ` Taylor Swift ` | Trim + Replace Values |
| Trailing spaces | `the weeknd ` | Trim + Replace Values |
| Danceability × 10 | 74 → 740 | Conditional column: values above 100 divided by 10 |
| 12 duplicated rows | 965 rows instead of 953 | Remove Duplicates |

Other cleaning steps: removed a text value in `streams`, filled missing values, fixed broken encoding, and built a `release_date` column.

![Power Query applied steps](screenshots/10_power_query_applied_steps.png)

## Data model & DAX
A star schema: **FactSongs** with **DimArtist** and **DimDate**, plus a separate `_Measures` table.

![Model](screenshots/09_model_view.png)

Main measures: Total Streams, Song Count, Avg Streams per Song, Billion Club Songs, % of Total Streams (`ALLSELECTED`), Top Song (`TOPN` + `CONCATENATEX`), Artist Rank (`RANKX`), a dynamic Chart Title (`SWITCH` on the field parameter), and Streams Color for conditional formatting.

## Required features
| Feature | Where |
|---|---|
| **Field parameter** | *Metric Selector* switches the main chart between Total Streams, Playlists, Charts and Song Count |
| **Report page tooltip** | *Artist Tooltip* shows the artist, total streams, top song and a mini chart on hover |
| **Drill-down / drill-up** | Release Year → Month on the streams chart |
| **Drill-through** | Any artist → *Artist Profile* page (rank, KPIs, all songs, audio profile) |
| **Bookmarks** | Table View / Chart View buttons |
| **Conditional formatting** | Data bars and measure-driven colours in the Top 15 artists matrix |
| **Slicers** | Release Year, Song Type, Search artist |

## Report pages

**What Drives Streams?**
![What Drives Streams](screenshots/02_what_drives_streams.png)

**Artist Explorer**: all 418 artists, with search
![Artist Explorer](screenshots/03_artist_explorer.png)

**Report page tooltip**
![Tooltip](screenshots/08_report_page_tooltip.png)

**Drill-through → Artist Profile**
![Drill through](screenshots/06_drill_through_menu.png)
![Artist profile: The Weeknd](screenshots/05_artist_profile_the_weeknd.png)
![Artist profile: Bad Bunny](screenshots/07_artist_profile_bad_bunny.png)

**Key Insights & Recommendations**
![Key insights](screenshots/04_key_insights.png)

## Files
- `Spotify_Final_Project.pbix`: the report
- `Spotify_Dark_Theme.json`: custom theme in Spotify colours
- `data/spotify-2023.csv`: original dataset
- `data/spotify-2023-dirty.csv`: dataset with the AI-injected issues, which the report uses as its source
- `data/injected_issues_log.txt`: list of the injected issues
