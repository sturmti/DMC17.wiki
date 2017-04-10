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
* **factorizedRelationPriceCustomerPrice:** Indicates the relation between price and competitor price (e.g. price < competitorPrice) with 3 corresponding ordered factors: "lower", "equal", "higher" (and NA if either price or competitor is NA)