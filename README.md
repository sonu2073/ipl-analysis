# 🏏 IPL Data Analysis (2010–2023)

> **Exploratory Data Analysis on Indian Premier League match & delivery data**  
> Tools: Python · Pandas · NumPy · Matplotlib · Seaborn

---

## 📌 Project Overview

This project performs a complete end-to-end exploratory data analysis (EDA) on IPL data spanning 14 seasons (2010–2023). The goal is to extract meaningful insights about team performance, player statistics, scoring patterns, and match outcomes using Python.

This project is part of my Data Analyst portfolio — demonstrating skills in data cleaning, statistical analysis, and data visualization.

---

## ❓ Business Questions Answered

| # | Question |
|---|----------|
| 1 | Which team has won the most matches overall? |
| 2 | Does toss decision (bat/field) affect match outcome? |
| 3 | Who are the top run-scorers across all IPL seasons? |
| 4 | Who are the top wicket-takers and most economical bowlers? |
| 5 | How have average first innings scores changed over seasons? |
| 6 | What are the most common types of dismissals? |
| 7 | How does scoring rate vary across Powerplay, Middle, and Death overs? |
| 8 | Head-to-head win matrix between all teams |

---

## 📊 Key Visualizations

| Chart | Description |
|-------|-------------|
| `01_team_wins.png` | All-time IPL win leaders |
| `02_toss_effect.png` | Toss decision vs match win rate |
| `03_top_batsmen.png` | Top 12 run-scorers + Strike Rate scatter |
| `04_top_bowlers.png` | Top 12 wicket-takers + Economy scatter |
| `05_season_scores.png` | 1st innings score trend by season |
| `06_dismissals.png` | Dismissal type breakdown |
| `07_over_pattern.png` | Over-by-over run scoring pattern |
| `08_h2h_heatmap.png` | Team vs team head-to-head heatmap |

---

## 💡 Key Insights

- **Mumbai Indians & CSK** are the most consistent franchises across all seasons
- Teams that choose to **field first** after winning the toss win slightly more matches, likely due to dew factor and chasing advantage
- **Death overs (16–20)** produce the highest average runs per over — critical for fantasy cricket selection
- **Caught** is the most common dismissal, accounting for the majority of wickets
- Average **first innings scores** have increased year-on-year, showing batters dominating over time
- Top run-scorers maintain **high strike rates**, showing that consistency + power-hitting = long IPL careers

---

## 🗂️ Project Structure

```
ipl-analysis/
│
├── IPL_Analysis.ipynb      ← Main Jupyter Notebook (full analysis)
├── matches.csv             ← Match-level data (season, teams, winner, venue...)
├── deliveries.csv          ← Ball-by-ball data (batsman, bowler, runs, wickets...)
├── README.md               ← This file
│
└── charts/
    ├── 01_team_wins.png
    ├── 02_toss_effect.png
    ├── 03_top_batsmen.png
    ├── 04_top_bowlers.png
    ├── 05_season_scores.png
    ├── 06_dismissals.png
    ├── 07_over_pattern.png
    └── 08_h2h_heatmap.png
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.x | Core language |
| Pandas | Data loading, cleaning, aggregation |
| NumPy | Numerical operations |
| Matplotlib | Base plotting |
| Seaborn | Statistical visualizations & heatmaps |
| Jupyter Notebook | Interactive analysis environment |

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/sonu2073/ipl-analysis.git
cd ipl-analysis

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Launch Jupyter
jupyter notebook IPL_Analysis.ipynb
```

---

## 📈 Future Scope

- Predicting match winner using Machine Learning (Logistic Regression / Random Forest)
- Player performance in knockout matches vs league stage
- Best fantasy XI selection model using historical stats
- Interactive Power BI dashboard for real-time season tracking

---

## 👤 Author

**Sonu Meena**  
B.Sc. Computer Science — University of Delhi  
📧 sonumeena240802@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/sonu-meena-53979a227/) | [GitHub](https://github.com/sonu2073)

---

*⭐ If you found this useful, please star the repository!*
