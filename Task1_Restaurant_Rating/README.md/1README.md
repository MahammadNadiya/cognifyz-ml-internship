# Restaurant Rating Prediction (Cognifyz ML Internship, Task 1)

## Objective
Build a machine learning model that predicts a restaurant's aggregate rating from its other features, using regression.

## Dataset
- About 9,551 restaurants and 21 columns (location, cuisine, cost, votes, delivery options, etc.)
- Target variable: `Aggregate rating`
- The dataset is not included in this repository.

## Approach
1. Removed 2,148 unrated restaurants (rating 0), leaving 7,403 rows
2. Dropped identifier, free-text and repeated location columns
3. Dropped `Rating color` and `Rating text` because they leak the target
4. Filled 9 missing cuisine values and kept only each restaurant's main cuisine
5. Converted Yes/No columns to 1/0
6. Grouped rare cities and cuisines as "Other", then applied one-hot encoding
7. Split the data 80/20 into training and test sets

## Models and Results

| Model | MSE | R² |
|---|---|---|
| Linear Regression | 0.155 | 0.50 |
| Decision Tree | 0.134 | 0.57 |
| Random Forest | 0.110 | 0.64 |

Random Forest performed best. It explains about 64% of the variation in ratings, with predictions off by roughly 0.33 stars on average.

## Key Findings
- `Votes` was the most influential feature, followed by location (longitude, latitude, city) and average cost
- Online delivery and price range had small effects on ratings

## Limitations
- Unrated restaurants were removed, so the model covers only rated ones
- Cost is in different local currencies
- Only the main cuisine and the top 15 cities and cuisines were kept
- Results show associations, not cause and effect

## Project Structure
- `source_code/`: Jupyter notebook with the full analysis
- `outputs/`: charts and tables from the notebook
- `report/`: written report (PDF)
- `data/`: dataset file 

## Tools Used
Python, pandas, scikit-learn, matplotlib, Google Colab

## How to Run
1. Open the notebook in Google Colab or Jupyter
2. Upload the dataset file
3. Run all cells in order