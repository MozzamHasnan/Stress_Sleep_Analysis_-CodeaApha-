# Sleep & Stress Analysis

## Objective
Analyze the relationship between sleep duration, stress levels, and lifestyle factors.

## Dataset
- Sleep Health and Lifestyle Dataset
- 400 rows, 13 columns
- Variables: Gender, Age, Occupation, Sleep Duration, Sleep Quality, Physical Activity Level, Stress Level, BMI Category, Blood Pressure, Heart Rate, Daily Steps, Sleep Disorders

## Tools Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Key Insights
1. People sleeping less than 6 hours have higher stress levels.
2. Physical activity is associated with lower stress levels.
3. Certain occupations (like office jobs) show consistently higher stress.
4. BMI and sleep disorders show some correlation—higher BMI may link to more sleep issues.
5. Average person sleeps around 7.5 to 8 hours.
6. Correlation heatmap shows strongest relationships between stress, sleep, and physical activity.

## Visuals
- Distribution of Sleep Duration
- Scatter Plot: Sleep Duration vs Stress Level
- Correlation Heatmap
- Physical Activity vs Stress Level
- Boxplot: Sleep Duration by Stress Level Categories
- Stress Level by Occupation

## Project Structure
Project Stress vs Sleep/
│
├── data/
│ └── Sleep_health_and_lifestyle_dataset.csv
├── visuals/
│ └── all chart images
├── notebook/
│ └── eda_sleep_stress_analysis.ipynb
└── README.md

## Author
- Muhammad Mozzam Hasnan