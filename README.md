🏏 IPL Data Analysis (2008–2025)
A Comprehensive Exploratory Data Analysis of Indian Premier League Ball-by-Ball Data
This project explores Indian Premier League (IPL) cricket data from 2008 to 2025 using Python. It analyzes match results, season-wise trends, batting performance, bowling performance, scoring patterns, boundaries, dot balls, and match phases.

The project is built in a Jupyter Notebook and uses data analysis and visualization techniques to convert ball-by-ball cricket records into understandable statistics and insights.
📌 Table of Contents
1. Project Overview
2. Project Objectives
3. Dataset Information
4. Technologies and Libraries
5. Project Workflow
6. Analysis Covered in the Notebook
7. Feature Engineering
8. Key Findings Recorded in the Notebook
9. Visualizations
10. Project Structure
11. Installation and Setup
12. How to Run the Project
13. Dataset Path Configuration
14. Limitations and Scope
15. Future Improvements
16. Skills Demonstrated
17. Author
18. Contact
📖 Project Overview
The IPL Data Analysis (2008–2025) project is an exploratory data analysis (EDA) project based on ball-by-ball IPL cricket records.

Every delivery contains information that can help explain how a match progresses. By grouping and analyzing these records, this project studies player performance, team performance, match outcomes, scoring rates, wickets, boundaries, and changes in playing patterns over different IPL seasons.

The notebook includes data loading, initial inspection, calculated analytical features, statistical summaries, group-wise analysis, and graphical visualizations.
Dataset summary reported in the notebook
Metric	Value
Data records / balls	278,205
Columns	63
Matches	1,169
Seasons	18
Batsmen	703
Bowlers	550
Teams	19
Venues	59
Total runs	374,283
Wickets	13,823
Boundaries	46,231
Dot-ball percentage	34.43%


These are the summary figures stated in the notebook's introductory section. They should be rechecked against the exact dataset version before being used as independently verified tournament statistics.
🎯 Project Objectives
The main objectives of this project are:
- Understand IPL data: Inspect the structure, columns, records, and overall coverage of the dataset.
- Study match outcomes: Analyze match counts, winning margins, toss decisions, and innings patterns.
- Evaluate batting performance: Compare players using runs, strike rates, boundaries, averages, and consistency.
- Evaluate bowling performance: Study wickets, economy rates, bowling strike rates, and bowling contributions.
- Analyze scoring patterns: Understand dot balls, fours, sixes, and runs across different overs and match phases.
- Compare seasons: Explore how scoring and batting patterns change over the years.
- Communicate insights: Use charts and statistical summaries to make the results easier to understand.
📂 Dataset Information
The notebook loads a ball-by-ball IPL dataset named IPL.csv.
Dataset source used by the notebook
The notebook currently refers to this Kaggle input location:

/kaggle/input/ipl-dataset2008-2025/IPL.csv

The notebook does not contain a public dataset download URL. Use the same dataset version from your Kaggle input or configure the path to your own copy.
What is ball-by-ball data?
Ball-by-ball data stores information about individual deliveries in a cricket match. Instead of keeping only the final score, it records what happened on each delivery.

Examples of information used in the notebook include:
- Match ID and season/year
- Date, venue, and city
- Batting team and bowling team
- Batter and bowler
- Innings, over, and ball
- Runs scored from the delivery
- Extras and total runs
- Wicket and dismissal information
- Match result and toss information
The exact columns available depend on the supplied IPL.csv file. The notebook inspects the dataset with head() and info().
🛠️ Technologies and Libraries
Technology / Library	Purpose in this project
Python	Main programming language
Jupyter Notebook	Writing and executing analysis step by step
Pandas	Loading CSV data, filtering, grouping, aggregation, and data manipulation
NumPy	Numerical operations and calculations
Matplotlib	Charts such as bar charts, line charts, histograms, and pie charts
Warnings	Suppressing warning messages in notebook output


Main imports used
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import warnings

warnings.filterwarnings('ignore')
🔄 Project Workflow
The notebook follows this general workflow:
1. Import libraries: Load the Python libraries needed for analysis.
2. Load the dataset: Read IPL.csv into a Pandas DataFrame.
3. Inspect the data: Check the dataset shape, sample records, memory usage, date range, and column information.
4. Prepare analytical features: Convert dates and create additional columns for match phases, boundaries, dot balls, wickets, and match progress.
5. Explore the data: Calculate overall statistics and analyze match-level patterns.
6. Analyze batting: Compare run scorers, strike rates, boundaries, and batting performance.
7. Analyze bowling: Study wicket-taking and economy-related performance.
8. Study scoring patterns: Compare dot balls, fours, and sixes by match phase and season.
9. Visualize results: Present patterns using Matplotlib charts.
10. Summarize findings: Print key observations from the analysis.
📊 Analysis Covered in the Notebook
The notebook's Table of Contents lists 97 planned analysis topics. The uploaded notebook currently contains executable analysis sections 1–32. The following descriptions explain the sections actually present in the notebook.
Section 1: Data Foundation
No.	Analysis	Explanation
1	Setup & Library Imports	Imports Pandas, NumPy, Matplotlib, and Warnings, and configures the chart display settings.
2	Data Loading & Initial Inspection	Loads IPL.csv, checks the number of rows and columns, memory usage, date range, number of matches and seasons, sample rows, and DataFrame information.
3	Data Cleaning & Feature Engineering	Converts the date column to a datetime format and creates useful analytical columns such as day, month, match phase, boundaries, dot balls, wickets, cumulative runs, and balls remaining. The visible code primarily performs feature engineering; it does not show a complete missing-value and duplicate-removal process.
4	Dataset Overview & Quick Statistics	Calculates overall runs, runs per ball, fours, sixes, boundaries, runs from boundaries, wickets, balls per wicket, and dot-ball percentage. It also visualizes run distribution and yearly scoring patterns.


Section 2: Match-Level Analysis
No.	Analysis	Explanation
5	Total Matches & Tournament Structure	Examines the number of IPL matches and how the tournament's match count changes across seasons.
6	Season-by-Season Overview	Compares seasons using match counts, scoring totals, and run-rate trends.
7	Winning Margins Analysis	Studies matches won by runs and by wickets, including the distribution and average winning margins.
8	Toss Impact Analysis	Compares toss winners and match winners and examines the relationship between the toss decision (bat or field) and match results.
9	Innings Comparison (1st vs 2nd)	Compares first-innings and second-innings batting patterns, including runs, scoring rate, and delivery-level behavior.
10	Match Duration & Ball Analysis	Studies the number of deliveries and match duration patterns, including how many matches approach the expected 40 overs.


Section 3: Batting Analysis
No.	Analysis	Explanation
11	Top Run Scorers (All-Time)	Ranks batters by total runs and compares their overall scoring contribution.
12	Highest Strike Rates	Identifies high strike-rate batters using a minimum-run qualification so that very small innings do not dominate the comparison.
13	Boundary Kings (4s and 6s)	Compares players by fours and sixes and studies their boundary-scoring contribution.
14	Dot Ball % Analysis	Measures the percentage of valid deliveries on which batters score zero, using a minimum-ball qualification.
15	Consistency Analysis	Uses batting average and variation-related measures to study how consistently batters score runs.
16	Phase-wise Batting Performance	Compares batting output in the Powerplay, Middle Overs, and Death Overs.
17	Impact Players	Examines runs scored by players in matches their teams won, helping identify contributions in winning performances.
18	Opening Batsmen Analysis	Studies opening batters and their contribution to the start of an innings.
19	Middle Order Maestros	Focuses on batting positions 3–5 and compares middle-order contributions.
20	Finishers Analysis	Studies batting in death overs, with attention to scoring rate and boundary hitting.
21	Batsmen vs Pace Bowling	Compares batter performance against pace bowling using scoring and boundary-related measures.
22	Match-Winning Knocks	Identifies innings of 50 or more runs and counts players' 50-plus scores.
23	Batsmen Under Pressure	Examines second-innings batting performance as a broad view of chasing ability. The code uses second-innings data and a minimum-ball threshold; it does not isolate only close or tight chases.
24	Batting Evolution Over Years	Tracks year-wise runs, strike rate, boundary percentage, and dot-ball percentage to explore changes in batting patterns.


Section 4: Bowling and Delivery-Pattern Analysis
No.	Analysis	Explanation
25	Top Wicket Takers	Ranks bowlers by wickets and compares runs conceded, balls bowled, matches, economy, and bowling strike rate.
26	Best Economy Rates	Identifies bowlers with lower economy rates, using a minimum of 500 balls to make the comparison more meaningful.
27	Best Bowling Strike Rates	Introduces a comparison of bowling strike rates with a minimum-wicket qualification.
28	Dot Balls Analysis by Phase	Compares dot-ball percentage, runs per ball, boundary percentage, and ball distribution across match phases.
29	Dot Ball Trends Over Seasons	Studies how dot-ball percentage and runs per ball change from season to season.
30	Sixes and Fours Analysis by Phase	Compares six-hitting rates and boundary patterns across Powerplay, Middle Overs, and Death Overs.
31	Sixes and Fours Trends Over Seasons	Tracks fours, sixes, boundaries per match, boundary percentage, and the four-to-six ratio across seasons.
32	Over-by-Over Pattern Analysis	Compares average runs, boundary percentage, dot-ball percentage, and six percentage for individual overs.


Note: Sections 28–32 analyze delivery and scoring patterns. They appear after the bowling analysis headings in the notebook, but their calculations focus on match phases, dot balls, boundaries, and scoring trends rather than a complete set of bowler-specific analyses.
⚙️ Feature Engineering
Feature engineering means creating useful columns from existing data so that more detailed analysis can be performed.

The notebook creates or uses the following calculated features:
Feature	Explanation
day_of_week	Extracts the day name from the match date.
month_name	Extracts the month name from the match date.
is_weekend	Marks Saturday and Sunday as weekend days using 1; other days are 0.
match_phase	Categorizes overs into Powerplay, Middle, and Death phases.
is_four	Identifies deliveries recorded as four runs with no extras.
is_six	Identifies deliveries recorded as six runs with no extras.
is_boundary	Identifies a four or a six.
is_dot	Identifies a valid delivery on which total runs are zero.
is_wicket	Marks a delivery where wicket information is present.
cumulative_runs	Calculates running total runs within a match, innings, and batting team.
balls_remaining	Estimates the remaining balls in a 20-over innings using the over and ball columns.
phase	Used in the later phase-wise analysis to label Powerplay (1–6), Middle Overs (7–15), and Death Overs (16–20).


Example from the notebook:
ipl['date'] = pd.to_datetime(ipl['date'])

ipl['day_of_week'] = ipl['date'].dt.day_name()
ipl['month_name'] = ipl['date'].dt.month_name()

ipl['is_weekend'] = ipl['day_of_week'].isin(
    ['Saturday', 'Sunday']
).astype(int)

ipl['is_four'] = (
    (ipl['runs_total'] == 4) &
    (ipl['runs_extras'] == 0)
)

ipl['is_six'] = (
    (ipl['runs_total'] == 6) &
    (ipl['runs_extras'] == 0)
)

ipl['is_boundary'] = ipl['is_four'] | ipl['is_six']

ipl['is_dot'] = (
    (ipl['runs_total'] == 0) &
    (ipl['valid_ball'] == 1)
)

ipl['is_wicket'] = ipl['wicket_kind'].notna().astype(int)
🔍 Key Findings Recorded in the Notebook
The notebook includes written observations after several analyses. The following are summaries of those notebook observations, not independently revalidated conclusions:
- Tournament growth: The notebook reports that the number of matches increased from 58 in 2008 to 74 in 2025.
- Scoring trends: It records an increase in scoring rates over the seasons.
- Toss impact: It describes the toss as a slight advantage rather than a decisive factor.
- Batting performance: It highlights the importance of strike rate, consistency, and boundary scoring.
- Batting phases: It notes different scoring patterns in Powerplay, Middle Overs, and Death Overs.
- Dot balls: It records a negative relationship between dot-ball percentage and strike rate in its batting analysis.
- Bowling performance: It compares leading wicket-takers and economy-rate performance.
- Six-hitting trends: It records an increase in six-hitting across seasons.
- Death overs: It notes stronger six-hitting patterns in the Death Overs.
- Over-wise patterns: It compares scoring, boundaries, sixes, and dot balls across individual overs.
For exact player rankings and numerical results, run the relevant notebook cells against the same dataset version. Results can change if the dataset is updated or its records differ.
📈 Visualizations
The notebook uses Matplotlib to present the analysis visually.

The charts include:
- Bar charts for player and bowler rankings.
- Line charts for season-wise trends.
- Pie charts for distributions and proportions.
- Histograms for winning-margin distributions.
- Comparisons of strike rates and economy rates.
- Phase-wise comparisons of dot balls, runs, and boundaries.
- Over-by-over comparisons of scoring patterns.
- Fours and sixes trends across IPL seasons.
Visualizations make it easier to compare players, identify patterns, and communicate findings without relying only on large tables of numbers.
📁 Project Structure
A suggested GitHub repository structure for this project is:
IPL-Data-Analysis-2008-2025/
│
├── indian-premier-league-analysis-2008-2025(2).ipynb
├── IPL.csv
└── README.md
- indian-premier-league-analysis-2008-2025(2).ipynb — the Jupyter Notebook containing the analysis and visualizations.
- IPL.csv — the dataset required to run the notebook. Add it only if you have permission to redistribute it and its size is suitable for GitHub.
- README.md — project documentation.
If you keep the dataset outside the repository, update the file path in the notebook before running it.
💻 Installation and Setup
1. Install Python
Install Python 3 on your system if it is not already installed.
2. Install Jupyter Notebook
pip install notebook
3. Install the required libraries
pip install pandas numpy matplotlib
4. Download or access the dataset
Obtain the IPL.csv file corresponding to the dataset version used by this notebook. Keep it in a known folder or add it as a Kaggle notebook input.
▶️ How to Run the Project
1. Clone or download this GitHub repository.
2. Make sure the required dataset is available.
3. Install the libraries listed above.
4. Open a terminal in the project folder.
5. Start Jupyter Notebook:
jupyter notebook
6. Open indian-premier-league-analysis-2008-2025(2).ipynb.
7. Update the CSV file path if required.
8. Run the notebook cells in order, from top to bottom.
9. Review the printed statistics, tables, and charts.
🗂️ Dataset Path Configuration
The current notebook uses a Kaggle-specific path:
ipl = pd.read_csv(
    '/kaggle/input/ipl-dataset2008-2025/IPL.csv'
)
If the CSV file is in the same folder as the notebook, you can use:
ipl = pd.read_csv('IPL.csv')
If the file is stored in another folder, provide its correct path:
ipl = pd.read_csv(r'C:\path\to\your\IPL.csv')
Make sure the CSV column names match the columns referenced in the notebook.
⚠️ Limitations and Scope
To keep this documentation accurate to the uploaded notebook:
1. The Table of Contents lists 97 analysis topics, but the uploaded notebook contains implemented sections 1–32. Topics 33–97 are listed in the Table of Contents but are not present as implemented analysis sections in this file.
2. The notebook's dataset path is specific to Kaggle. It must be changed when running locally unless the same path is available.
3. The notebook expects particular column names, including runs_total, runs_extras, valid_ball, wicket_kind, match_id, season, year, batter, and bowler. The dataset must have compatible fields.
4. Although one heading is named “Data Cleaning & Feature Engineering,” the visible preparation code mainly converts dates and creates analytical features. A full missing-value, duplicate, and data-quality treatment is not shown in that section.
5. Some written findings are broad interpretations. They should be validated against the underlying calculations before being used as formal statistical conclusions.
6. This is an exploratory data analysis project. The uploaded notebook does not implement a trained machine learning prediction model.
🚀 Future Improvements
Possible next steps to extend the project:
- Complete and validate the remaining analysis topics listed in the Table of Contents.
- Add a dedicated data-quality section for missing values, duplicates, invalid records, and data types.
- Add interactive dashboards using Power BI or Plotly.
- Add more detailed team and player comparison reports.
- Build a machine learning model for a clearly defined prediction task, with suitable features and evaluation metrics.
- Add automated tests for important calculations.
- Improve documentation with selected chart images and reproducible result tables.
These are suggested extensions; they are not claimed as completed features of the current notebook.
🧠 Skills Demonstrated
- Python programming
- Exploratory Data Analysis (EDA)
- Data loading and inspection
- Data manipulation with Pandas
- Numerical analysis with NumPy
- Feature engineering
- Grouping and aggregation
- Statistical summaries
- Data visualization with Matplotlib
- Trend analysis
- Analytical thinking and insight communication
- Jupyter Notebook
👨‍💻 Author
Priyanshu Mishra
Aspiring Data Analyst

I am interested in data analysis, data visualization, and using data to understand patterns and support better decisions. This project demonstrates my practical work with Python, Pandas, NumPy, and Matplotlib on IPL ball-by-ball cricket data.
📬 Contact
- Email: priyanshumishra19086@gmail.com
- LinkedIn: Priyanshu Mishra
- GitHub: Priyanshu873
