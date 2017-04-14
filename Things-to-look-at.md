**NOTE:** This page can be used to list some ideas that might be interesting (but don't forget to discuss them in our meetings)

## train.csv
* Because of the flexible pricing, have a look at the mean and max difference for single products or product types. Are there any stable product types? Are there products that differ a lot over time?
* Check the most popular and most unpopular products (= products with min/max total number of order)
* Are there products that get a lot of clicks but never encounter any other events (basket or order)? -> (Which properties/prices do they have?)
* Are there products that get often added to baskets but get (almost) never ordered? -> (Which properties/prices do they have?)

JOINING
-> LEFT JOIN ON train.csv

EVALUATION
-> Minimize Squared Error Measure



2 Step Prediction Model
1. Predict type of action
2. Predict revenue

You can try to predict either directly the revenue or the number of ordered instances
Should have a look at the meaning of the product groups -> Might be a hierarchy, check if you can google and find a catalog or something to find out what they actually mean

Have a look at the distribution!
Get a feeling for quantity of missing values
Compare the testing and training set -> E.g. are there products in the testing set that are not in the training set?


1. Create as many features you can think of (e.g. how many percent is the current store more expensive than the competitors, create aggregations (e.g. price variance over time))
2. 
