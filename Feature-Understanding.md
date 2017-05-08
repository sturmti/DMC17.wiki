**NOTE:** This page should be used to list helpful insights/information about single features to get a better understanding of our features.

## Pid
### Unique Values Comparison between train & class data
--> Train data contains **21,928** unique pids  
--> Class data contains only **20,525** unique pids (so **1,403 pids less**)

* Train data contains **1503** unique pids that are not contained in the class data
* Class data contains **100** unique pids that are not contained in the train data

**Next Steps / Open Issues:**  
So we should think about 2 things:  
* It might be the best to just **remove the records that are only contained in the train data set** (overall 1503 products).
* We have to think about how we have to **handle the 100 products that are only contained in the class data set**. We might have to predict the sold quantity for them based on products that are similar to them.

### Same Products (but with different sizes) & very similar products
By simply looking at the item data, it's pretty obvious that we have (a lot) of products that are basically the same but differ in size. Their pids also follow directly after each other, so it's also pretty likely that they got inserted in the system together/right after each other (as you would do with different sizes of the same product).  
For example you can have a look at the following items:

* pids: **316, 317, 318:** Must be the same product with different package sizes (30, 60 and 120 pieces per product)
* pids: **293, 294, 295:** Must be the same product with different package sizes (20, 50 and 100 pieces per product)
* pids: **254, 255:** Must be the same product with different package sizes (10 and 20 pieces per product)

However, surprisingly, the set also contains products that have exactly the same value for each feature in the items.csv (also the rrp is exactly the same) but have a different pid.  
Some examples:

* pids: **242, 243, 244**
* pids: **304, 305**
* pids: **344, 345, 346**
* pids: **180, 181, 182, 183**

**Thesis:** These records might be incorrect records or just very similar products.  
**Result:** These products (at least the 4 examples above) have different means for quantity and price (in the joined data set). So these **might not be incorrect (=doubled) records**!

Furthermore, we also have products which have exactly the same value for each feature in the items.csv and only have different rrps (and pids). These products might be variations of a certain "base product".  
An example:

* pids: **290, 291, 292**


**Open for Discussion:**

* New Feature: We could introduce a new feature for at least the products of the first case which indicates if the products are the same product (and only differ in size)
* Why are there so very similar products? What could this be?

# Day
## Weekday
I created the feature weekday based on day (values: 1, 2, 3, 4, 5, 6, 7).  
If you count the lines with order=1 for every of the 7 values, then you get the following relative (absolute) values (absolute sum = 705090):  
* 1: **0.116** (absolute: 82082)
* 2: **0.09** (absolute: 63677)
* 3: **0.164** (absolute: 115752)
* 4: **0.172** (absolute: 121246)
* 5: **0.168** (absolute: 118482)
* 6: **0.154** (absolute: 108887)
* 7: **0.135** (absolute: 94964)

**Next Steps:**  
We could also have a look at the relative distribution of clicks, baskets and overall actions.

## Price
### Relation between price and availability
|                              |     1    |     2    |     3   |    4   |
| ---------------------------- | -------  | -------- | ------- | ------ |
|  mean(price ~ availability)  |   13.63  |   15.84  |  17.21  | 16.56  |
| median(price ~ availability) |   9.85   |   11.01  |  13.12  | 12.43  |

NOTE: *"price ~ availability"* means price dependent on availability  

**Price Quantiles w.r.t. Availability:**  

| Availability |  0%  |  25%  |  50%  |  75%  |  100%  |
| ------------ | ---- | ----- | ----- | ----- | ------ |
|      1       | 0.02 | 5.85  | 9.85  | 16.45 | 230.94 |
|      2       | 0.04 | 6.90  | 11.01 | 18.81 | 340.64 |
|      3       | 0.07 | 6.39  | 13.12 | 20.85 | 378.84 |
|      4       | 1.28 | 6.00  | 12.43 | 20.15 | 230.94 |

### Conclusion
This rough analysis shows that there might be a correlation between price and availability. Overall (although there are some exceptions) based on the mean, median and quantiles of the price w.r.t. the availability, there appears to be an increasing trend from availability levels 1 to 3 and a decreasing trend from 3 to 4.

### Further Analysis
We should have a look at these trends on a more detailed level (e.g. based on pid or product group) and combined with other features.

## AdFlag
Shows if an item is part of an advertising campaign. That is true in 31,8% of our training lines and 33,4% of our test lines.

**Advertisement has large influence on whether a product is bought:**

 |     | Advertising | No Advertising |
 | --- | ----------- | -------------- |
 |Click| 44,4% | 63,5% |
 |Basket| 23,3% | 14% |
 |Order| 32,2% | 22,5% |

**As a consequence of that an advertisement increases the mean quantity:**

 |               | Advertising | No Advertising |
 | ------------- | ----------- | -------------- |
 | Mean Quantity | 0,431 | 0,317 |


## Availability
Possible meaning of possible values:
* 1 - is a sign for available in storage
* 2 - can be delivered in the next days
* 3 - needs a few more days to be delivered 
* 4 - is in general not available at the moment

Very unbalanced distribution:
* 1: occurs 2.515.572 times (91,3% of overall) --> leads 55,6% to click, 17,6% to basket, 26,8% to order
* 2:   185.194 --> 75% click, 10,4% basket, 14,6% order
* 3:    44.893 --> 78% click, 12% basket, 10% order
* 4:    10.344 --> 99,8% click

**Interesting** is that the day of the transaction seems to have a general impact on availability status:
It is more likely that a product is not available on later days...
Average of day:
* 1: 49.8, 
* 2: 50.6, 
* 3: 51.1, 
* 4: 59.16

Furthermore you can observe that there is an advertisement in ~ 35% of the available products, but less than 10% for each of the other availability status.

For many products the availability state does not change over time:
15000 products have always the same availability state
- 7900 times state 1
- 5700 times state 2
- 1300 times state 3
- 100 times state 4

For product groups there is no clear trend ... only groups with a few members have always the same availability state or a low standard deviation, but this is no group effect


## Competitor Price
### Missing Values
* In training set 100.687 lines have no competitorPrice --> 3,65%
* In test set 38.005 lines have no competitorPrice --> 3,14%
* PIDs can have lines with and without competitorPrice --> changes over time
* Days can have lines with and without competitorPrice --> depends on product
* No real specialties about lines with missing competitor price except that they are a little bit more often "Click-lines"

### Additional Missing/Error Values
In the train set, there are 976 entries (based on 84 unique PIDs) with customerPrice = 0. A price of 0€ is suspicious because it's of course way too low. 
If you have a closer look at the customerPrice changes (as plots) for some of those 84 PIDs, then you can easily see that these 0 values are certainly outliers:

<img src="https://github.com/sturmti/DMC17/blob/master/Pictures/plot_line_competitorPrice_over_Time_PID%3D10886.png" width="300">
<img src="https://github.com/sturmti/DMC17/blob/master/Pictures/plot_line_competitorPrice_over_Time_PID%3D15424.png" width="300">
<img src="https://github.com/sturmti/DMC17/blob/master/Pictures/plot_line_competitorPrice_over_Time_PID%3D8864.png" width="300">

### Possible strategies to handle these values:  
* remove the 0 values and handle them as missing values
* use the last or next given competitorPrice (whichever is the closest in time) 
* use some average (mean or median) as a replacement

## Unit

Unique values (with possible meaning):
* **ST:** Stück
* **P:** Paket (?!)
* **G:** Gramm
* **KG:** Kilogramm
* **ML:** Milliliter
* **L:** Liter
* **CM:** Centimeter
* **M:** Meter  
### Distributions in the *items set* only (items.csv):  
|     unit     |     ST    |   P   |   G   |   KG   |   ML  |  L    |   CM    |   M   | 
| ------------ | --------- | ----- | ----- | ------ | ----- | ----- | ------- | ----- |
| absolute Dis |   10061   |  134  | 3878  |    6   | 7914  |  28   |    1    |  13   |
| relative Dis | 0.4565918 | 0.006 | 0.176 | 0.0001 | 0.359 | 0.001 | 0.00001 | 0.001 |  

### Distributions in the *joined set* (trainItems.csv)
|     unit     |     ST    |   P   |   G   |   KG   |   ML  |  L    |   CM    |   M   | 
| ------------ | --------- | ----- | ----- | ------ | ----- | ----- | ------- | ----- |
| absolute Dis |  1332256  | 19824 | 472390| 178    | 927879| 2613  |  272    | 591   |
| relative Dis |  0.4834   | 0.0072| 0.1714| 0.0001 | 0.3367| 0.0009| 0.0001  | 0.0002|  

**Problem:** The distribution is very unbalanced: "ST", "ML" and "G" together have a distribution of 0.9915. 
As you can see in the first table, this basically results from the unbalanced product offering. The relative distributions in the 2 files are very similar which can be explained: the probability to interact (click, basket or order) with a "ST" product is way higher than with a "CM" product.

* **Solution #1:** Transform (with the dependent features) KG to G, L to ML, M to CM and P to ST to reduce the number of unique values. **BUT:** It seems to be impossible to transform P to ST because we don't know how many pieces are in one box!
* **Solution #2:** balance the distribution with binning (note: relative distribution of each bin in brackets): 
  * **2 bins:** ST (0.4834) and notST (0.5166)
  * **3 bins:** ST (0.4834), ML (0.3367) and other (0.1799)  
* **Solution #3:** Remove records with values that have a too small distribution:  
KG (178), CM (272), M (591), L (2613)  
--> remove 3654 records or 1041 records (only KG, CM & M)

## Content
### Values in general:
* Overall 548 unique values
* Represent quantities w.r.t. the corresponding unit value (Stück, Kilogramm, Centimeter, etc.) of each record
* Represent numbers but have to be seen as nominals (because there are not only values like "30" but also like "2X50")

### Values w.r.t. unit types:
* **ST:** *202* unique values; contains *integers* and *nominals* (like "2X30"); contains **1 suspicious value:** *"PAK"* -> could be a wrong value indicating that it should be unit = "P"
* **P:** *1*; *2*
* **G:** *285* unique values; contains *integers*, *floats* and *nominals*  (like "3X10" or "20X5.7"); contains **1 suspicious value:** *"L   125"* (in 128 records) -> could be a wrong value indicating that it should be unit = "L"
* **KG:** *1.5*; *1*; *5*
* **ML:** *314* unique values; contains *integers*, *floats* and *nominals* (like "3X10" or "40X0.5") 
* **L:** *1*; *1X0.5*; *1X2*; *10*; *1.5*; *2*; *5*
* **CM:** *100X220*
* **M:** *30*; *50*; *40*; *1X5*; *35*; *20*  

### Meaning of the nominals:
* **First number:** represents the number of packages or pieces (= Integer) 
* **Second number:** represents the quantity (depending on the unit this can be integer or float)

### Conclusion:
We can create 2 features out of this by splitting up the nominals (e.g. "40X0.5"): 
* **numberOfPackages:** Represents the first number of the nominals -> number of packages of each product
* **quantityByPackage:** Represents the second number of the nominals -> quantity w.r.t. the unit by each packages  

**NOTE:** For records that only have a single number as value for the content feature, we should assume numberOfPackets = 1.

## Pharm Form
### Values in General
* 278 unique values
* most often are TAB, CRE, KAP
* Case-sensitive --> need to join e.g. Tab & TAB
* Darreichungsform:http://www.ifaffm.de/mandanten/1/documents/02_ifa_anbieter/richtlinien/IFA-Richtlinien_Darreichungsformen.pdf
* Aggregation on pharmForm Groups based on physical condition --> Further features may be possible.
 
### Missing Values
* 2327 out of 22035 items have no pharmForm
* Especially items with content "1" or "2" and unit "ST" tend to be more often of undefined pharmForm
* 97% of the items with missing pharmForm have a salesIndex of "53" whereas just 55,7% of the items with maintained pharmForm have a salesIndex of "53"
* Items with missing pharmForm Value are not homogenous and should not be handled as own pharmForm

## Generic Product
Höchstwahrscheinlich handelt es sich um ein Flag, das angibt, ob das Produkt ein Generikum ist. Generika sind "Nachahmer-Produkte", die von Firmen verkauft werden, die das entsprechende Präparat nicht erforscht haben, sobald der entsprechende Patentschutz abgelaufen ist. (Z.B. Acetylsalicylsäure (Aspirin) ist heutzutage auch in vielen anderen Medikamenten enthalten)

* Alle Generic-Products haben (ohne Ausnahme) einen Sales-Index von 40
* Generika sind im Durchschnitt preiswerter als andere Produkte; wird also vermutlich ein relevanter Wert bei der Revenue-Prediction sein

## Sales Index
Dispensing Regulation Code --> in which amounts can a product be sold  --> influence on quantity --> influence on revenue
Possible Values:

|    | percentage of all products | percentage of all orders | meaning | pharmForm |
| -- | -------  | -------- | ------- | ------ |
| 53 |   60%  |   38%  |  without restrictions  | e.g. sanitary pads, tampons, bonbons, lancets, needles, ...  |
| 40 |   35%   |   57,4%  |  prescription required  | e.g. infusion materials, injection materials, ...  |
| 52 |   4,5%   |   3,6%  |  ?  | 13,8% tea and 11,8% filter bags  |
| 44 |   0,6%   |   1%  |  ?  | many tablets, ... --> nothing suspicious  |

Daily quantity average per salesIndex:
<img src="https://github.com/sturmti/DMC17/blob/master/Pictures/average_Quantity_by_salesIndex.jpg" width="900">

Daily quantity standard deviation per salesIndex:
<img src="https://github.com/sturmti/DMC17/blob/master/Pictures/standard_deviation_Quantity_by_salesIndex.jpg" width="900">

## Group ID
The field group ID in the items.csv table contains a string with numbers and letters.  
Ideas for the meaning of the group could be a product group in terms of main protein (or main ingredient, i.e. searchin in google for "2FOI" (the most frequent group) brings you 
or the combination of different acronyms stands for some other general information about the product group. 
However, these digits do not seem to be independent, since all possible combinations would be 1Mio possibilities and we 'only' observe 522 different groups. 

### Unique Values Comparison between train & class data
* The **train data** (joined with the items data) contains **533** different product groups.
* The **class data** (also joined with the items data) contains only **527** different product groups.

The ***train data*** contains the following **additional product groups**:
* **11OK0EOZ**
* **17OK**
* **14OZ11**
* **1DOI4FOH**
* **11OSF0OK**
* **18OZ0**  

The ***class data*** **does not contain any additional groups** that are not contained in the train data.

**HOWEVER:**  
It makes more sense to have a look at that in a more detailed way. See section *"Unique Values Comparison between train & class data"* under chapter *"Pid"* for a more detailed insight. 

### Observations

* **"2G" vs "18OI0EOI"**: 2 digits min, 8 digits max
* **at the 3rd position often an O**: 95% of all entries  
--> Thus evaluation per digit and looking at the combination of different values for the positions
* **1digit:** values "1", "2"  
--> no empty values
* **2digit:** 15 different values  
--> no empty values
* **3digit:** 3 diff values  
--> 305 empty values (entries with only 2 digits)
* **4digit:** 10 diff values  
--> 305 empty values  

**=> Conclusion:** It might be good to look at the GroupID in groups

* **1+2digit:** 21 diff values  
--> 9 combinations of digit 1 and 2 do not exist
* **3+4digit:** 16 diff values  
--> 14 combinations of digit 3 and 4 do not exist

### Analysis for digits 5 to 8
* **digit5:** 15 diff values  
--> 4.394 empty
* **digit6:** 13 diff values  
--> 16376 --> digits 6 and higher do not exist for 74% of the entries
* **digit7:** 6 diff values
* **digit8:** 10 diff values

### Combining digits:
* **7+8:** 34 diff values out of 60 (only 2 have more than 500 entries, 12 more than 100 entries)
* **5+6:** 53 diff values (expected possible would be 195)
* **1+2+3+4:** 87 diff values (from 336 possible = 21*16)

### Analysis
1) Assumption - REJECTED: Die Informationen aus den unterschiedlichen Digits der Produktgruppe können in unterschiedlicher Höhe die Prognosegenauigkeit beeinflussen --> i.e. extracting the most relevant ones and removing the rest could lead to a better classification of revenue (TRUE, FALSE)  
2) Assumption - TBD: Die Klassifizierung oder Regression wird besser, wenn ich die Produktgruppen nach Häufigkeit des Auftretens einteile --> i.e Die Häufigkeit von Gruppen ("Dauerbrenner", "Sonderfälle", ...) kann die Prognosegenauigkeit beeinflussen
3) Assumption - PARTIALLY REJECTED: Die Produktgruppe sagt etwas über das Medikament (z.B. Wirkstoff) aus, und daraus ließe sich etwas über die Krankheit sagen? ... Ist ein Effekt auf die Klassifizierung denkenswert?


Results (so far):
- The group attribute was important in the classification of revenue YES vs NO (same as oder TRUE vs FALSE).
- Extracting information from single digits and combinations of them didn't improve classification of order (TRUE vs FALSE). --> Assumption 1 doesn't hold
- Einzelne Werte wie "18O" und "2FOI" konnten als Proteine gefunden werden, aber flächendeckend konnte ich die Produktgruppen nicht eindeutig zuordnen (2hrs research on google)

## Category
### Values in General
* Main Shop Category
* 409 unique integer values

### Missing Values
* 4627 items have no category value
* Items with missing category value are not very different from rest of data set except for the pharmForm: 

 | PharmForm Value | Percentage of Maintained Items | Percentage of Items with missing Category |
 | --------------- | ------------------------------ | ----------------------------------------- |
 | - | 9,725% | 13,702% |
 | KAP | 6,118% | 8,537% |
 | CRE | 7,456% | 5,187% |
 | TAB | 9,817% | 5,079% |
 

## Campaign Index
 |     Value     |     Absolute    |   Relative   | 
 | ------------ | --------- | ----- |
 | A |  350  | 1,588% | 
 | B |  738   | 3,349% |
 | C |  250   | 1,135% |
 | - |  20697   | 93,93% | 

* **Missing Values** in this case can be an indication for no campaign and should therefore be handled as own group (e.g. "NONE").
* Maybe this is related to "Abgabekategorien" - https://de.wikipedia.org/wiki/Abgabekategorie

## rrp
* rrp is the official abbreviation for **"recommended retail price"**
* **Excerpt from Wikipedia:**  
*"The ... recommended retail price ... of a product is the price at which the manufacturer recommends that the retailer sell the product. The intention was to help to standardise prices among locations.  
While some stores always **sell at**, **or below**, the suggested retail price, others do so only when items **are on sale or closeout/clearance**."*  
* **Possible assumptions/relations:**  
  1. Although rrp is just a recommendation, the reseller always sells the product for a price which is **equal or less** the rrp but is never **higher**. Based on this assumption, the rrp can be seen as the **highest possible price for a product** that the reseller will use.  
**Analysis Result:** This assumption **does NOT hold entirely**. However, for the majority of the prices (~ 98.81%) it holds (see next table). 

  2. There might be a relation between price and availability: The less products are available, the less they will cost because the retailer tries to achieve clearance of this product.  
**Analysis Result:** It appears that this assumption holds for availability = 4 (not for 1 to 3). See chapter "Price" for more details. 

|                                | (rrp - price) > 0 | (rrp - price) = 0 | (rrp - price) < 0 |
| ------------------------------ | ----------------- | ----------------- | ----------------- |
| abs. distribution: rrp - price |      2703872      |       19284       |        32847      | 
| rel. distribution: rrp - price |      0.9811       |       0.007       |       0.0119      |

* **Data insights:**  
  * **Comparison price & rrp:** The first of the above assumptions holds for the reseller. The **price** is not only **never higher** but, even more important, **always lower** than the **rrp**.
  * **Comparison competitorPrice & rrp:** 
  * **Correlation between availability & price:** 

## TOP Revenue Products - Insights
Some insights about the TOP 5 Products giving the highest total revenue:

|  PID  | Total Revenue |   Single Price   | Sold x times | Rank | Sold in x transactions | Rank |
| ----- | ------------- | ---------------- | ------------ | ---- | ---------------------- | ---- |
| 16641 |  ~115.400,00  | 18,70 (expens.)  |    ~6.200    |  6th |         ~4.900         |  2nd |
| 17226 |   ~89.300,00  | 25,19 (expens.)  |    ~3.500    | 16th |         ~2.100         | 22nd |
|  2491 |   ~60.200,00  |  2,70 (cheap)    |   ~22.300    |  1st |         ~8.500         |  1st |
| 17316 |   ~59.100,00  | 35,05 (expens.)  |    ~1.700    | 52th |         ~1.500         | 39th |
| 12940 |   ~56.000,00  | 24,09 (expens.)  |    ~2.300    | 34th |         ~1.500         | 43th |

Though the most expensive products have a Single Price of 375,- (which is obviously much more than our TOP5 Products), they are nearly never sold. Many of the most expensive products are only sold a few times. Thus, the Rank of the Single Price is not given here - it is very high for all of this products :).

We have 82 products that have a orderRatio of 1 (so every time they occur in the training set its an order transaction). The sum of lines in which they occur is between 1 and 5.

All these insights are based on the Training Set as we do not have the required data in the Test Set.

Fun Fact: We have one Product (PID 2655) which is clicked very ofen but is sold very rarely.

## LOW Revenue Products - Insights
In general wie should keep in mind that ~3.100 of our ~22.000 products are never sold. Thus, 14% of all products never give any revenue!

If we filter this never-bought products out and afterwards compare the products that are relatively often bought with the ones who are relatively rare bought we can see that the rrp seams to have the most prominent influence on how often a product is ordered in relation to its click and basket lines --> There is a slight **negative correlation between the rrp and the ratio of how often a product is bought and how often not**. Besides that I did not find any other characteristics of our low revenue product.

## Correlation Matrix - For order, flag and revenue
In this section will given a overview about the correlation based on revenue, order and flag to our self created features.

Dependencies between the features, which is relevant for order oder which features has impact on the revenue, couldnt be selected with the correlation matrix only.

Generell features with correlation -- not evaluated:
revenue -- click, order, actionType. hasRevenue
order -- click, revenue, actionType, hasRevenue
flag -- pid

This features has a higher value than 0,100 in the correlation matrix.

Otherwise, there are no potential correlation between revenue, flag and order to our self created features.
A correlation has only relevance if the value are higher than 0,100.
But if we look hat the given attributes from DMC17 there are some correlation for revenue and order. One of these correlations are the actionType.

For more and better response it is usefull to create new features based on reveneu + feature , oder  features.

## Intra Day Feature

It is possible to see a clear intra day trend for the different sales indices and the adflag.
![Average Day](https://github.com/sturmti/DMC17/blob/master/Pictures/Average_Day_Order.png)
![Day 65](https://github.com/sturmti/DMC17/blob/master/Pictures/Day_65_Order.png)