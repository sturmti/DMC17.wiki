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

**RMSE 4.644**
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


**RMSE 4.824**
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