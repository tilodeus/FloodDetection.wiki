# Az OurISODATA osztály
Az osztály megkapva a számolásokhoz szükséges képfájlokat meghatározza a megfelelő input sáv képek intenzitás terét. Az intenzitás tér számolása a felhasználói dokumentációban leírt elméletnek megfelelően történik. A kapott teren elvégezzük a klaszterező eljárást. Az algoritmus megfelelő inicializálását követően, mely klaszter középpontok kezdeti koordinátáinak megadásából (jelen esetben csak kódból), a pass sorszámának beállításából és a az algoritmus jóságát megadó goodness változó beállításából áll, megkezdjük az intenzitás tér iteratív kiértékelését. Az iterációs lépések egyik megállási feltétele egy maximális lépésszám elérése, másik megállási feltétele, hogy a klaszterközéppontok egy megadott minimumnál többet nem mozdulnak el előző helyükhöz képest. Egy iteráció során az intenzitás tér elemeit beosztjuk egy-egy klaszterközépponthoz - értelemszerűen a legközelebbihez, majd meghatározzuk az így a klaszterközépponthoz került értékekből a klaszter átlagát sávonként - az így kapott értékek az új klaszterközéppontot adják. Az iteráció végén a második megállási feltételt a négyzetes eltérés alapján számoljuk, majd felkészülünk a következő iterációra. A klaszterezés végeztével a már rendelkezésünkre állnak az adatok melyek alapján behatárolhatjuk a belvizes területeket és létrehozhatunk egyéb a képek értelmezésénél hasznukra válható output képeket.

## Adattagok
### public Mat input_band#,input_natural_waters, input_referency
E publikus adattagok a megfelelő input képeket tárolják, melyet a BandLoader osztály megfelelő getter függvényei állítanak be.
### public double result_goodness
Egy teljes futás után kapott eredmény tároló változója, melyet a referencia képpel való összehasonlításával kapunk.
### private struct int_spc_el{ int counter; int cluster_index}
Intenzitás terünk elemeit kibővítettük egy plusz adattaggal melyben a hozzá legközelebbi klaszterközéppontokat indexét tároljuk (abból a vektorból, melyben a klaszterközéppontokat elhelyeztük) az értékek gyakorisága mellett.
### private int pass
Az aktuális pass-t tartalmazó változó, mely a fájlok kiírásánál játszik szerepet.
### private input_im_rows, input_im_cols
A bemenő képek méreteit tároló változók.
### private int_spc_el intensity_spcae[256][256]
Az intenzitás teret reprezentáló mátrix, a korábban bevezetett típussal.
### private vector<Vec2f> cluster_centers
A klaszterközéppontok koordinátáinak vektora.
### private Mat intensity_space_im, clusters_im, clusters_with_nat_wat_im, flooded_areas_im, errormap_im;
A megfelelő kimeneti képeket tároló adatszerkezetek, az opencv opensource könyvtár típusa.
### private const int max_it_count = 50
Az ISODATA maximális iteráció számának beégetett értéke.
### private const int allowed_movement = 0.5
Az ISODATA klaszterközéppontjainak elmozdulásának maximális értéke az intenzitás téren.
### private ofstream debug_file
A program tesztelése során szükségszerű volt egy szöveges fájl írása, melyben logoltuk az egyes lépések aktuális értékeit. Ezeket elemezve felderítettünk pár hibás működést a fejlesztés során. Álljon ez itt tiszteletül neki.
### private string debug
A debug fájlba kiírandó szövegek ideiglenes tároló változója.
### MyException ex
A saját magunknak készített kivétel típus, melyet az esetleges hibák és kivételek nézeti oldalig történő felbuborékoltatását hívatottak segíteni.
## Függvények
### public void initISODATA(int pass)
A függvény felkészíti az osztályt az ISODATA-t adó függvények futtatására, az iterációkra és az eredményképek megkonstruálására, kiíratására. Inicializáljuk a jóságot tároló változónkat, a pass változónak értékükül adjuk a kapott paramétert, kinullázzuk az intenzitás teret. Beállítjuk a klaszterközéppontok számát, meghatározzuk a kezdeti koordinátáikat. (Kiírjuk az kezdeti értékeket a debug fájlba.)
### public void runISODATA()
Meghívja sorban a feladatot megoldó függvényeket sorba, szerepe egyfajta konténerhez hasonló, melyet az osztályt példányosító komponens lát kívülről.
### public bool runUnittests()
Az osztály fontosabb függvényeihez tartozó unittesteket futtató függvény, visszatérési értéke igaz ha minden unittest sikeresen lefutott. Egyéb esetben a unittestek sikertelen végrehajtódásakor dobott kivételt kapja el a nézeti oldal.
### private void compute_intensity_space()
A felhasználói dokumentációban bemutatott elmélet szerint történő intenzitás tér kiszámolása. A bemeneti egysávos képeken mérhető intenzitásokat koordináta rendszerben ábrázolva (mátrixosan) - a pontokban a mért intenzitások gyakoriságát tárolódik. A mátrix indexei alatt int_spc_el típusú adatszerkezetek találhatóak, melyek counter adattagja fogja tárolni a mért intenzitások gyakoriságát, a másik adattagot, hogy melyik klaszterközépponthoz tartoznak egy másik függvényben számoljuk ki.
### private void clusterise()
Az egész üzleti logika legfontosabb komponense. Ez a függvény végzi az ISODATA gerincét alkotó számításokat. Iterációkba szervezve végig megyünk a kapott intenzitás teren és meghatározzuk minden egyes intenzitás térbeli elemhez a legközelebbi klaszterközéppontot, melyet be is állítunk (int_spc_el.cluster_index). Így minden klaszterközéppontunkhoz rendeltünk intenzitás térbeli elemeket. Ezt követően az iteráció következő lépése a klaszterenkénti sávok átlagának kiszámítása, melyet túlcsordulási hiba miatt részletekben végzünk. Ez azt jelenti hogy végig haladva a klaszterek indexein, az indexekhez tartozó klaszterközépponthoz tartozó i és j intenzitás értékeket az intenzitás térből átlagoljuk (külön-külön) így kapjuk meg a klaszter új klaszterközéppontjának koordinátáit. Ezután megállapítjuk a négyzetes eltérés mértékét a régi és új klaszterközéppontok esetén és megvizsgáljuk, hogy a megengedett felett vagy alatt történt-e a klaszterek elmozdulása. Ha a megengedettnél kisebb az elmozdulás az iteráció véget érhet, különben folytatjuk. Az iteráció végén a megfelelő adattagokat kinullázzuk, felkészülünk a következő iterációra. (A futás során a számolt értékeket szükségnek megfelelően kiírjuk a debug fájlokba.)
### private void compute_output_images()
A klaszterezési eljárás végeztével a megfelelő tárolókban/változókban létrejönnek az adatok, melyek már alkalmasak lehetnek a megjelenítésre illetve a behatárolásra. Felkészülünk az adatok bufferből történő kiírására és megformázzuk őket, hogy jelkulcsuk segítse a megértést. Az intenzitás tér elemeit gyakoriságuk szerint színezzük, úgy hogy a világosabb pontok jelentsék a magas gyakoriságot, míg az alacsony gyakoriság a sötétebb árnyalatokkal azonosítható be. Mivel az intenzitás tér megalkotásakor elveszett a közvetlen kapcsolatunk a kép fizikai pixeljeivel, most újra be kell őket azonosítanunk. A képet bejárva sávonként véve az intenzitás értékeket az intenzitás tér megfelelő elemivel megtudjuk feleltetni a pixeleket és mivel már az intenzitás tér kiszámolódott adattagjai között szerepel, hogy az adott intenzitások mely klaszterközépponthoz tartoznak. A képpontok színezését ezen középpontokhoz mérten adjuk meg. A klaszterezett képen az árnyalatok léptékezésével érjük el a kívánt informatív formát, míg a végeredményt adó elöntött területeket adó képről le kell vonnunk a természetes vizeken található képpontok halmazát. A szemléltetés kedvéért készítettünk egy klaszterezett képet melyen kiemeltük a természetes vizek halmazát is.
### private void write_images_to_file()
A függvény segítségével létrehozzuk az output könyvtárba passonként a kimeneteket tároló könyvtárakat, majd ezekbe kiírjuk az eredmény képeket. Memória kezelés szempontjából elengedjük a buffereket kiírás után.
### private int get_nearest_cluster_center_index(int i, int j)
Euklideszi távolság segítségével meghatározza a paraméterül adott koordinátákról, hogy melyik a klaszterközéppontokat tároló vektor eleméhez van a legközelebb. Ennek az elemnek az indexét adja vissza eredményül
### private void draw_cluster_center(Vec2f cc)
A megadott vektor értékeit, mint koordinátákat feldolgozva kiszínezi - a pont közvetlen környezetével együtt - az intenzitás output képen.
### private double compare_solution(int param)
Az eljárások alapján meghatározott végeredmény képet hasonlítja össze a referenciául megadott képpel, az egyezés pontosságát mérve. A pontosság mérését különböző módokon próbáltuk megvalósítani. A kiszámolt pontosság értékét a program eltárolja publikus változójában, melyet minden sáv pár analizálása után az FDModel átad a nézeti oldalnak, így a felhasználó kiválaszthatja a legjobb párosítást tartalmazó passt és megtekintheti a készült eredményképeket.