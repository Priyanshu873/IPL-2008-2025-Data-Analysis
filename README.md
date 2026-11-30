# 🏏 IPL Complete Data Analysis (2008–2025)

**📌 Project Overview**

The **IPL Complete Data Analysis (2008–2025)** project is an Exploratory Data Analysis (EDA) project developed using Python.

The main objective of this project is to analyze Indian Premier League (IPL) cricket data from 2008 to 2025 and discover meaningful insights about teams, players, batting performances, bowling performances, match results, venues, and scoring patterns.

Using Python libraries such as Pandas, NumPy, and Matplotlib, this project transforms raw cricket data into meaningful information through data cleaning, feature engineering, statistical analysis, and data visualization.

This project demonstrates practical Data Analytics skills and the ability to extract actionable insights from real-world datasets.

---

## 🎯 Project Objectives

- Analyze IPL matches from 2008 to 2025.
- Understand team-wise and season-wise performance.
- Identify the highest run scorers and wicket takers.
- Analyze batting and bowling performances.
- Study toss impact and match-winning patterns.
- Analyze powerplay, middle overs, and death overs.
- Identify the best-performing teams and players.
- Understand scoring trends and boundary patterns.
- Explore venue-wise match performance.
- Generate meaningful insights through data visualization.

---

## 📊 Dataset Information

The project uses IPL ball-by-ball cricket data covering 2008–2025.

| Dataset Information | Details |
| ------------------- | ------: |
| Seasons             |      18 |
| Matches             |   1,169 |
| Total Records       | 278,205 |
| Total Columns       |      63 |
| Batsmen             |     703 |
| Bowlers             |     550 |
| Teams               |      19 |
| Venues              |      59 |
| Total Runs          | 374,283 |
| Total Wickets       |  13,823 |
| Total Boundaries    |  46,231 |
| Dot Ball Percentage |  34.43% |

*Dataset statistics are based on the supplied notebook and its dataset version.*

---

## 🛠️ Technologies & Libraries Used

| Technology       | Purpose                    |
| ---------------- | -------------------------- |
| Python           | Programming Language       |
| Pandas           | Data Cleaning and Analysis |
| NumPy            | Numerical Operations       |
| Matplotlib       | Data Visualization         |
| Jupyter Notebook | Project Development        |

---

## 📚 Project Analysis & Topics Covered

### 1. Data Understanding & Preparation

- Importing Libraries
- Loading Dataset
- Data Inspection
- Data Cleaning
- Handling Missing Values
- Data Type Conversion
- Feature Engineering
- Dataset Overview

### 2. Match Analysis

- Matches Per Season
- Season-Wise Performance
- Winning Margins
- Toss Impact Analysis
- First Innings vs Second Innings
- Match Duration Analysis
- Match-Level Statistics

### 3. Batting Analysis

- Top Run Scorers
- Highest Strike Rates
- Most Fours
- Most Sixes
- Dot Ball Analysis
- Batting Consistency
- Powerplay Batting
- Middle Overs Batting
- Death Overs Batting
- Openers Performance
- Middle Order Performance
- Finishers Performance
- 50+ Scores Analysis
- Season-Wise Batting Trends

### 4. Bowling Analysis

- Top Wicket Takers
- Best Economy Rates
- Bowling Performance
- Dot Ball Analysis
- Phase-Wise Bowling
- Season-Wise Bowling Trends

### 5. Team Performance Analysis

- Team-Wise Performance
- Team Batting Strength
- Team Bowling Strength
- Match Winning Trends
- Team Comparisons

### 6. Venue Analysis

- Venue-Wise Matches
- Highest Scoring Venues
- Venue-Wise Scoring Patterns
- Batting-Friendly Venues
- Bowling-Friendly Venues

### 7. Phase-Wise Analysis

- Powerplay (1–6 Overs)
- Middle Overs (7–15 Overs)
- Death Overs (16–20 Overs)
- Runs Scored in Different Phases
- Wickets in Different Phases

### 8. Advanced Cricket Analytics

The notebook's contents also outline further analytical topics, including:

- Player Impact Analysis
- Win Probability
- Team Synergy
- Match Momentum
- Clutch Performance
- Expected vs Actual Performance
- Special Match Situations
- Player Comparisons
- Records and Milestones

*Note: The above advanced topics include planned sections from the notebook's table of contents; not all are implemented in the supplied notebook.*

---

## 📈 Key Insights

The analysis highlights several interesting IPL trends:

1. IPL scoring patterns have evolved over different seasons.
2. Batting strategies have become increasingly aggressive.
3. Boundary scoring plays an important role in total runs.
4. Toss decisions can influence match outcomes, but do not guarantee victory.
5. Batting performance varies between the first and second innings.
6. Powerplay, middle overs, and death overs have different scoring patterns.
7. Dot balls are an important factor in evaluating batting performance.
8. Different batting positions have different performance requirements.
9. Death overs generally involve more aggressive batting strategies.

These observations are descriptive findings from the notebook rather than proof of causal relationships.

---

## ⚙️ Data Cleaning & Feature Engineering

The project includes feature engineering to make the dataset more useful for analysis.

Some additional features created include:

- `day_of_week`
- `month_name`
- `is_weekend`
- `match_phase`
- `is_four`
- `is_six`
- `is_boundary`
- `is_dot`
- `is_wicket`
- `cumulative_runs`
- `balls_remaining`

These features help analyze match situations, player performances, scoring patterns, and different phases of IPL matches.

---

## 📊 Data Visualization

Visualizations are used to understand cricket statistics and identify patterns.

The notebook includes visual analysis of:

- Season-wise matches
- Runs scored per season
- Match-winning margins
- Toss impact
- Batting performance
- Top run scorers
- Strike rates
- Sixes and fours
- Dot balls
- Bowling performance
- Economy rates
- Phase-wise scoring
- Over-by-over scoring patterns

---

## 📂 Project Structure

```text
IPL-Complete-Data-Analysis/
│
├── indian-premier-league-analysis-2008-2025.ipynb
│
├── README.md
│
└── data/
    └── IPL.csv
```

---

## 🚀 Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/Priy anshu873/REPOSITORY-NAME.git
```

Replace `REPOSITORY-NAME` with your actual repository name and remove the space in the username if copying the URL manually.

### Step 2: Install Required Libraries

```bash
pip install pandas numpy matplotlib jupyter
```

### Step 3: Load the Dataset

```python
import pandas as pd

ipl = pd.read_csv("data/IPL.csv")
```

Update the dataset path according to your system.

### Step 4: Run Jupyter Notebook

```bash
jupyter notebook
```

Open the IPL analysis notebook and execute the cells sequentially.

---

## 💡 Skills Demonstrated

Through this project, I demonstrated the following skills:

- Python Programming
- Data Analysis
- Exploratory Data Analysis (EDA)
- Data Cleaning
- Data Preprocessing
- Feature Engineering
- Data Manipulation
- Statistical Analysis
- Data Visualization
- Pandas & NumPy
- Analytical Thinking
- Data-Driven Insights

---

## 🔮 Future Improvements

- Complete the remaining advanced analysis sections.
- Develop an interactive IPL dashboard using Power BI.
- Add more player and team comparisons.
- Implement advanced statistical analysis.
- Add more detailed venue analysis.
- Develop predictive models for match outcomes.
- Improve data visualization and reporting.

---

## 👨‍💻 About Me

**Priyanshu Mishra**

Aspiring Data Analyst | Python | SQL | Power BI | Excel | Data Analytics

I am passionate about Data Analytics and enjoy working with data to discover meaningful insights, identify trends, and support data-driven decision-making.

I continuously work on improving my analytical, technical, and problem-solving skills through practical projects.

### 🔗 Connect With Me

- **GitHub:** [https://github.com/Priyanshu873](https://github.com/Priyanshu873)
- **LinkedIn:** [https://www.linkedin.com/in/priyanshu-mishra-477338328/](https://www.linkedin.com/in/priyanshu-mishra-477338328/)

 Priyanshu Mishra | Data Analyst Portfolio Project*
