**NOTE:** This page should be used to describe the features that we've created.

# Solely based on train.csv
## Based on: revenue, price
* **quantity:** quantity of ordered products, NA if action is click or basket  
(= revenue / price)

## Based on: click, basket, order
* **actionType:** indicates if the action was a click, basket or order in one single feature (values: "click", "basket", "order")

## Based on: price and competitorPrice
* **diffPriceCompetitorPrice:** Difference between price and competitorPrice  
(= price - competitorPrice)
* **ratioDiffPriceCompetitorPriceToPrice:** Ratio of diffPriceCompetitorPrice to price  
(= diffPriceCompetitorPrice/price)
* **ratioDiffPriceCompetitorPriceToCompetitorPrice:** Ratio of diffPriceCompetitorPrice to competitorPrice  
(= diffPriceCompetitorPrice/competitorPrice)
* **priceNorm:** Normalized price  
(= price/max(price))
* **competitorPriceNorm:** Normalized competitorPrice  
(= competitorPrice/max(competitorPrice))
* **factorizedRelationPriceCompetitorPrice:** Indicates the relation between price and competitor price (e.g. price < competitorPrice) with 3 corresponding ordered factors: "lower", "equal", "higher" (and NA if either price or competitor is NA)
* **maxPrice:** max price per pid
* **minPrice:** min price per pid
* **maxMinPriceVariance:** maxPrice - minPrice (= absolute variance per pid)
* **maxMinPriceVarianceRatioToMaxPrice:** maxMinPriceVariance/maxPrice 
(= relative maxMinPriceVariance ratio to maxPrice per pid)

## Based on: price and pid
* **meanPricePerProduct**: mean price for each product (= for each pid) over time
* **highestPrice**: highest price overtime
* **LowestPrice**: loweste price overtime
* **variance(Price)**: price variane overtime
* **has competitor**: Is a competitor price available?

## Based on: click, basket, order and pid
* **productOrderCounter**: Number of order transactions with a certain product in train data
* **productOrderRatio**: productOrderCounter/productActionCounter

## Based on: pid
* **Frequently bought products**: Think about how to calculate frequently bought items. (Was the Products bought during the last three days?)
* **productActionCounter**: Number of transactions (click, basket, order) with a certain product in train data

## Based on: day
* **date:** containing the date, based on: *day=1* <=> *date=2016-10-01*
* **weekday_number:** indicator for weekday as numbers: 1 to 7
* **weekday_name:** indicator for the name of the weekday based on date (e.g. "Monday")
* **week:** indicator for week number: 1 to 13
* **monthHalf:** indicator if first or second half of a month. Values: 1, 2. Classification based on official definition: first half from 1 to 15 and second half from 16 to rest of month
* **month:** indicator of month number. Values: 1 to 3
* **holiday:** indicator if given day is a holiday. Handled holidays: 2016-10-03, 2016-10-31, 2016-11-01, 2016-12-25, 2016-12-26
* **weekend:** indicator if given day is on a weekend (= Saturday or Sunday)

# Solely based on items.csv
## Based on: unit
* **unit_is_ST:** Bins the unit feature into 2 bins: 0 and 1 (with 1 indicating: unit == "ST")
* **unit_ST_ML_OTHER:** Bins the unit feature into 3 bins: "ST", "ML" and "OTHER"
* **SameProductAttributes:** All products with the same product attributes
* **GroupSizeSameProductAttributes:** Counts how many products belong to such a group

## Based on: content
* **numberOfPackages:** Represents the first number of the nominals -> number of packages of each product  
*(NOTE: the 2 strange values "PAL" and "L 125" are handled as NAs  and values like "3X5X10" are interpreted as 15 (= 3*5)*
* **quantityByPackage:** Represents the second number of the nominals -> quantity w.r.t. the unit by each packages  
*(NOTE: the 2 strange values "PAL" and "L 125" are handled as NAs  and values like "3X5X10" are interpreted as 10)*
* **totalNumberOfPieces:** numberOfPackages * quantityByPackage
## Based on: rrp, price, competitorPrice  
* **rrpNorm:** Normalized rrp  
(= rrp/max(rrp))

# Based on trainItems.csv (join of train.csv and items.csv)
* **diff_rrp_price:** absolute difference between rrp and price (= rrp - price)
* **ratio_diff_rrp_price_to_rrp:** relative difference between rrp and price (= (rrp - price)/rrp)
* **diff_rrp_competitorPrice:** absolute difference between rrp and competitorPrice (= rrp - competitorPrice)
* **ratio_diff_rrp_competitorPrice_to_rrp:** relative difference between rrp and competitorPrice (= (rrp - competitorPrice)/rrp)
* **pricePerPiece:** price per piece (price / total number of pieces)
* **DayTime:** When does a transaction take place during the day? 
* **DayID:** Transaction Count per Day
* **lineIDPerDay:** Total number of line IDs per day