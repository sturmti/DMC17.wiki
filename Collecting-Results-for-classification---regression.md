Prior to each classification run usually stands an idea of what could be tried and hopefully verified. This page is for capturing our thoughts and the subsequent results. 

### Analysis of two-step approach
1) Assumption: division of the overal problem into a classification and a regression step will improve the forecasting result

--> Not yet verified


### Analysis of attribute "group"
1) Assumption: Die Informationen aus den unterschiedlichen Digits der Produktgruppe können in unterschiedlicher Höhe die Prognosegenauigkeit beeinflussen --> i.e. extracting the most relevant ones and removing the rest could lead to a better classification of revenue (TRUE, FALSE) 

--> Antwort: Widerlegt. the "group" attribute (all digits together) was a better performer than different combination of digits and single digits (copy link to detail results here - TBD Liane) 


2) Assumption: Die Klassifizierung oder Regression wird besser, wenn ich die Produktgruppen nach Häufigkeit des Auftretens einteile --> i.e Die Häufigkeit von Gruppen ("Dauerbrenner", "Sonderfälle", ...) kann die Prognosegenauigkeit beeinflussen

--> not yet verfied


3) Assumption: Die Produktgruppe sagt etwas über das Medikament (z.B. Wirkstoff) aus, und daraus ließe sich etwas über die Krankheit sagen? ... Ist ein Effekt auf die Klassifizierung denkenswert?

--> Einzelne Werte wie "18O" und "2FOI" konnten als Proteine gefunden werden, aber flächendeckend konnte ich die Produktgruppen nicht eindeutig zuordnen (2hrs research on google)