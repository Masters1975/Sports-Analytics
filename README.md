# 🏈 Sports Analytics

> Turning raw sports data into actionable insights — one dataset at a time.

---

## 📌 Overview

This repository is a personal portfolio of sports analytics projects covering the NFL, EPL, MLB, and more. Each project uses publicly available data to explore performance trends, build predictive models, and visualise findings in a clear and reproducible way.

Whether you're a fellow analyst, a recruiter, or just curious — everything here is documented to be fully reproducible from scratch.

---

## 📂 Repository Structure

```
sports-analytics/
│
├── data/                   # Raw and processed data (see Data Sources below)
├── notebooks/              # Jupyter notebooks — one per project
├── scripts/                # Reusable Python modules and helper functions
├── outputs/                # Charts, tables, and exported results
├── requirements.txt        # Python dependencies
├── .env.example            # Template for environment variables (no secrets)
├── .gitignore              # Excludes data files, credentials, and system files
└── README.md               # You are here
```

---

## 🔬 Projects

| # | Project | Sport | Description | Tools |
|---|---------|-------|-------------|-------|
| 01 | [NFL Scoring Trends](./notebooks/01_nfl_scoring_trends.ipynb) | 🏈 NFL | How has scoring evolved over the past decade? | pandas, matplotlib |
| 02 | [QB Efficiency Model](./notebooks/02_qb_efficiency.ipynb) | 🏈 NFL | Rating QB performance beyond traditional passer rating | pandas, seaborn |
| 03 | [NBA Shot Quality Analysis](./notebooks/03_nba_shot_quality.ipynb) | 🏀 NBA | Expected points vs actual output by shot zone | nba_api, plotly |
| 04 | [Win Probability Model](./notebooks/04_win_probability.ipynb) | 🏈 NFL | In-game win probability using play-by-play data | scikit-learn, nfl_data_py |

> More projects added regularly. Watch or star the repo to follow along.

---

## 📡 Data Sources

All data used in this repository is publicly available. No proprietary or licensed data is committed to this repo.

| Source | Description | Access |
|--------|-------------|--------|
| [nfl_data_py](https://github.com/nflverse/nfl_data_py) | NFL play-by-play, rosters, schedules | `pip install nfl_data_py` |
| [nba_api](https://github.com/swar/nba_api) | NBA stats, shot charts, player data | `pip install nba_api` |
| [pybaseball](https://github.com/jldbc/pybaseball) | MLB Statcast, FanGraphs, Baseball Reference | `pip install pybaseball` |
| [ESPN Unofficial API](https://site.api.espn.com/apis/site/v2/sports/) | Scores, schedules, standings | Public — no key required |
| [API-Sports](https://api-sports.io/) | Multi-sport stats and odds | Free tier available |



---

## 🛠️ Tools & Technologies

- **Python 3.10+**
- **pandas** — data manipulation
- **matplotlib / seaborn / plotly** — visualisation
- **scikit-learn** — modelling and machine learning
- **Jupyter Notebooks** — interactive analysis
- **nfl_data_py / nba_api / pybaseball** — sport-specific data packages
- **Git + GitHub** — version control and portfolio hosting

---

## 📈 Skills Demonstrated

- Exploratory data analysis (EDA) on large play-by-play datasets
- Feature engineering for sports metrics (EPA, DVOA-style, etc.)
- Predictive modelling (regression, classification, win probability)
- Data visualisation with narrative context
- Clean, reproducible, and well-documented analytical workflows

---

## 🗺️ Roadmap

- [ ] Add NFL Draft value analysis
- [ ] Build an interactive dashboard with Streamlit
- [ ] Publish written breakdowns alongside each notebook
- [ ] Add automated data refresh via GitHub Actions

---

## 🤝 Contributing

This is a personal portfolio project, but suggestions are welcome. If you spot an error, have a dataset recommendation, or want to collaborate, feel free to open an issue or reach out directly.

---

## 📬 Contact

**[Your Name]**
- GitHub: [@MASTERS1975](https://github.com/MASTERS1975)
- LinkedIn: [linkedin.com/in/yourprofile](https://linkedin.com/in/yourprofile)
- Email: your@email.com

---

## 📄 License

This project is licensed under the MIT License — see [LICENSE](./LICENSE) for details.  
Data remains subject to the terms of each respective data provider.

---

*Built with curiosity, coffee, and a lot of play-by-play data.*
