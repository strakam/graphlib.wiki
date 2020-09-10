## Programátorská príručka

Kód je rozdelený do troch priečinkov:
* graphlib - v tomto priečinku sa nachádza zdrojový kód knižnice
* tests - v tomto priečinku sú unit a performance testy
* example - tu sa nachádzajú ukážky programu

## graphlib

Tento priečinok je rozdelený na tri podpriečinky:
* Algorithms - tu sa nachádzajú implementácie algoritmov, ktoré nijako neupravujú grafy
* DataStructures - v tomto priečinku sú implementácie datových štruktúr, ktoré sú využívane algoritmami
* Graphs - implementácie grafových tried (ich metód a vlastností)

### Graphs
* **Edge.cs** - v tomto priečinku je implementácia triedy Edge. Obsahuje parametre, ktoré
opisujú hrany v grafe. 
* **SharedGraph.cs** - Abstraktná trieda, z ktorej dedia triedy **Graph** a **OrientedGraph**. Nachádzajú
sa v nej metódy, ktoré by mali implementovať grafy a taktiež ich vlastnosti.
* **OrientedGraph.cs** - obsahuje implementáciu triedy **OrientedGraph**.
Ďalšími možnými metódami sú: invertovanie hrany
* **Graph.cs** - obsahuje implementáciu triedy **Graph.cs**.

### Interná reprezentácia grafu
Grafy sú interne reprezentované zoznam vrcholov, kde každý vrchol ma zoznam hrán, ktoré od neho vedú.
Kód deklarácie a inicializácie:
```c#
List<List<Edge>> graph = new List<List<Edge>>();
```
Dôvod pre takúto interpretáciu je ten, že implementácia pomocou slovníku je veľmi pomalá.
Preto nový vrchol bude mať identifikátor rovný **graph.Count-1**.


### Algorithms
Každý väčší algoritmus je v samostatnom súbore. Každý algoritmus je implementovaný v jemu príslušnej
statickej triede. Ak návratová hodnota algoritmu je komplexnejšia než jeden List, metóda by mala vraciať
inštanciu triedy, ktorá obsahuje potrebné výstupné hodnoty. Napríklad metóda **GetSpanning**
vracia inštanciu triedy **SpanningTreeInfo**, ktorá obsahuje cenu kostry a samotný graf kostry.
Tipy na ďalšie algoritmy sú:
* Minimálne párenie
* farbenie grafu
* A\*


### DataStructures
###### Halda
V tomto priečinku sa nachádza implementácia haldy, ktorá je využitá na Dijkstrov algoritmus.
Obsahuje interný struct Vertex, ktorý má v sebe informácie potrebné pre porovnávanie v halde
alebo len potrebné dáta pre užívateľa. Ten je možné zmeniť podľa vlastnej potreby.

Halda taktiež obsahuje metódu compare, ktorá porovnáva jej prvky. Užívateľ ju môže upraviť
pre vlastné účely.

Na použitie haldy je potrebné najprv vytvoriť jej inštanciu.
```c#
Heap halda = new Heap();
```


###### UnionFind
UnionFind sa nachádza v statickej triede, ktorá implementuje metódy union a find.
Jeho vnútorná implementácia využíva class **UFvertex**, ktorý si pre každý vrchol
pamätá jeho rodiča v tejto štruktúre a taktiež počet všetkych jeho potomkov.

Táto štruktúra je implementovaná v poli, kde **UFvertex** na indexe **i** je UnionFind
reprezentácia vrcholu **i**.
```c#
UFvertex [] UFstructure = new UFvertex[graph.Count];
```
Trieda **UFvertex** má konštruktor, ktorý príjma pôvodného rodiča daného vrhcolu.
Väčšinou je tento rodič samotný vrchol.
```c#
UFstructure[i] = new UFVertex(i);
```
Na spojenie dvoch komponent slúži metóda Union, ktorá berie ako prvý vstupný
parameter hranu(typ Edge) a ako druhý parameter berie referenciu na samotnú DS štrukúru(pole).
Jej navrátovou hodnotou je **bool**, ktorý hovorí či spojenie týchto komponent nastalo.
```c#
bool merged = UnionFind.Union(edgeAtoB, ref UFdictionary);
if(merged)
{
  Console.WriteLine("merge happened");
}
```

## Testovanie výkonu algoritmu

Každý algoritmus by mal byť výkonnostne otestovaný. Kód a dáta tykajúce sa testovania sú
v priečinku **benchmark**.

### PerformanceTest.hs
Je vstupným súborom konzolovej aplikácie. V metóde Main je zavolaná metóda Benchmark.

Metóda Benchmark berie na vstup počet vrcholov, maximálny počet hrán, inkrement, v akom sa bude počet hran zvačšovať,
počet, koľko krát sa má daný algoritmus na jeden graf zavolať a názov vystupného súboru.
```c#
static void Benchmark(int vertices, int maxEdges, int increment, int repetitions, string filename)
```
Osoba, ktorá chce otestovať svoj algoritmus, by mala vložiť jeho zavolanie medzi
**timer.Start()** a **timer.Stop()**.

Táto trieda ma taktiež staticke metódy:
```c#
static Graph GraphGenerator(int noVertices, int noEdges);
```
a
```c#
static OrientedGraph OrientedGraphGenerator(int noVertices, int noEdges);
```
ktoré vytvoria graf s počtom vrcholov **noVertices** a počtom hrán **noEdges**.
Tento graf by mal užívateľ vytvoriť pred volaním metódy **timer.Start()**,
pretože aj vytvorenie grafu zaberá čas.

Výstup metódy Benchmark je uložený v priečinku **Results/Data** v csv súbore.

V priečinku **Results** sa nachádza skript **./generator.py**, ktorý vygeneruje graf
výkonu týchto metód. Tento skript sa volá s dvomi parametrami a to sú vstupné .csv súbory,
ktoré budú vygrafované. Dva sú preto, aby každý algoritmus bol vyskúšaný na rôznom maximánom
počte hrán alebo vrcholov. Po spustení skriptu vyskočí dialóg, od ktorého skript požiada
názov grafu (napríklad 'Dijkstra performance'), názov výstupného súboru, názov(label)
krivky jedneho súboru a názov(label) krivky druhého súboru.

Následne skript vygeneruje .png súbory do priečinku **Results/Graphs**.