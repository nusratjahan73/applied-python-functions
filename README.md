# Python Fundamentals Assignment 1

A collection of eight Python function-based tasks applying core data structures, statistical analysis, and visualization techniques across travel, healthcare, and social media scenarios. Each task is implemented as a standalone function in its own Jupyter notebook.

## Overview

| Notebook | Task | Key Libraries |
|----------|------|---------------|
| `Q1.ipynb` | Travel Packing Checklist | pandas |
| `Q2.ipynb` | Patient Intake Setup Checker | pandas |
| `Q3.ipynb` | Health Risk Flag | NumPy |
| `Q4.ipynb` | Social Media Engagement Analyzer | NumPy, SciPy, pandas |
| `Q5.ipynb` | Social Media Engagement Report | pandas |
| `Q6.ipynb` | Social Media Engagement Visualization | Matplotlib |
| `Q7.ipynb` | Social Media Engagement Patterns | Seaborn, Plotly |
| `Q8.ipynb` | Social Media Engagement EDA | pandas, NumPy, SciPy |

## Tasks

### Q1 — Travel Packing Checklist
`packing_check(traveler_name, trip_id, luggage_weight, has_passport, items)`
- Builds a packing summary using sets, tuples, and dictionaries
- Flags overweight luggage (> 23.0 kg) and verifies passport status
- Processes traveler data from `travel_packing.csv`

### Q2 — Patient Intake Setup Checker
`patient_intake_checker(patient_name, patient_id, consent_signed, risk_score, symptoms, term_name, year)`
- Creates a patient profile with consent, risk score, and unique symptoms
- Determines follow-up requirement based on conditional logic
- Reads from `patient_intake.csv`

### Q3 — Health Risk Flag
`risk_flagger(readings, high_threshold)`
- Counts how many readings exceed a threshold
- Classifies risk as Low, Medium, or High
- Includes interactive input handling with retry limits

### Q4 — Social Media Engagement Analyzer
`engagement_stats(csv_file, engagement_cutoff)`
- Computes mean, median, and standard deviation with NumPy
- Calculates P(score ≥ cutoff) using SciPy's normal distribution
- Performs one-sample t-test against population mean of 3.5
- Returns the statistical decision (reject / fail to reject null hypothesis)

### Q5 — Social Media Engagement Report
`engagement_report(posts_csv)`
- Computes `TotalEngagement = Likes + Shares + Comments`
- Filters posts with engagement > 100
- Groups by platform to report average and maximum engagement
- Returns a sorted summary DataFrame

### Q6 — Social Media Engagement Visualization
`plot_engagement(likes, comments, shares)`
- Creates a scatter plot of Likes vs Comments
- Uses marker size to represent Shares
- Returns correlation summary between likes and comments

### Q7 — Social Media Engagement Patterns
`engagement_patterns(df)`
- Seaborn jointplot of Likes vs Comments
- Seaborn boxplot of EngagementRate by PostType
- Interactive Plotly scatter colored by Platform with PostType and Shares on hover
- Identifies highest-engagement platform / post type combinations

### Q8 — Social Media Engagement EDA
`engagement_eda(csv_file)`
- Descriptive statistics on engagement variables
- Identifies posts above the 90th percentile of EngagementRate
- Computes Pearson correlations with p-values
- Returns an insight summary on whether Likes/Shares predict EngagementRate

## Requirements

- Python 3.8+
- Jupyter Notebook or JupyterLab

Install dependencies:

```bash
pip install pandas numpy scipy matplotlib seaborn plotly tabulate openpyxl
```

## Project Structure

```
python-fundamentals-assignment-1/
├── Q1.ipynb              # Travel Packing Checklist
├── Q2.ipynb              # Patient Intake Setup Checker
├── Q3.ipynb              # Health Risk Flag
├── Q4.ipynb              # Engagement Analyzer
├── Q5.ipynb              # Engagement Report
├── Q6.ipynb              # Engagement Visualization
├── Q7.ipynb              # Engagement Patterns
├── Q8.ipynb              # Engagement EDA
├── files/
│   ├── Task1forNusrat.pdf       # Assignment instructions
│   ├── travel_packing.csv
│   ├── patient_intake.csv
│   ├── engagement_scores.csv
│   ├── posts_engagement.csv
│   ├── engagement_patterns.csv
│   └── engagement_eda.csv
└── README.md
```

## Usage

1. Clone the repository:
```bash
   git clone https://github.com/username/python-fundamentals-assignment-1.git
   cd python-fundamentals-assignment-1
```
2. Ensure the data files are in the `files/` folder (see Project Structure).
3. Launch Jupyter:
```bash
   jupyter notebook
```
4. Open any notebook (`Q1.ipynb` – `Q8.ipynb`) and run the cells in order.

## Author

Nusrat