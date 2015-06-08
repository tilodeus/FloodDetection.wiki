# A programunk felépítése

## Architektúra
Programunk megvalósításához a ModellView architektúrát választottuk, mivel úgy gondoltuk az adott feladatot ebben a legegyszerűbb megvalósítani.
Tekintve, hogy a program nem igényelt különösebben bonyolult grafikus interfészt a View oldal egy lecsupaszított konzolos menüben kimerül, melynek nincs más feladata, mint a felhasználói use-casek elérhetőségét biztosítsa és meghívja a Model logikájának megfelelő részeit - esetleg onnan visszaolvassa az eredményt.
A felhasználói use-casek:
* A feladat végrehajtása
* Unittestek lefuttatása
* Kilépés

A nézeti oldalt az FDView osztály valósítja meg.

A Modell feladata az üzleti logika megvalósítása.
Kezdeti prototípusunk az egész feladatot egy osztályban valósította meg, lefedve ezzel a modell oldalt. Ez a megközelítés a továbbfejlesztési lehetőségeket nagyban korlátozta, illetve figyelmen kívül hagyta a modularitására vonatkozó alapkövetelményeket.
Továbbfejlesztett Modell oldalunk az eredeti modell széttördeléséből és más elemek bevezetéséből alakult ki. Így a jelenlegi a Modellt alkotó osztályok:
* FDModel
* BandLoader
* OurISODATA

A programot építő osztályokat alább tárgyaljuk.

## FDView osztály
A nézeti oldalt megvalósító osztály függvényeinek feladata a felhasználóval való kapcsolattartás. Adott feladatunk, azonban túl sok interaktivitást nem különösebben igényel, így ez a réteg meglehetősen vékonynak nevezhető. Példányosítás után legenerál egy konzolos menüt, mely a billentyűről érkező inputot feldolgozva küld utasítást az üzleti logika felé.
### Az osztály függvényei és működésük
#### generateMenu(string mesage)
Menüt generál...