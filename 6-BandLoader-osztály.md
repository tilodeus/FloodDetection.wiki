# A BandLoader osztály
A BandLoader osztály főfeladata a képek betöltésének felügyelete, illetve a kép fájloknak egy olyan sorrendjének létrehozása, melyben azok minden párosításban szerepelnek - fájlhoz köthető műveletek.
## Adattagok
### private int bandcount
Az osztály countBands() függvénye által végrehajtott művelet eredményét tároló változó. Értéke az input könyvtárban lévő feldolgozásra váró sáv képek számát reprezentálja.
### private vector<string> ib_permutations
Az osztály CreateIBOrder() függvénye által létrehozott sáv képfájl nevek sorrendjét tároló adatstruktúra.
### private Mat IB0, IB1, Referency_Im, NatWaters_Im
A fentiek mind külön az opencv opensource könytvár Mat típusú változói, melyekbe a nevükre utaló képeket töltünk majd be, és melyekből átadjuk az ISODATA eljárásainak azokat. az IB# a megfelelő számú input band-okat (input sávok) rövidítik, míg a Referency_Im és a NatWaters_Im a referenciáúl szolgáló adatokat és a természetes viezeket tároló képet tárolják.
### private MyException ex
A saját magunknak készített kivétel típus, melyet az esetleges hibák és kivételek nézeti oldalig történő felbuborékoltatását hívatottak segíteni.

## Függvények
### public void CreateBands(string filename)
A függvény lehetőséget adna arra, hogy egy multispektrális műholdfelvétel nevét/fájlútvonalát megadva azt megnyitva sztédarabolja egysávos képekre majd lementse azokat a program által használt "input" könyvtárba. Erre a célra GDAL-t próbáltunk alkalmaz... sajnos sikertelenül. A függvény jelen állapotában nemvégez fájlbetöltést, hanem meghívja az osztály másik két függvényét, mellyel kitapogatja az input könyvtárban már elhelyezett bementi 1 sávos képeket, majd számuknak megfelelő sorrendet állít elő az FDModel számára.
### public Mat GetIB#(int pass)
A függvény nevében a # helyett szerepelhet 0 vagy 1. A getterek a feldolgozáshoz szükséges két input képet töltik be az osztály megfelelő változóiba. Hiba esetén saját kivételünkből dobunk egyet, speciális üzenettel ellátva azt - a hiba jobb beazonosíthatósága végett. A paraméterül kapott pass változó azt mondja meg, hogy az eljárás épp hányadik iterációjában jár, ennek megfelelően az input fájlnevek sorrendjéből az adott párost kell betölteni.
### public Mat GetRIM(), GetNatWatersIM()
A referencia és természetes vizeket tároló képek betöltéséért felelős függvények. Hiba esetén úgy járunk el, ahogy a GetIB#-k esetében tettünk.
### public int GetMaxPasses()
A modellnek tudnia kell hány lehetséges sáv párosítás áll rendelkezésre a belvizek detektálására. Ezt az értéket a BandLoader CreateIBOrder() függvényének lefutása után a GetMaxPasses() függvény tudj a megadni. Gyakorlatilag az ib_permutations sorrendet tároló vektor hosszának felét adja vissza.
### public bool runUnittests()
Az osztály fontosabb függvényeihez tartozó unittesteket futtató függvény, visszatérési értéke igaz ha minden unittest sikeresen lefutott. Egyéb esetben a unittestek sikertelen végrehajtódásakor dobott kivételt kapja el a nézeti oldal.
### private void CreateIBorder()
Egyszerű ciklusok segítségével a szigorúan formázott input fájlok sorrendjét állítja elő. A keletkezett sorrend egy vektorban tárolódik, elemeit páronként véve egy-egy passnak megfelelő input sávok neveit kapjuk.
### private void countBands()
A beégetett input könyvtár nevét megkapva a program szétnéz a futási könyvtárban és azt megtalálva felolvassa annak tartalmát, figyelembe véve csak azon fájlokat melyek megfelelnek az input fájlok szigorú formázási feltételeinek. Ezeket megszámolva, számukat visszaadja értékül.