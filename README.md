🏏 Cricket League Data Analysis | Python Capstone Project

## 📌 Project Overview

This project focuses on analysing cricket match data using Python. The objective is to explore match statistics, identify team performances, analyse scoring patterns and understand match outcomes through data analysis and visualization.

The project uses **Pandas, NumPy and Matplotlib** to perform data cleaning, manipulation, aggregation and visualization.

## 🎯 Project Objectives

- Explore and understand cricket match data.
- Identify and handle missing values.
- Perform data filtering and sorting.
- Analyse team performances across different seasons.
- Calculate match statistics using GroupBy and aggregation.
- Create pivot tables for comparative analysis.
- Visualize cricket statistics using different charts.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Jupyter Notebook** – Development environment

## 📊 Dataset Description

The dataset contains match-level cricket statistics.

| Dataset Information | Details |
|---|---|
| Total Records | 280 matches |
| Total Columns | 19 |
| Seasons | 2021–2025 |
| Teams | 8 |
| Venues | 8 |

### Important Features

- Match ID and season
- Match date, city and venue
- Competing teams
- Toss winner and toss decision
- Match winner and winning margin
- First and second innings scores
- Player of the Match
- Match result

## 🔍 Project Workflow

### 1. Data Loading & Inspection
- Imported the required Python libraries.
- Loaded the CSV dataset using Pandas.
- Examined the first and last records.
- Checked dataset dimensions, column names and data types.
- Analysed missing values and descriptive statistics.

### 2. Data Cleaning
- Checked for duplicate match IDs.
- Identified missing values.
- Handled missing values using mode and mean imputation.
- Converted match dates into datetime format.
- Verified the cleaned dataset.

### 3. Data Filtering & Sorting
- Filtered matches by season.
- Identified high-scoring matches.
- Analysed matches won by runs.
- Filtered matches by city.
- Identified matches with large winning margins.
- Compared toss winners with match winners.
- Sorted matches based on first innings scores.

### 4. GroupBy & Aggregation
- Calculated total matches played per season.
- Analysed the number of wins by each team.
- Calculated average first innings scores.
- Identified highest-scoring venues.
- Compared average winning margins.
- Analysed Player of the Match awards.
- Examined city-wise match distribution.

### 5. Pivot Table Analysis
- Team-wise wins across seasons.
- Average first innings runs by venue and season.
- Win type distribution across seasons.
- Average first innings scores based on toss decisions.

### 6. Data Visualization
Created different visualizations to understand cricket statistics:

- Bar Chart – Total wins by each team.
- Line Plot – Average first innings scores across seasons.
- Pie Chart – Distribution of win types.
- Histogram – Distribution of first innings scores.
- Scatter Plot – Comparison of first and second innings scores.
- Subplots – Combined visualization of seasonal matches, average scores and top-performing teams.

## 📈 Key Findings

- A total of 280 matches were analysed across five seasons.
- Each season contains 56 matches.
- Bengaluru Blasters and Chennai Kings recorded the highest number of wins, with 38 each.
- Rajasthan Royals recorded 30 wins.
- The highest average first innings score was recorded in the 2021 season.
- The highest first innings score in the dataset was 235 runs.

## 💡 Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Filtering and Sorting
- GroupBy and Aggregation
- Pivot Tables
- Data Visualization
- Statistical Analysis
- Python Programming

## 🚀 How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/cricket-data-analysis.git
   ```

2. Navigate to the project directory.

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. Ensure the dataset `Cricket.csv` is in the project directory.

5. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open `dv_project.ipynb` and run the cells.

## 📁 Project Structure

```text
Cricket-Data-Analysis/
│
├── dv_project.ipynb
├── Cricket.csv
└── README.md
```

## 👩‍💻 Author

**Riya Dhariwal**

Python | Data Analysis | Beginner Data Analyst

---

⭐ If you find this project interesting, feel free to explore the notebook and its analysis!
