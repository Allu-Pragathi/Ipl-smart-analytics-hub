# IPL Smart Analytics Hub

An end-to-end analytics portfolio project using MySQL 8 and Power BI to explore IPL matches and ball-by-ball data from 2008–2020. The repository contains a relational schema, CSV loading and cleaning scripts, analytical SQL views, advanced queries, and four Power BI reports.

## Project at a glance

The analysis covers season trends, team records, batting and bowling performance, toss outcomes, venues, and selected head-to-head comparisons.

**Tools:** MySQL 8, MySQL Workbench, Power BI Desktop  
**Dataset:** IPL Complete Dataset 2008–2020 on [Kaggle](https://www.kaggle.com/datasets/patrickb1912/ipl-complete-dataset-20082020)  
**Source files:** `matches.csv` and `deliveries.csv` (download separately; they are not included in this repository).

## Data workflow

The SQL scripts take the source CSVs from local files through MySQL cleaning and analysis. Power BI connects to the resulting MySQL database.

```mermaid
flowchart LR
    A[matches.csv] --> C[Load into MySQL]
    B[deliveries.csv] --> C
    C --> D[Run data quality checks]
    D --> E[Standardize team names and fill selected missing cities]
    E --> F[Create analytical views]
    E --> G[Run advanced SQL analyses]
    F --> H[Connect Power BI reports]
    G --> H
```

## Analysis lineage

The match table provides season, team, toss, result, and venue context. Ball-by-ball deliveries provide player and innings detail; joining both tables enables season and match-level analysis.

```mermaid
flowchart TD
    M[matches: one row per match]
    D[deliveries: one row per recorded ball]
    M --> S[Season and team records]
    M --> T[Toss and match outcomes]
    M --> V[Venue comparisons]
    D --> B[Batting runs, boundaries, strike rate]
    D --> W[Bowling wickets, legal balls, economy]
    M --> J[Join on match_id]
    D --> J
    J --> X[Season rankings and match-by-match cumulative runs]
    S --> P[Season Overview report]
    T --> P
    V --> R[Venue and Team report]
    B --> Q[Batting Analysis report]
    W --> U[Bowling Analysis report]
    X --> P
```

## Repository contents

```text
Power BI/
  Batting_Analysis.pbix
  Bowling_Analysis.pbix
  Venue_Team_analysis.pbix
  season_overview.pbix
SQl/
  step1_create_schema.sql
  step2_load_data.sql
  step3_data_cleaning.sql
  step4_create_views.sql
  step5_advanced_analytics.sql
Screen Shots/
  Batting_Analysis.png
  Bowling_Analysis.png
  Season_Overview.png
  Venue & Team Analysis.png
README.md
```

The folder names and capitalization above match the repository.

## Set up and run

### Requirements

- MySQL 8.0 or later
- MySQL Workbench or another MySQL client
- Power BI Desktop
- The two CSV files downloaded from the Kaggle dataset

### 1. Create the database and tables

Open and run `SQl/step1_create_schema.sql`.

### 2. Load the source CSVs

In `SQl/step2_load_data.sql`, update both `LOAD DATA LOCAL INFILE` paths to the locations of your downloaded files. Enable local infile loading in your MySQL client and server settings if required, then run the script. It prints row counts for both tables.

### 3. Clean and standardize

Run `SQl/step3_data_cleaning.sql`. This script reports basic quality checks, standardizes historical team names, fills selected missing city values from venue names, and checks the result.

### 4. Build analytical views

Run `SQl/step4_create_views.sql` to create views for season summaries, team records, batting and bowling stats, venues, season batting rankings, and toss outcomes.

### 5. Run the analysis queries

Run `SQl/step5_advanced_analytics.sql` for top run scorers and wicket takers, a match-by-match cumulative run query for the 2019 season, phase-of-innings totals, MI–CSK head-to-head results, player-of-the-match rankings, and season win methods.

### 6. Open a Power BI report

Open one of the `.pbix` files in `Power BI/`. If Power BI requests credentials or cannot find the source, reconnect it to the MySQL database created above.

## Power BI reports

| Report | Focus |
|---|---|
| `season_overview.pbix` | Season trends, match outcomes, team leaderboard |
| `Batting_Analysis.pbix` | Runs, strike rates, boundaries, batting rankings |
| `Bowling_Analysis.pbix` | Wickets, economy, bowling rankings |
| `Venue_Team_analysis.pbix` | Team and venue comparisons |

Dashboard screenshots are available in `Screen Shots/`.

## Metric definitions

- **Runs scored by a batter:** sum of `batsman_runs`; batter boundaries count deliveries where the batter scored exactly four or six runs.
- **Batting strike rate:** batter runs per 100 balls faced. Wides are excluded from balls faced; no-balls count as a ball faced.
- **Batter dismissals:** count only deliveries where `player_dismissed` equals the batter.
- **Bowler wickets:** wickets credited to the bowler; run outs, retired hurt, retired out, and obstructing the field are excluded.
- **Legal balls and overs:** wides and no-balls do not count as legal balls. Overs are shown in cricket notation (for example, 3.4 means 3 overs and 4 balls), and economy is runs conceded per six legal balls.
- **Bowler runs conceded:** total delivery runs excluding byes, leg-byes, and penalty extras.
- **Team win percentage:** wins divided by matches with a result; no-result matches are excluded from the denominator. Ties remain in the denominator and are not counted as wins.
- **Venue average total runs:** average of the total runs recorded across both innings for matches at that venue. Interpret this alongside match format, season, and innings completeness.

The SQL files implement these definitions. In particular, the Orange Cap cumulative query is at match grain, so matches played on the same date are not merged together.

## Interpretation notes

This is a descriptive analysis of historical seasons, not a forecast or causal study. Team names are standardized across franchise renames to make longitudinal comparisons possible; that convention can combine results from different franchise eras. Venue scoring and toss outcomes are affected by season, match format, conditions, and team composition. Validate any dashboard headline against the source rows and relevant filters before using it as a decision claim.

## Author

**Allu Pragathi** · [LinkedIn](https://www.linkedin.com/in/allu-pragathi-0a3362259/)
