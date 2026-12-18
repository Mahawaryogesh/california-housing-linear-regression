# California Housing Price Prediction

Hands-on practice with linear regression in scikit-learn, with a random forest for comparison.

## Objective

Predict the median house value of California census block groups from demographic, housing and location features.

## Dataset

Loaded with `sklearn.datasets.fetch_california_housing` (1990 census).

- 20,640 rows, 8 numeric features and 1 target
- No missing values
- Target `Price`: median house value in units of $100,000, capped at 5.00001

| Feature | Description |
|---------|-------------|
| MedInc | Median income (tens of thousands of dollars) |
| HouseAge | Median house age |
| AveRooms | Average rooms per household |
| AveBedrms | Average bedrooms per household |
| Population | Block group population |
| AveOccup | Average household members |
| Latitude | Latitude |
| Longitude | Longitude |

## Workflow

1. Explored the data with summary statistics, a price histogram, a correlation heatmap and a location map
2. Split the data into 80% training and 20% test sets (`random_state=42`)
3. Trained and evaluated a linear regression model
4. Compared it with a random forest and checked feature importance

## Results (test set)

| Model | MAE | RMSE | R² |
|-------|-----|------|----|
| Linear Regression | 0.533 | 0.746 | 0.576 |
| Random Forest | 0.328 | not computed | 0.805 |

Linear regression MSE: 0.556

### Linear regression coefficients

Intercept: -37.023

| Feature | Coefficient |
|---------|-------------|
| MedInc | 0.448675 |
| HouseAge | 0.009724 |
| AveRooms | -0.123323 |
| AveBedrms | 0.783145 |
| Population | -0.000002 |
| AveOccup | -0.003526 |
| Latitude | -0.419792 |
| Longitude | -0.433708 |

## Observations

- The linear model explains about 58% of the variation in test-set prices.
- The random forest reduces MAE by about 38%, likely because it captures nonlinear patterns, including location.
- Median income is the most important feature in the random forest (about 0.52).
- Higher prices cluster along the coast, especially around the San Francisco Bay Area and Los Angeles.

## Limitations

- The data is from 1990, so predictions do not reflect current prices.
- The price cap hides the true value of expensive areas.
- Results come from a single random train/test split.
- Correlated features, such as AveRooms and AveBedrms, make individual coefficients harder to interpret.

## How to run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
jupyter notebook
```

Open the notebook and run all cells. The dataset downloads automatically on first use.
