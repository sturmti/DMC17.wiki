## First step: Classification of transactions

1) Does the transaction yield a revenue? "TRUE" or "FALSE" (order flag)
2) Which outcome yields the transaction? "click", "basket", or "order"
3) With which probability does the transaction yield a revenue?

For each question different features and different algorithms can be tried 
- Classification results [Collecting results](https://github.com/sturmti/DMC17/wiki/Collecting-Results)

## Second step: Predicting the amount of revenue (Regression)
1) What is the forecasted revenue without prior classification?
2) If the transaction yields a revenue, what will be the amount of revenue generated? 
3) If the transaction yields a revenue with a certain probability, what will be the amount of revenue generated?

For each question different features and different algorithms can be tried
- Regression results


Disadvantage: errors in the first selection have an impact on the second step.

## Third step: Predicting the amount of revenue per day (Trend Analysis)
1) How does the revenue change over time?
2) Can we use this Trend Prediction to adapt the prediction?