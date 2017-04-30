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

## Based on: price and pid
* **meanPricePerProduct**: mean price for each product (= for each pid) over time

## Based on: click, basket, order and pid
* **productOrderCounter**: Number of order transactions with a certain product in train data
* **productOrderRatio**: productOrderCounter/productActionCounter

## Based on: pid
* **Frequently bought products**: Think about how to calculate frequently bought items. (Was the Products bought during the last three days?)
* **productActionCounter**: Number of transactions (click, basket, order) with a certain product in train data

# Solely based on items.csv
## Based on: unit
* **unit_is_ST:** Bins the unit feature into 2 bins: 0 and 1 (with 1 indicating: unit == "ST")
* **unit_ST_ML_OTHER:** Bins the unit feature into 3 bins: "ST", "ML" and "OTHER"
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
* **competitorPricePerPiece:** competitorPrice per piece (competitorPrice / total number of pieces)
* **rrpPerPiece:** rrp per piece (rrp / total number of pieces)