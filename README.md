# IPL DeepDive— IPL Analytics & Intelligence Dashboard

**IPL DeepDive** is an end-to-end cricket analytics project focused on exploring Indian Premier League (IPL) data using Python, MySQL, and Power BI.

The project transforms ball-by-ball cricket data into structured analytical datasets and interactive dashboards, providing insights into batting and bowling performance, player matchups, team performance, and venue trends.

## Live Dashboard

**[Explore the IPL DeepDive Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiYmU0OWY2Y2MtMTU5Yi00YWQ4LTk1NDYtODFmYjY5NWI2ZDA2IiwidCI6IjU3NTM3Yjk2LTYyY2YtNGQ2MC05NmQ3LWM2NmQzYWJjYmFlMyJ9&pageName=07b995dc1259b1cf761c)**

## Project Highlights

- Processed **295,732 ball-by-ball delivery records**.
- Covered **1,243 IPL matches** and **19 teams**.
- Analyzed data involving **738 batters** and **577 bowlers**.
- Built a MySQL database containing 9 analytical tables and approximately 414,923 records.
- Developed a seven-page interactive Power BI dashboard.
- Explored player-level matchups, bowling styles, batting phases, and team and venue performance.
- Built detailed batter-versus-bowling-style and bowler-versus-batter-handedness analyses.

## Dashboard Preview

IPL DeepDive goes beyond conventional cricket dashboards that primarily display scores, rankings, and basic statistics. It is designed as a multi-dimensional IPL analytics platform, with each of its seven pages exploring a distinct aspect of the game.

Rather than presenting isolated numbers, the dashboard connects player performance, batting and bowling patterns, tactical matchups, team strategies, and venue conditions to uncover deeper insights from ball-by-ball data.

Each page serves a different analytical purpose, offering a combination of performance indicators, comparative analysis, player-level breakdowns, and interactive visualizations.

### 1. IPL Analytics Overview

A high-level view of the league, bringing together key performance indicators, season trends, and overall competition insights.

<img src="docs/images/01-ipl-overview.png" alt="IPL Analytics Overview" width="700">

### 2. Batting Intelligence

Explores batting performance through run-scoring patterns, strike rates, consistency, boundary contribution, and player comparisons.

<img src="docs/images/02-batting-intelligence.png" alt="Batting Intelligence" width="700">

### 3. Bowling Intelligence

Examines bowling effectiveness through economy, wickets, averages, phase-wise performance, and bowler comparisons.

<img src="docs/images/03-bowling-intelligence.png" alt="Bowling Intelligence" width="700">

### 4. Matchup Intelligence

Investigates player-versus-player performance to understand how individual batters and bowlers perform against specific opponents.

<img src="docs/images/04-matchup-intelligence.png" alt="Matchup Intelligence" width="700">

### 5. Team & Venue Intelligence

Studies team performance, win percentages, batting-first versus chasing trends, and venue-specific scoring patterns.

<img src="docs/images/05-team-venue-intelligence.png" alt="Team and Venue Intelligence" width="700">

### 6. Batting vs Bowling Styles

Analyses batter performance against different bowling styles, including right-arm and left-arm pace, leg-spin, off-spin, left-arm orthodox, and left-arm wrist-spin.

<img src="docs/images/06-batting-vs-bowling-styles.png" alt="Batting vs Bowling Styles" width="700">

### 7. Bowling vs Batter Hand

Compares bowling performance against left-handed and right-handed batters to identify differences in bowling effectiveness.

<img src="docs/images/07-bowling-vs-batter-hand.png" alt="Bowling vs Batter Hand" width="700">

## Technology Stack

| Area | Technologies |
|---|---|
| Data processing | Python, Pandas |
| Data exploration | Jupyter Notebook |
| Database | MySQL |
| Data visualization | Microsoft Power BI |
| Data modeling | Power BI Semantic Model, DAX |
| Database connectivity | SQLAlchemy, MySQL Connector |
| Version control | Git, GitHub |

## Data Pipeline

The project follows a structured data-processing workflow:

1. **Data Ingestion:** Collect and organize IPL match and ball-by-ball data.
2. **Data Processing:** Use Python and Pandas to clean, transform, and aggregate delivery-level records.
3. **Database Storage:** Structure processed datasets into analytical tables in MySQL.
4. **Data Modeling:** Connect MySQL data to Power BI and establish the semantic model and relationships.
5. **Visualization:** Build interactive dashboards to explore performance trends and cricket matchups.

## Repository Structure

```text
IPL-DeepDive/
│
├── data/
│   ├── processed/          # Processed analytical datasets
│   └── raw/                # Raw source data (excluded from Git)
│
├── notebooks/              # Data exploration and analysis notebooks
│
├── powerbi/
│   ├── cricboard.pbip      # Power BI project
│   ├── cricboard.Report/   # Report definitions and visuals
│   └── cricboard.SemanticModel/
│                           # Semantic model and table definitions
│
├── src/                    # Python source code
├── sql/                    # SQL scripts
├── tests/                  # Project tests
├── docs/
│   └── images/             # Dashboard screenshots
│
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Python
- MySQL Server
- Jupyter Notebook
- Microsoft Power BI Desktop

### Database Configuration

The project uses environment variables for database credentials.

Create a `.env` file in the project root:

```env
DB_HOST=localhost
DB_USER=your_username
DB_PASSWORD=your_password
DB_NAME=ipl_analytics
DB_PORT=3306
```

Install the environment-variable dependency:

```bash
pip install python-dotenv
```

**Important:** Keep your `.env` file private. Never commit database credentials or other secrets to GitHub.

### Power BI Dashboard

Open `powerbi/cricboard.pbip` using Power BI Desktop to inspect the report and semantic model.

The published dashboard is also available through the live dashboard link above.

## Future Scope

- Predictive analytics for match and player performance.
- Machine learning models for match outcome prediction.
- Advanced player comparison and matchup recommendations.
- Deeper performance analysis across IPL seasons.

## Data Sources & Attribution

### 1. IPL Ball-by-Ball Match Data

The original IPL match and delivery data used in this project was obtained from [Cricsheet](https://cricsheet.org/).

- **Format:** JSON
- **Usage:** Ball-by-ball analysis, batting and bowling statistics, team performance, venue analysis, and player matchups.
- **License:** [Open Data Commons Attribution License (ODC-By 1.0)](https://opendatacommons.org/licenses/by/1.0/).

The processed datasets, analytical tables, and dashboard visualizations are derived from this original match data.

**Attribution:** Match data provided by [Cricsheet](https://cricsheet.org/), licensed under ODC-By 1.0.

### 2. Player Metadata

Player metadata was obtained from the [`mavaali/cricket-mcp`](https://github.com/mavaali/cricket-mcp) repository.

The metadata was used to enrich player records with attributes such as batting style, bowling style, playing role, and player identifiers.

The original metadata file is retained locally as `data/reference/player_meta_cricketdata.csv`.

## Author

**Puranjay Kapoor**  
B.Tech Computer Science and Engineering

[GitHub](https://github.com/Puranjay10) · [LinkedIn](https://www.linkedin.com/in/puranjay-kapoor-06a3a52ab/)
