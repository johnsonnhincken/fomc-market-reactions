# FOMC Announcements and Market Reactions 

## Purpose
A dataset of every FOMC rate decision from February 1994 to September 2026, 
linking each decision (and its vote) to how stocks, sectors, Treasury yields, 
and the VIX moved on the first trading day on or after its announcement, so 
that investors and analysts can study how markets react to Fed decisions.

## Scope
The dataset starts in February 1994, the first FOMC decision the Fed announced 
publicly. Before that, markets learned of policy changes indirectly, so a 
same-day market reaction isn't meaningful. The dataset ends with the September 16, 2026
decision because the Fama-French market and industry return files end on September 30, 2026. 
The October 28, 2026 decision is excluded because no return data exists for it yet.

## Requirements
Built and tested with R 4.6.1 in RStudio, with Quarto. Uses the
R packages rvest, dplyr (1.1.0 or later, for join_by()), readr, httr2, jsonlite, tidyr,
and stringr. Install any missing packages once with install.packages().

You will also need a free FRED API key (https://fred.stlouisfed.org/docs/api/api_key.html).
Save it in a file named .Renviron in the project folder as FRED_API_KEY=your_key_here,
then restart R. .Renviron is listed in .gitignore, so the key is never uploaded.

The .Rproj file opens the project in RStudio, and _quarto.yml runs both scripts from the
project folder and saves rendered HTML in .rendered/.

## How to reproduce
1. Open fomc-market-reactions.Rproj in RStudio and restart R (Session → Restart R).
2. Render scripts/import.qmd. It scrapes eco3min and NBER, queries FRED, downloads the
   Fama-French files, and saves them to data/imported_data/.
3. Render scripts/cleaning.qmd. It cleans each file, saves them to data/cleaned_data/,
   and saves the final dataset to output/.

The websites update over time, so re-running import.qmd may pull newer data than the
saved snapshot.

## Dataset locations
- data/imported_data/: raw files as collected, with source files in metadata/.
- data/cleaned_data/: one cleaned CSV per source, with source files in metadata/.
- output/fomc_market_reactions.csv: the final dataset (one row per FOMC decision),
  with its source file and codebook in output/metadata/.

## Kaggle
https://www.kaggle.com/datasets/johnsonhincken/fomc-decisions-and-market-reactions-1994-2026 


