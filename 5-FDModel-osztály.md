# Az FDModel osztály
Az FDModel osztály a modell oldal vezérlőegysége. Feladata, hogy a példányosított BandLoader és OurISODATA osztályok működtetésével levezényelje a probléma megoldását. A BandLoader az input sávok párjainak permutációját állítja elő az FDModel számára, hogy az ciklusba szervezze a párok feldolgozását. A ciklus megállási feltétele, hogy már feldolgoztuk az összes lehetséges sávpár kombinációt (melyeket a BandLoader biztosít). A modell fő függvénye egy ciklust biztosít amely pass-okban fut le, minden pass egy sáv párra futtatja a belvíz detektáló eljárásunkat.

## Adattagok
### public vector<double> goodnesses
Ebben a vektorban tároljuk el az egyes futások után kapott eredményeket. Publikus volta miatt átengedhető a nézeti oldalnak, aki prezentálhatja az eredményeket a felhasználó számára.
### private int pass
A pass-ok sorszámát tároló számláló.
### private double goodness
Ebben a privát változóban tároljuk a belső eljárástól visszakapott értéket, mely az algoritmus sikerességének arányát hivatott reprezentálni. Ezt az értéket tároljuk el minden pass végén a goodnesses vektorba.
### private Bandloader Loader
A modell oldal egyik főkomponensét adó osztály, mely a képek betöltéséért felel.
### private OurISODATA ISODATA
A tényleges detektálást és képanalízist végző eljárás gyűjtemény.

## Függvények
### public void Analyze()
A modell gerincét adó függvény, mely ütemezi a képanalizáló eljárások végrehajtását a már említett ciklus segítségével. A BandLoader segítségével betölti és átadja a megfelelő input képeket az OurISODATA-nak, melynek meghívja az elemző algoritmusait. Azok végrehajtódásával az eredményeket letárolja a nézeti oldal által elérhető adattagjában.
### public void runUnittests()
A függvény begyűjti a főbb komponensek (BandLoader, OurISODATA példányai) unittest-jeinek eredményét és konjunkcióként eredményül adja.