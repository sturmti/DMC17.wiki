This chapter gives an overview of Rapidminer process. A table, in order to describe the process shortly, is provided:


Instruction: 
For every process in rapidminer, document the best result in the format below. 

- Start with the process # and name and the best RMSE Result and Accuracy.
- Then answer the points 1) to 6) and 
- add a conclusion. What needs to be further investigated? What can be excluded?? Anything of importance.
- The intermediate results for the classification step are documented here: [Processes - Intermediate Results Classification](https://github.com/sturmti/DMC17/wiki/Processes---Intermediate-Results:-Classification).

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
