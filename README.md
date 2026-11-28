# NBA Player Usage Analysis

## Overview
What determines how much an NBA player actually gets used? Coaches decide who starts, who closes games, and who gets the ball, but those decisions are rarely explained with numbers. This project uses 18 seasons of NBA player statistics (2000–2017) to find which metrics are most closely related to player utilization.

**Research question:** *Which metrics or variables are most relevant to how much an NBA player is utilized in games?*

Utilization is measured two ways:
- **Minutes per game (MPG)**: total minutes divided by games played (an engineered feature)
- **Usage rate (USG%)**: the share of team plays a player finishes while on the court

## Data
| Source | Description | Size |
|:---|:---|:---|
| `Seasons_Stats.csv` (primary) | Season-by-season box score and advanced stats (PER, TS%, USG%, Win Shares, BPM, VORP, etc.) for every NBA player, 1950–2017 | ~24,700 player-seasons |
| `Players.csv` (secondary) | Biographical information: height, weight, college, birth state | ~3,900 players |

The primary and secondary datasets come from Kaggle and were originally compiled from NBA statistics. Each row in the primary dataset represents one player on one team in one season, so players traded mid-season appear more than once.

## Methodology

### 1. Data Wrangling
- **Filtered to the modern era (2000–2017).** Many advanced stats were not tracked in early decades, so the analysis keeps only seasons where every variable is populated. This still leaves thousands of player-seasons.
- **Removed empty placeholder columns** and **joined** season stats to player bios on player name with an inner join.
- **Engineered features:** minutes per game (`MP / G`) and a domestic vs. international flag, which compares `birth_state` against the 50 U.S. states.
- **Wrote a reusable binning function** (`split_variable_into_groups`) that splits any numeric variable into labeled ranges at a chosen interval. It is used to create age groups (4-year bins) and height groups (10 cm bins).

### 2. Exploratory Analysis & Visualization (ggplot2)
| Question | Chart |
|:---|:---|
| Do players who contribute to wins get more minutes? | Win Shares vs. MPG scatter plot with trend line |
| How does usage change as players age? | Average usage rate by age group (bar chart) |
| Does on-court impact drive minutes, and does height change that? | Box Plus-Minus vs. MPG, colored by height range with a fitted line for each group |
| Do coaches treat international players differently? | MPG density plots, USA vs. international (faceted) |

## Key Findings
- **Advanced impact metrics are the strongest signals.** Win Shares and Box Plus-Minus (BPM) have the clearest positive relationship with minutes per game. That makes sense, since both are designed to measure how much a player helps his team win.
- **Usage declines with age.** Average usage rate falls steadily across older age brackets, consistent with coaches managing workload for veterans.
- **Taller players play slightly fewer minutes.** At the same BPM, the tallest height groups average somewhat fewer minutes, likely reflecting the physical demands of running the floor.
- **Nationality makes no visible difference.** The minutes-per-game distributions for U.S.-born and international players are essentially the same.

## Challenges
- **Inconsistent historical data:** the raw dataset spans more than 70 years, and key advanced stats are missing for early seasons. Limiting the analysis to 2000–2017 balanced sample size against data completeness.
- **Repeated binning logic:** grouping age and height by hand was error-prone, so I wrote a parameterized function to do it consistently.

## Technologies Used
- **R** and **R Markdown**
- **dplyr** for filtering, joining, grouping, and summarizing
- **ggplot2** for visualization
- **janitor** and **lubridate** for data cleaning

## Project Structure
```
├── Final Project Report/
│   ├── FinalProjectReport.Rmd   # Full analysis: wrangling, visualizations, conclusions
│   ├── FinalProjectReport.pdf   # Rendered report
│   ├── Seasons_Stats.csv        # Primary dataset
│   └── Players.csv              # Secondary dataset (player bios)
├── preliminary_EDA.Rmd / .pdf   # Initial data exploration
├── finalpresentation.Rmd        # Presentation notebook
└── presentation_RyanStefanic.pdf # Slide presentation
```

## How to Run
1. Install R (and optionally RStudio), then install the packages:
   ```r
   install.packages(c("ggplot2", "dplyr", "janitor", "lubridate"))
   ```
   The report also loads `esquisse` and `dcData`, but the analysis doesn't use them. You can install them or remove those `library()` lines.
2. Open `Final Project Report/FinalProjectReport.Rmd` and click **Knit** to reproduce the report. The CSVs are in the same folder, so no path changes are needed.

The rendered results are also available in `Final Project Report/FinalProjectReport.pdf`.
