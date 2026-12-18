# California Housing Price Prediction

Hands-on practice with linear regression using scikit-learn.

## Steps
- Explored the data (summary statistics, histogram, correlation heatmap)
- Split the data 80/20 (random_state=42)
- Trained and evaluated a linear regression model

## Results (test set)
| Metric | Value |
|--------|-------|
| MAE    | 0.533 |
| RMSE   | 0.746 |
| R²     | 0.576 |

Prices are in units of $100,000.

## Limitations
- The data is from the 1990 census.
- House values are capped at about $500,000.
- The relationships may not be linear.

## Libraries
pandas, numpy, matplotlib, seaborn, scikit-learn
