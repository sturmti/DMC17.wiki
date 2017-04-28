In order to generate a baseline for our regression problem, we used the Default Model within the Cross Validation operator. As a mean of measuring the performance, we applied the root mean squared error (RMSE).
We observed that the median (= 0.00) performed slightly worse than the average (= 3.75); latter yielded a RMSE of 10.238.

For the purpose of comparing the resulting RMSE, we additionally computed Gradient Boosted Tree (GBT) with the default settings. This was also one of the few regression models applicable without any further preprocessing steps. 'Basket', 'Click', and 'Order' were deselected due to the provided test data set. GBT achieved a RMSE of 9.679.

As stated in the session on the 25th of April, we test the models now always on the third month. Applying this approach, the RMSE changed slightly. The average is now 3.39 with a **RMSE of 10.270**. See Process R1_01_Default_Baseline.
The quantity regression approach was also tested with the default model. It yielded a RMSE of 18.612. See Process R1_01_Default_Baseline_Quantity.