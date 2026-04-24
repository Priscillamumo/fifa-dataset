⚽ FIFA Rankings Dataset — README
📌 Project Overview

This project explores the FIFA rankings dataset using Python for time-series visualization and exploratory data analysis. The notebook loads historical FIFA ranking data, processes date-based indexing, and visualizes how rankings for selected countries evolve over time using line plots.

The analysis focuses on understanding trends and comparing ranking performance across multiple teams.

📂 Dataset Information
Dataset Name: FIFA Rankings Dataset
Source: Kaggle
File: fifa.csv
Index Column: Date (parsed as datetime)
Type: Time Series Data

The dataset contains FIFA ranking values for multiple countries tracked over time.

🧾 Features
Column	Description
Date	Ranking date (used as index)
Team columns	FIFA ranking values for each country over time

Each column represents a country, and values correspond to FIFA ranking scores on a given date.

🎯 Objectives
Load FIFA rankings dataset
Convert date column into time-series index
Explore dataset structure
Visualize ranking trends over time
Compare ranking performance across teams
🛠️ Technologies Used
Python
Pandas
Matplotlib
Seaborn
Jupyter Notebook / Kaggle
📊 Data Loading

The dataset is loaded using Pandas with the date column parsed as a datetime index:

fifa_data = pd.read_csv(
    fifa_filepath,
    index_col="Date",
    parse_dates=True
)
📈 Visualization

A line chart is used to visualize how FIFA rankings evolved over time for different teams:

plt.figure(figsize=(16,6))
sns.lineplot(data=fifa_data)

This visualization helps identify:

Ranking trends
Performance improvements
Performance declines
Country comparisons over time
📎 File Structure
├── fifadataset.ipynb
├── fifa.csv
└── README.md
▶️ How to Run
Clone the repository
git clone https://github.com/yourusername/your-repo.git
Install dependencies
pip install pandas matplotlib seaborn
Open the notebook
jupyter notebook fifadataset.ipynb
