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