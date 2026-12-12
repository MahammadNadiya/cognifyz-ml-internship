# Cuisine Classification (Cognifyz ML Internship, Task 3)

## Objective
Build a machine learning model that classifies restaurants by cuisine, and analyse its performance across cuisines.

## Dataset
- 9,551 restaurants and 21 columns
- Target: each restaurant's main (first listed) cuisine, limited to the 10 most common cuisines (7,014 restaurants)
- The dataset is not included in this repository.

## Approach
1. Filled missing cuisines and extracted the main cuisine
2. Kept the top 10 cuisines (about 27% of restaurants excluded)
3. Dropped identifiers, name, address and other redundant columns
4. Converted Yes/No columns to 1/0, grouped rare cities and localities as "Other", then one-hot encoded
5. Split the data 80/20 with stratification
6. Trained Logistic Regression and Random Forest (also with balanced class weights)
7. Evaluated with accuracy, precision, recall, F1 and a confusion matrix

## Results

| Model | Accuracy | Macro F1 |
|---|---|---|
| Baseline (always North Indian) | 0.427 | n/a |
| Logistic Regression | 0.451 | 0.15 |
| Random Forest | 0.439 | 0.28 |
| Random Forest (balanced) | 0.445 | 0.28 |

## Key Findings
- Both models beat the baseline by only 1 to 2 points
- North Indian and American were predicted best; South Indian, Chinese and Fast Food worst
- Most errors were minority cuisines predicted as North Indian
- Latitude, longitude, votes, cost and rating were the most important features

## Challenges and Biases
- Class imbalance: North Indian is 43% of the data
- The features say little about the food itself
- Models are reliable for North Indian and American, unreliable for small cuisines
- Only the main cuisine and top 10 cuisines were used

## Project Structure
- `source_code/`: Jupyter notebook
- `outputs/`: charts and tables
- `report/`: written report (PDF)

## Tools Used
Python, pandas, scikit-learn, matplotlib, Google Colab

## How to Run
1. Open the notebook in Google Colab or Jupyter
2. Upload the dataset file
3. Run all cells in order