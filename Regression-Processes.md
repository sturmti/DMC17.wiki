This page is for regression processes and results for the **two step model**.

We hereafter assume, the classification perfectly predicts the order flag.

| Category                          |                      |                                  |
| ------------                      | -----------          | -------------                    |
| (1) Label                         | Revenue [ ]          | Quantity [ ]                     |
| (2) Process                       | Regression only [ ]  | Classification + Regression [ ]  |
| (3) Evaluation                    | M1+M2 --> M3 [ ]     | Other [ ] : Which?               | 
| (4) Algorithm/Model               | GBT [ ]              | Other [ ] : Which?               |
| (5) Input-Data - Feature choice | Which not included?  |                                  |
| (6) Input-Data - Scope choice   | All [ ]              | Sample [ ] : Which?              |

Conclusion: --

---------

**RMSE 4.640**
R1_03_Regression for R2_Avg Quantity

| Category                          |                      |                                  |
| ------------                      | -----------          | -------------                    |
| (1) Label                         | Revenue [x]          | Quantity [ ]                     |
| (2) Process                       | Regression only [ ]  | Classification + Regression [x]  |
| (3) Evaluation                    | M1+M2 --> M3 [x]     | Other [ ] : Which?               | 
| (4) Algorithm/Model               | GBT [x]              | Other [ ] : Which?               |
| (5) Input-Data - Feature choice | Which not included?  | actionType, basket, click, hasRevenue, quantity                               |
| (6) Input-Data - Scope choice   | All [x]              | Sample [ ] : Which?              |
 
Conclusion: Manually 'predicting' revenue for order = 0 and average quantity = 1 improves the result slightly.

Not applying the model for the products with a average quantity of 1 seems reasonable. However, it is interesting to notice that from day 23-63 there are 8,072 products with a avg. of 1 and in comparison from day 23-92 there are only 7,858 products. Thus, we mislabeled about 200 products. 

**RMSE 4.790**
R1_03_Regression for R2_GBT

| Category                          |                      |                                  |
| ------------                      | -----------          | -------------                    |
| (1) Label                         | Revenue [x]          | Quantity [ ]                     |
| (2) Process                       | Regression only [ ]  | Classification + Regression [x]  |
| (3) Evaluation                    | M1+M2 --> M3 [x]     | Other [ ] : Which?               | 
| (4) Algorithm/Model               | GBT [x]              | Other [ ] : Which?               |
| (5) Input-Data - Feature choice | Which not included?  | actionType, basket, click, hasRevenue, quantity                               |
| (6) Input-Data - Scope choice   | All [x]              | Sample [ ] : Which?              |

**RMSE 4.818**
R1_03_Regression for R2_Salesindex

| Category                          |                      |                                  |
| ------------                      | -----------          | -------------                    |
| (1) Label                         | Revenue [x]          | Quantity [ ]                     |
| (2) Process                       | Regression only [ ]  | Classification + Regression [x]  |
| (3) Evaluation                    | M1+M2 --> M3 [x]     | Other [ ] : Which?               | 
| (4) Algorithm/Model               | GBT [x]              | Other [ ] : Which?               |
| (5) Input-Data - Feature choice | Which not included?  |                                  |
| (6) Input-Data - Scope choice   | All [x]              | Sample [ ] : Which?              |

Conclusion: Splitting the model depending on the salesindex seems to not improve the result (at least for GBT).