# Location-based Analysis of Restaurants (Cognifyz ML Internship, Task 4)

## Objective
Perform a geographical analysis of the restaurants in the dataset: visualise their locations, compare cities and localities, and look for patterns related to location.

## Dataset
- 9,551 restaurants and 21 columns (city, locality, latitude, longitude, cuisines, price range, rating, delivery and booking options, etc.)
- The dataset is not included in this repository.

## Approach
1. Removed 497 restaurants with missing coordinates (0, 0), leaving 9,054
2. Plotted all restaurant locations, plus a zoomed view of Delhi NCR
3. Counted restaurants per city and per locality
4. Calculated the average rating and average price range for the top 10 cities
5. Compared ratings with and without unrated restaurants (rating 0)
6. Compared the share of unrated restaurants, online delivery and table booking by city
7. Looked at average rating by price range and by locality

## Key Findings
- The data covers 141 cities, but about 83% of restaurants are in Delhi NCR (New Delhi, Gurgaon, Noida, Faridabad)
- The busiest locality is Connaught Place, with about 120 restaurants
- Unrated restaurants pull the raw averages down: after removing them, Faridabad rises from 1.99 to 3.10 and New Delhi from 2.50 to 3.30
- Ratings rise with price range, from 3.19 (range 1) to 3.65 (range 4)
- Among large localities, Sector 29 in Gurgaon (3.89) and Cyber Hub (3.86) rate highest

## Limitations
- Most of the data is from Delhi NCR, so conclusions mainly describe that region
- Cities outside NCR have only 20 to 25 restaurants, so their averages are less reliable
- Some cities show 0% for online delivery and table booking, which may mean the data was not recorded
- Price range and rating show association, not cause and effect

## Project Structure
- `source_code/`: Jupyter notebook with the full analysis
- `outputs/`: charts and tables from the notebook
- `report/`: written report (PDF)
- `data/`: dataset file 

## Tools Used
Python, pandas, matplotlib, Google Colab

## How to Run
1. Open the notebook in Google Colab or Jupyter
2. Upload the dataset file
3. Run all cells in order