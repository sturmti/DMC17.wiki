I am collecting the idea (heard and read at different places), that we could 

in the first step: classify the items in terms of revenue (or order) - yes no
and in the second step: for the yes ones --> forecast the height of the revenue. 
(advantage: might be able to closely use features generated for the different tasks)
(disadvantage: errors in the first selection count 'verzerren' auch das Ergebnis der zweiten Aufgabe.

Alternatively we can also do everything at once and then compare both approaches (which I do not further describe here)

What I've tried to far (for the first step): 
- After creating some additional columns for the group-attribute I merged Items.csv and train.csv
- on the merged dataset I performed a decision tree inside a cross-validation with "order" as label, (removing all other flags and the revenue attribute) --> as a result I only got a tree with false xxxxx. --> no other attribute was chosen. What does it mean? Does it mean that all of them have a lower predictability than random guessing no in xxx% of all cases? 
- what would I extract from this information, given it is true? --> the generated attributes do not have a value when looking at all examples. How can I proove, that they are not of value at all? 

- Running an Gradient Boosted Trees Algorithm in a cross validation creating 20 trees yielded the following results: 
