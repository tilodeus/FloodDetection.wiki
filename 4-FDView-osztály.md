# Az FDView osztály
A nézeti oldalt megvalósító osztály függvényeinek feladata a felhasználóval való kapcsolattartás. Adott feladatunk, azonban túl sok interaktivitást nem különösebben igényel, így ez a réteg meglehetősen vékonynak nevezhető. Példányosítás után legenerál egy konzolos menüt, mely a billentyűről érkező inputot feldolgozva küld utasítást az üzleti logika felé.

## Adattagok
### Model model
A Model osztálytípusú model adattag a modell réteget foglalja magában. A példány segítségével meghívhatjuk a belvízes területeket detektáló algoritmusokat.

## Függvények
### FDView(string message) konstruktor
A nézetet megvalósító osztály konstruktora egy string paraméterrel kerül meghívásra, ahol a string paraméter azonnal átadásra kerül a menügenerátor függvénynek.
### private void generateMenu(string mesage)
A függvény egy konzol törlést követően legenerál egy egyszerű szöveges menüt. A paraméterül kapott string üzenetet a menü header-jeként állítja be - a program üzeneteként beállítva, majd az egész program átáll egyfajta hallgatózási üzemmódban, amikor a billentyűről vár inputot a felhasználótól. A megadott üzenet valósítja meg a felhasználóval történő fapados kommunikációt. 
### private void waitforInput()
A hallgatózási üzemmódban a program csak int-eket fogad el a bemenetről. Elágazás segítségével ellenőrzi a kapott inputot, hogy megfelel-e a követelményeknek. A megfelelő értékekhez a nézeti oldal függvényeit rendeltük feladatonként, melyek a felhasználói use-case-eknek felelnek meg.
### private void DoTheThing()
A nézeti oldal leglényegesebb függvénye. A példányosításkor létrejövő modell képanalizáló függvényét hívja meg, ezáltal végrehajtva a feladatot, melyet a program célkitűzésében megneveztünk. A modellben lévő algoritmusok lefutása végén elkéri az eredményeket és kilistázza a felhasználó számára. A függvény a megfelelő input érték esetén fut le.
### private void runUnittest()
E függvény futtatásának segítségével egyfajta tanúsítványt kaphatunk a program készítőitől és a programtól. Visszatérési értéke a modell oldalon használt fontosabb függvények unittest-jeinek visszatérési értékeinek konjunkciója. Ebből következően ha az érték true, akkor a program megfelelően (és megbízhatóan) működik, különben valamilyen hiba merülhet fel. A függvény a megfelelő input érték esetén fut le.
### private void errorMessage() 
Felhasználóval történő kommunikációt valósít meg. Meghívja a generateMenu(str) függvényt egy hibaüzenettel. A függvény default hibaüzenetet ad a felhasználó számára. A felhasználó és a program közti hibás kommunikáció csak a helytelen input megadásában merülhet ki. A függvény a megfelelő input érték esetén fut le.
### private exitProgram()
A program leállítására szolgáló parancs, mely a megfelelő input érték esetén fut le. 