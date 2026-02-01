📌 Project Overview
This project analyzes US House Election data to understand the factors that influence election outcomes. Using historical election data, the notebook performs data cleaning, exploratory data analysis (EDA), advanced feature selection, and builds a Linear Regression model to predict the number of votes a candidate receives.

📂 The Dataset
The dataset (election_results_house.csv) contains historical data on US House elections, including:

State & District info

Candidate Names & Parties

Vote Counts & Percentages

Election Year (Cycle)

🛠️ Tech Stack
Python

Pandas & NumPy: Data manipulation and cleaning.

Matplotlib & Seaborn: Data visualization (Heatmaps, Bar charts).

Scikit-Learn: Machine learning, feature selection, and data preprocessing.

📊 Key Steps in Analysis
1. Data Cleaning
Handled missing values (filled numeric missing values with medians, categorical with mode).

Cleaned the party column (replaced nulls with 'Independent').

Applied One-Hot Encoding to convert categorical text data into numbers.

2. Feature Selection
To improve model performance, four different feature selection techniques were compared to find the most important variables:

Correlation Matrix: Removing highly correlated features.

Mutual Information: Measuring dependency between features and target.

ANOVA F-test: Statistical significance testing.

Variance Threshold: Removing features that don't change much.

Selected Features: The model used features identified by at least 3 of these methods, including percent, state, cycle, and winner.

3. Model Training
Algorithm: Linear Regression.

Target Variable: votes (Total number of votes received).

Data Split: 80% Training, 20% Testing.

Scaling: Data was standardized using StandardScaler.

📈 Results
The model performed well in predicting vote counts:

Training R² Score: ~0.80

Test R² Score: ~0.79

Key Insight: The percent (percentage of total votes won) variable had the highest coefficient, indicating it is the strongest predictor of the raw vote count, followed by state-specific factors.

🚀 How to Run
Clone this repository.

Install the required libraries:

Bash
pip install pandas numpy matplotlib seaborn scikit-learn
Run the Jupyter Notebook house.ipynb.
