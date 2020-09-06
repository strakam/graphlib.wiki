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
* **SharedGraph.cs** - Všeobecná trieda, z ktorej dedia triedy **Graph** a **OrientedGraph**. Nachádzajú
sa v nej metódy, ktoré využívajú obe grafy. Sú to metódy ktoré manipulujú s grafom (pridávajú a mažú vrcholy a hrany) alebo vypisujú reprezentáciu grafu.
* **GraphProperties.cs** - V tomto priečinku sa nachádzajú vlastnosti grafov (ide o oddelenie metód a vlastností pre väčšiu prehľadnosť). Každá vlastnosť grafu by mala byť deklarovaná v tomto súbore. Ďalšie vlastnosti ktoré môžu pribudnúť sú: počet hrán, počet súvislých komponent, stredný bod, priemer grafu..
* **OrientedGraph.cs** - obsahuje implementáciu triedy **OrientedGraph**. Obsahuje metódy na pridanie hrán.
Ďalšími možnými metódami sú: invertovanie hrany
* **Graph.cs** - obsahuje implementáciu triedy **Graph.cs**. Tu by sa mali nachádzať iba metódy, ktoré platia pre triedu **Graph**.

### Interná reprezentácia grafu
Grafy sú interne reprezentované ako slovník, kde kľúč je názov vrcholu (long) a hodnota spojená s kľúčom je **List<Edge>**, čiže zoznam hrán,
ktoré sú spojené s daným vrcholom. Kód deklarácie a inicializácie:
```c#
Dictionary<long, List<Edge>> graph = new Dictionary<long, List<Edge>>();
```
### Algorithms
Každý väčší algoritmus je v samostatnom súbore. Každý algoritmus je implementovaný v jemu príslušnej
statickej triede. Ak návratová hodnota algoritmu je komplexnejšia než jeden List, metóda by mala vraciať
inštanciu structu alebo triedy, ktorá obsahuje potrebné výstupné hodnoty. Napríklad metóda **GetSpanning**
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
Jeho vnútorná implementácia využíva struct **UFvertex**, ktorý si pre každý vrchol
pamätá jeho rodiča v tejto štruktúre a taktiež počet všetkych jeho potomkov.

Táto štruktúra je implementovaná v slovníku, v ktorom kľúč je daný vrchol a hodnota
je vnútorná interpretácia vrcholu v UnionFind DS
```c#
Dicionary<long, UFvertex> UFdictionary = new Dictionary<long, UFvertex>();
```
Struct **UFvertex** má konštruktor, ktorý príjma pôvodného rodiča daného vrhcolu.
Väčšinou je tento rodič samotný vrchol.
```c#
UFdictionary.Add(5, new UFvertex(5));
```
Na spojenie dvoch komponent slúži metóda Union, ktorá berie ako prvý vstupný
parameter hranu(typ Edge) a ako druhý parameter berie referenciu na samotnú DS štrukúru(slovník).
Jej navrátovou hodnotou je **bool**, ktorý hovorí či spojenie týchto komponent nastalo.
```c#
bool merged = UnionFind.Union(edgeAtoB, ref UFdictionary);
if(merged)
{
  Console.WriteLine("merge happened");
}
```