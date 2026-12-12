# Cognifyz Machine Learning Internship

Projects completed during my Machine Learning internship at **Cognifyz Technologies**. All three tasks use the same restaurant dataset (9,551 restaurants, 21 columns covering location, cuisines, cost, votes, ratings and service options).

> The dataset is not included in this repository.

## Tasks Completed

| Task | Topic | Type | Key result |
|---|---|---|---|
| Task 1 | Restaurant Rating Prediction | Regression | Random Forest, R² 0.64 |
| Task 3 | Cuisine Classification | Classification | 44 to 45% accuracy vs a 43% baseline |
| Task 4 | Location-based Analysis | Exploratory analysis | About 83% of restaurants are in Delhi NCR |

---

## Task 1: Restaurant Rating Prediction

**Objective:** Predict a restaurant's aggregate rating from its other features.

**Approach**
- Removed 2,148 unrated restaurants (rating 0), leaving 7,403
- Dropped identifier and free-text columns, and `Rating color` and `Rating text` because they leak the target
- Encoded Yes/No columns and one-hot encoded the top 15 cities and cuisines
- Split the data 80/20 into training and test sets

**Results**

| Model | MSE | R² |
|---|---|---|
| Linear Regression | 0.155 | 0.50 |
| Decision Tree | 0.134 | 0.57 |
| Random Forest | 0.110 | 0.64 |

**Findings:** `Votes` was the most influential feature, followed by location (longitude, latitude, city) and average cost. Online delivery and price range had small effects.

---

## Task 3: Cuisine Classification

**Objective:** Classify restaurants by their main cuisine and analyse performance across cuisines.

**Approach**
- Used the first listed cuisine as the label and kept the 10 most common cuisines (7,014 restaurants)
- Dropped identifiers, name, address and redundant columns
- Encoded features and split the data 80/20 with stratification
- Trained Logistic Regression and Random Forest, with and without balanced class weights

**Results**

| Model | Accuracy | Macro F1 |
|---|---|---|
| Baseline (always North Indian) | 0.427 | n/a |
| Logistic Regression | 0.451 | 0.15 |
| Random Forest | 0.439 | 0.28 |
| Random Forest (balanced) | 0.445 | 0.28 |

**Findings:** All models beat the baseline by only 1 to 2 points. North Indian and American were predicted best, while South Indian, Chinese and Fast Food were predicted worst. Most errors were minority cuisines predicted as North Indian. Class imbalance and weak features (nothing describes the food itself) limit performance.

---

## Task 4: Location-based Analysis

**Objective:** Analyse the geographical distribution of the restaurants.

**Approach**
- Removed 497 restaurants with missing coordinates (0, 0), leaving 9,054
- Plotted all restaurant locations, plus a zoomed view of Delhi NCR
- Counted restaurants by city and locality
- Compared average ratings, price ranges, delivery and booking options by city, with and without unrated restaurants

**Findings**
- The data covers 141 cities, but about 83% of restaurants are in Delhi NCR (New Delhi, Gurgaon, Noida, Faridabad)
- Unrated restaurants pull raw averages down. For example, Faridabad rises from 1.99 to 3.10 once they are removed
- Average rating rises with price range, from 3.19 (range 1) to 3.65 (range 4)
- Connaught Place is the busiest locality, and areas such as Sector 29 and Cyber Hub in Gurgaon rate highly

---

## Tools Used
Python, pandas, scikit-learn, matplotlib, Google Colab

## How to Run
1. Open the notebook for a task in Google Colab or Jupyter
2. Upload the dataset file
3. Run all cells in order

## Limitations
- Models and analyses reflect a dataset concentrated in Delhi NCR
- Unrated restaurants (rating 0) needed special handling
- Results show associations, not cause and effect
