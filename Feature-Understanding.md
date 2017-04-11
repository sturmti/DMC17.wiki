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

**Might make sense:**
Transform (with the dependent features) KG to G, L to ML, M to CM and P to ST to reduce the number of unique values.

**BUT:** It seems to be impossible to transform P to ST because we don't know how many pieces are in one box!

## Generic Product
Höchstwahrscheinlich handelt es sich um ein Flag, das angibt, ob das Produkt ein Generikum ist. Generika sind "Nachahmer-Produkte", die von Firmen verkauft werden, die das entsprechende Präparat nicht erforscht haben, sobald der entsprechende Patentschutz abgelaufen ist. (Z.B. Acetylsalicylsäure (Aspirin) ist heutzutage auch in vielen anderen Medikamenten enthalten)

* Alle Generic-Products haben (ohne Ausnahme) einen Sales-Index von 40
* Der Salex-Index hat wohl etwas mit der Dosierungsempfehlung zu tun und hat nur vier mögliche Werte, mit stark ungleicher Verteilung: 40 (~35%), 44 (~0,006%) , 52 (~4,5%), 53 (~60%)
* Generika sind im Durchschnitt preiswerter als andere Produkte; wird also vermutlich ein relevanter Wert bei der Revenue-Prediction sein