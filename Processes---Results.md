This chapter gives an overview of Rapidminer process. A table, in order to describe the process shortly, is provided:


Instruction: 
For every process in rapidminer, document the best result in the format below. 

- Start with the process # and name and the best RMSE Result and Accuracy.
- Then answer the points 1) to 6) and 
- add a conclusion. What needs to be further investigated? What can be excluded?? Anything of importance.
- Classification Results (two-step approach): [Order Prediction Processes](https://github.com/sturmti/DMC17/wiki/Order-Prediction-Processes).
- Regression Results (two-step approach): [Regression Processes](https://github.com/sturmti/DMC17/wiki/Regression-Processes).

| Category                          |                      |                                  |
| ------------                      | -----------          | -------------                    |
| (1) Label                         | Revenue [ ]          | Quantity [ ]                     |
| (2) Process                       | Regression only [ ]  | Classification + Regression [ ]  |
| (3) Evaluation                    | M1+M2 --> M3 [ ]     | Other [ ] : Which?               | 
| (4) Algorithm/Model               | GBT [ ]              | Other [ ] : Which?               |
| (5) Input-Data - Feature choice | Which not included?  |                                  |
| (6) Input-Data - Scope choice   | All [ ]              | Sample [ ] : Which?              |

Result + Conlusion
----------------------------

Best Result on top!!!

## 001 Baseline --> RMSE 10,2
1) Revenue
2) Regr only
3) Crossfold Validation
4) Default Model
5) No additional features
6) All examples

**Conclusion: Still a lot of potential, i.e. two step approach?, different algorithms, features to be included.** (Daniel + Alex)

## R1_03_GBT --> RMSE 9,702

| Category                          |                      |                                  |
| ------------                      | -----------          | -------------                    |
| (1) Label                         | Revenue [x]          | Quantity [ ]                     |
| (2) Process                       | Regression only [x]  | Classification + Regression [ ]  |
| (3) Evaluation                    | M1+M2 --> M3 [x]     | Other [ ] : Which?               | 
| (4) Algorithm/Model               | GBT [x] Number of trees: 40, number of bins: 25, maximal depth: 8| Other [ ] : Which?         |
| (5) Input-Data - Feature choice | Which not included?  | actionType, basket, order, click, hasRevenue, quantity                         |
| (6) Input-Data - Scope choice   | All [x]              | Sample [ ] : Which?              |


R1_03_GBT_Quantity --> RMSE 9,740

| Category                          |                      |                                  |
| ------------                      | -----------          | -------------                    |
| (1) Label                         | Revenue [ ]          | Quantity [x]                     |
| (2) Process                       | Regression only [x]  | Classification + Regression [ ]  |
| (3) Evaluation                    | M1+M2 --> M3 [x]     | Other [ ] : Which?               | 
| (4) Algorithm/Model               | GBT [x] Number of trees: 40, number of bins: 25, maximal depth: 8 | Other [ ] : Which?               |
| (5) Input-Data - Feature choice | Which not included?  | actionType, basket, order, click, hasRevenue, revenue                          |
| (6) Input-Data - Scope choice   | All [x]              | Sample [ ] : Which?              |

Conclusion: In comparison with the revenue approach, the quantity approach performs clearly worse!

## R1_10 Sliding Time Evaluation Batch Window --> RMSE 9,3
1) Revenue
2) Regr. only
3) Batch Sliding Time Window with day attribute as role "batch"
4) GBT (standard parameters)
5) Original attributes (no generated features)
6) Examples: All

**Conclusion: Batch Sliding Time should be used.** with the "normal" sliding time Window-Operator the evaluation took for ages (I couldn't finish one single run on my machine.) It takes a day for training and the next day for testing. 
**We should still check on how to adapt the operator / process to get the results for the third month!!** As requested by Heiko. An idea would be to use an attribute "month" as the batch operator.... or maybe week?
