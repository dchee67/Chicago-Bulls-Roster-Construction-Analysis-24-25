# NBA Player Archetype Analysis & Roster Construction

A player evaluation analysis of the 2024–25 NBA season using play-by-play and box score data. This project applies unsupervised machine learning and the Four Factors framework to classify NBA players into archetypes and assess team roster construction relative to league-wide distributions.

---

## Overview

This project addresses two related questions:

1. **What types of players exist in the NBA?** — Using k-means clustering on per-36 minute statistics to identify distinct player archetypes across the league.
2. **How does a specific team's roster compare?** — Mapping a team's players into the league-wide archetype space to surface roster composition patterns and gaps.

The Chicago Bulls are used as the primary case study, with comparisons drawn against league averages and top-performing teams.

---

## Data

- **Source:** [`hoopR`](https://hoopr.sportsdataverse.org/) R package — NBA player and team box score data
- **Season:** 2024–25 NBA Regular Season
- **Player dataset:** All rostered players with sufficient minutes played
- **Team dataset:** Game-level Four Factors metrics for all 30 NBA teams

Raw data is not included in this repo. To reproduce, run the `.Rmd` file with `hoopR` installed.

---

## Methodology

### Part 1 — Four Factors Analysis
The [Four Factors framework](https://www.basketball-reference.com/about/factors.html) (developed by Dean Oliver) identifies the key drivers of winning in basketball:

| Factor | Metric | Direction |
|--------|--------|-----------|
| Shooting | Effective Field Goal % (eFG%) | Higher is better |
| Turnovers | Turnover Rate (TOV%) | Lower is better |
| Rebounding | Offensive Rebound % (OREB%) | Higher is better |
| Free Throws | Free Throw Rate (FTR) | Higher is better |

Team-level logistic regression models the relationship between these factors and win probability, with league average benchmarks computed for comparison.

### Part 2 — Player Archetype Clustering
K-means clustering (k=4) is applied to per-36 minute player statistics:

**Features used:**
- Points, rebounds, assists, steals, blocks, turnovers per 36 minutes
- Effective Field Goal %, 3-point attempt rate, free throw rate
- Start percentage (role indicator)

**Archetypes identified:**

| Cluster | Archetype |
|---------|-----------|
| 1 | Role Players |
| 2 | Playmaking Guards |
| 3 | Interior Bigs |
| 4 | Scoring Creators |

---

## Visualizations

All figures are saved in the `Figures/` directory:

| Figure | Description |
|--------|-------------|
| `NBA Player Archetypes (2024-25 Regular Season).png` | League-wide cluster plot (assists vs eFG%) |
| `Chicago Bulls Players in NBA Archetype Space.png` | Bulls players mapped against league clusters |
| `Chicago Player Archetype Distribution vs League.png` | Bulls archetype counts vs league average |
| `Chicago vs League Average Four Factors.png` | Dumbbell chart comparing Bulls Four Factors to league |
| `CHI Effective Field Goal Percent vs NBA Distribution.png` | eFG% distribution with Bulls marker |
| `CHI Free Throw Rate vs NBA Distribution.png` | FTR distribution with Bulls marker |
| `CHI Offensive Rebound Rate vs NBA Distribution.png` | OREB% distribution with Bulls marker |
| `CHI Turnover Rate vs NBA Distribution.png` | TOV% distribution with Bulls marker |
| `Standardized Logistic Regression Coefficients.png` | Feature importance from win probability model |

---

## Project Structure

```
nba-player-archetype-analysis/
├── chee_player_categorization_assignment.Rmd    # Full analysis code
├── chee_player_categorization_assignment_report.pdf  # Written report
├── Figures/                                     # All output visualizations
│   ├── NBA Player Archetypes (2024-25 Regular Season).png
│   ├── Chicago Bulls Players in NBA Archetype Space.png
│   ├── Chicago Player Archetype Distribution vs League.png
│   ├── Chicago vs League Average Four Factors.png
│   ├── CHI Effective Field Goal Percent vs NBA Distribution.png
│   ├── CHI Free Throw Rate vs NBA Distribution.png
│   ├── CHI Offensive Rebound Rate vs NBA Distribution.png
│   ├── CHI Turnover Rate vs NBA Distribution.png
│   └── Standardized Logistic Regression Coefficients.png
└── README.md
```

---

## How to Run

1. Install required R packages:
```r
install.packages(c("dplyr", "ggplot2", "tidyr", "scales", "hoopR",
                   "teamcolors", "janitor", "stringr", "ggrepel", "ISAR"))
```

2. Open and knit `chee_player_categorization_assignment.Rmd` in RStudio.

---

## Key Technical Features

- **Data ingestion** via `hoopR` API with multi-table joins across game, advanced, and Four Factors datasets
- **Feature engineering:** per-36 minute rate statistics, shooting efficiency metrics, role indicators
- **K-means clustering** with standardized features and cluster profile summarization
- **Logistic regression** for win probability modeling using Four Factors
- **Visualizations** built in ggplot2 including dumbbell charts, cluster ellipses with ggrepel labels, and distribution overlays

---

## Built With

- R, ggplot2, dplyr, hoopR, ggrepel, ISAR, teamcolors
- Northwestern University — MSDS 455: Sports Performance Analytics
