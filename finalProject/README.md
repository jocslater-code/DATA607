# What Witnesses Say, and When They Say It

**DATA 607 Final Project · Jocelyn Slater**

This project builds on my DATA 606 project, which found no relationship between UFO reports and meteorite falls. Here I focus on U.S. reports to the National UFO Reporting Center (NUFORC) from 1990 to 2021 and ask:

1. **Sentiment:** What is the tone of the written accounts, and has it changed over time?
2. **Location and date:** Which states, seasons, weekdays and holidays have more reports than expected?
3. **Weather:** Do cloud cover, rain, temperature and wind affect how many sightings are reported, or how they're described?

## Files

| Path | Description |
|---|---|
| `Data607_FinalProject_JSlater.qmd` | Quarto source with all code and writing |
| `Data607_FinalProject_JSlater.html` | Rendered report (self-contained; download and open in a browser) |
| `data/nuforc_parts/` | NUFORC reports CSV split into five parts (< 50 MB each) to fit GitHub's file-size limit |
| `data/apportionment.csv` | U.S. Census state population by decade |
| `data/state-areas.csv` | State land areas |
| `data/state_weather_locations.csv` | Cached Open-Meteo geocoding results (one representative city per state) |
| `data/nasa_power_daily_by_state.csv` | Cached NASA POWER daily weather, 1990–2021 |
| `Data606_FinalProject_JSlater.Rmd` / `.pdf` | The earlier DATA 606 project this one builds on |

## Data sources

| Source | What it provides | How it was acquired |
|---|---|---|
| [NUFORC reports, Kaggle mirror](https://www.kaggle.com/datasets/thedevastator/uncovering-mysterious-unexplained-ufo-sightings) (scraped Dec 2022) | 138,018 reports with date/time, location, shape, duration and full text | CSV download |
| [U.S. Census Bureau apportionment data](https://www.census.gov/data/tables/time-series/dec/apportionment-data-text.html) | State resident population, 1910–2020 | CSV download |
| [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api) | Latitude and longitude for each state's top-reporting cities | REST API (no key needed) |
| [NASA POWER Daily API](https://power.larc.nasa.gov/) | Daily cloud cover, precipitation, temperature, wind and humidity | REST API (no key needed) |

## Methods

- **Cleaning:** sighting dates are parsed from the report metadata, then the data is filtered to the 50 U.S. states and 1990–2021 and duplicates are removed, leaving 112,084 reports.
- **Text analysis:** reports are tokenized with `tidytext`, and distinctive vocabulary by era is identified with TF-IDF.
- **Sentiment:** reports are scored with the Bing, AFINN and NRC lexicons, after removing words whose sentiment is misleading in sighting descriptions (e.g. "object", "bright", "light").
- **Count model:** daily report counts for each state (584,400 state-days) are modeled with negative binomial regression. The model includes a population offset; fixed effects for state, year, month, weekday and holidays; and weather. Drop-one AIC comparisons rank how much each group of factors matters.

## Key findings

- **Tone:** about half of accounts score as neutral. Among the rest, negative outnumbers positive, driven mostly by words of puzzlement (*strange*, *odd*, *weird*) rather than fear. Average tone has been flat since 1997.
- **Vocabulary:** the distinctive words follow the technology of each era: Hale-Bopp and Iridium flares, then sky lanterns, drones and Starlink.
- **What drives counts:** after the year trend and state, weather is the strongest factor. Each additional 10 points of cloud cover means about 7% fewer reports, and rainy days have about 15% fewer.
- **Dates:** July 4th has about 5× the expected number of reports, New Year's about 2.6×, and Saturdays about 40% more than Mondays.
- **Weather and tone:** reports from cloudier days read slightly more negative, but weather explains only about 1% of the variation in sentiment.

## Reproducing the report

1. Install R (≥ 4.3) and RStudio, which includes Quarto.
2. Install the packages:

   ```r
   install.packages(c("tidyverse", "lubridate", "tidytext", "textdata", "httr2",
                      "jsonlite", "MASS", "broom", "usmap", "patchwork",
                      "scales", "knitr", "kableExtra"))
   ```

3. Download the AFINN and NRC lexicons once in the R console. `textdata` asks you to accept their licenses interactively, so this can't happen during a render:

   ```r
   tidytext::get_sentiments("afinn")
   tidytext::get_sentiments("nrc")
   ```

4. Open `Data607_FinalProject_JSlater.qmd` in RStudio and click **Render**. With the cached API files in `data/`, a render takes about 4 minutes.

   To pull fresh data from the APIs instead, delete `data/state_weather_locations.csv` and `data/nasa_power_daily_by_state.csv` before rendering. The NASA POWER download makes one request per state and takes several minutes.

## Data notice

The NUFORC reports are the property of the [National UFO Reporting Center](https://nuforc.org/). The copy here comes from a publicly available Kaggle mirror and is included only so this class project can be reproduced. It is not for redistribution or other uses. Please contact NUFORC directly for current or complete data.
