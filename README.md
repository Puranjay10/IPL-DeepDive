# IPLytics — IPL Analytics & Intelligence Dashboard

**IPLytics** is an end-to-end cricket analytics project focused on exploring Indian Premier League (IPL) match data through Python, MySQL, and Power BI.

The project transforms ball-by-ball cricket data into structured analytical datasets and interactive dashboards, providing insights into batting and bowling performance, player matchups, team performance, and venue trends.

## Live Dashboard

**[Explore the IPLytics Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMjQwZDRiMmMtNjg1Mi00ODVjLWE5NDUtOWQwNTk2MTg2MGEyIiwidCI6IjU3NTM3Yjk2LTYyY2YtNGQ2MC05NmQ3LWM2NmQzYWJjYmFlMyJ9&pageName=07b995dc1259b1cf761c)**

## Project Highlights

- Processed **295,732 ball-by-ball delivery records**.
- Covered **1,243 IPL matches** and **19 teams**.
- Analyzed data involving **738 batters** and **577 bowlers**.
- Built a MySQL database containing 9 analytical tables and approximately 414,923 records across those tables.
- Developed a multi-page Power BI dashboard for interactive cricket analysis.
- Explored player-level matchups, bowling styles, batting phases, and team and venue performance.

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

## Dashboard Pages

The Power BI report contains seven analytical pages:

1. **IPL Analytics Overview** — High-level overview of IPL performance and key statistics.
2. **Batting Intelligence** — Batter performance, scoring patterns, and batting metrics.
3. **Bowling Intelligence** — Bowling performance, wickets, economy, and related metrics.
4. **Matchup Intelligence** — Player-level batting and bowling matchup analysis.
5. **Team & Venue Intelligence** — Team performance, win percentages, and venue-based trends.
6. **Batting vs Bowling Styles** — Batter performance against different bowling styles.
7. **Bowling vs Batter Hand** — Bowling performance against left-handed and right-handed batters.

## Data Pipeline

The project follows a data-processing workflow:

1. **Data ingestion:** Collect and organize IPL match and ball-by-ball data.
2. **Data processing:** Use Python and Pandas to clean, transform, and aggregate delivery-level records.
3. **Database storage:** Structure the processed datasets into analytical tables in MySQL.
4. **Data modeling:** Connect MySQL data to Power BI and establish the semantic model and relationships.
5. **Visualization:** Build interactive dashboards to explore performance trends and cricket matchups.

## Repository Structure

```text
IPLytics/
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

- Format: JSON
- Usage: Ball-by-ball analysis, batting and bowling statistics, team performance, venue analysis, and player matchups.
- Licence: [Open Data Commons Attribution License (ODC-By 1.0)](https://opendatacommons.org/licenses/by/1.0/).

The processed datasets, analytical tables, and dashboard visualizations are derived from this original match data.

**Attribution:** Match data provided by [Cricsheet](https://cricsheet.org/), licensed under ODC-By 1.0.

### 2. Player Metadata
Player metadata was obtained from the [`mavaali/cricket-mcp`](https://github.com/mavaali/cricket-mcp) repository.

The metadata was used to enrich player records with attributes such as batting style, bowling style, playing role, and player identifiers.

The original metadata file is retained locally as `data/reference/player_meta_cricketdata.csv`.


## Author

**Puranjay Kapoor**  
B.Tech Computer Science and Engineering  

[GitHub](https://github.com/) · [LinkedIn](https://www.linkedin.com/in/puranjay-kapoor-06a3a52ab/)
