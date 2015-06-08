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
Kezdeti prototípusunk az egész feladatot egy osztályban valósította meg, lefedve ezzel a modell oldalt. Ez a megközelítés a továbbfejlesztési lehetőségeket nagyban korlátozta, illetve figyelmen kívül hagyta a modularitásra vonatkozó alapkövetelményeket.
Továbbfejlesztett Modell oldalunk az eredeti modell széttördeléséből és más elemek bevezetéséből alakult ki. Így a jelenlegi a Modellt alkotó osztályok:
* FDModel
* BandLoader
* OurISODATA

A modell 3 osztálya 3 különböző és fő feladatot lát el. Az FDModel osztály a vezérlő egység, melyben a másik két osztály egy-egy példánya privát adattagként szerepel. A vezérlő objektum a BandLoader segítségével betölti a program input mappájában elhelyezett képeket és átadja felhasználásra az OurISODATA osztály adattagjainak. Az így megkapott képeket az OurISODATA feldolgozza és végrehajtja rajtuk az ISODATA klaszterezési eljárást, a kapott adatoknak megfelelő képeket generál, meghatározza a pontosságát és kiírja a végeredményeket. A számolás több függvényhíváson keresztül megy végbe, melyet az OurISODATA osztály felügyel. FDModel oldalon a vezérlés más körül összpontosul, ott a cél, hogy az eljárások melyet az OurISODATA hajt végre megfelelő sorrendben és számosságban történjenek.

A mi ISODATA-nk egy többsávos műholdfelvétel sávpárján hajtódik végre. Mivel a műholdfelvételek több, akár 10+ sávosak is lehetnek, így a párok kombinációi változhatnak és más-más párok más-más eredményt adhatnak az adott feladatra (ami jelen esetben a belvíz detektálása). Emiatt az FDModel a BandLoader segítségével a betöltött képek egy páronkénti permutációját előállítva, majd azon végig iterálva átadja a párokat az OurISODATA osztálynak ami végrehajtva a klaszterezést ítéletet mond az adott párok alkalmasságáról.

A programot építő osztályokat a megfelelő fejezetekben tárgyaljuk.

## Input
A program inputja a műholdfelvétel spektrális felbontásában szereplő sávok képei, "band#.tif" formátumban, ahol a # az egyes sávok sorszámát jelöli, illetve a referenciaként szolgáló "referency.tif" klaszterezett kép, valamint a természetes vizeket tartalmazó "natural_waters.tif". Röviden:
* band#.tif (ahol # a sávok sorszámát jelöli)
* referency.tif
* natural_waters.tif

KITÉRŐ: kísérlet volt arra, hogy a program bemenetére egy multispketrális .tif kiterjesztésű műholdfelvételt helyezzünk és GDAL könyvtár segítségével szétbontsuk a képet a fentebb említett bemeneti fájlokra. Ez a funkcionalitás a BandLoader osztályba került volna nyilvánvalóan, mindazonáltal a kísérlet megbukott két okból is. Elsősorban jelentős akadályt okozott, hogy a témában egyikünk sem volt járatos. Másodsorban pedig problémába ütköztünk akkor is, mikor a témában oktató vagy ismertető anyagot kerestünk, melyek meglehetősen szegényesnek bizonyultak. A környezet beállítása is kényes volt és nem is teljesen sikerült - így a végleges programból ezt kivettük, de a kísérleti kódokat letisztítva komment formájában benn hagytuk, fenntartva annak a lehetőségét, hogy valami apróságon csúszott el.

## Output
A futást követően a program végterméke az "output" mappában - "#pass" nevű almappákban megjelenő ".bmp" kiterjesztésű képek, ahol a #pass a sáv párok permutációjának egy elemére utal. A kimeneti képek igyekeznek minél több információt és minél egyértelműbben átadni a felhasználó számára. Az ISODATA eljárás végével keletkezett klaszterközéppontok ábrázolása a felhasznált sávok intenzitás térében gyenge ellenőrzésre is alkalmas lehet. Az eljárás végeztével a klaszterközéppontokhoz rendelhető pixelek képen történő ábrázolása, majd ugyanezen kép a természetes vizek kiemelésével segíti az eljárás működésének megértését. A vízzel elárasztott területeket tartalmazó kép pedig maga a megoldás a feladatra, melyet a hibatérkép segítségével ellenőrizhetünk. Tehát a legenerált kimeneti képek a következőek:
* 01_intensitiy_space_and_cluster_centers.bmp
* 02_clusters.bmp
* 03_clusters_wit_nat_wat.bmp
* 04_flooded_areas.bmp
* 05_errormap.bmp