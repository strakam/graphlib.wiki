## Programátorská príručka

Kód je rozdelený do troch priečinkov:
* graphlib - v tomto priečinku sa nachádza zdrojový kód knižnice
* tests - v tomto priečinku sú unit a performance testy
* example - tu sa nachádzajú ukážky programu

### graphlib

Tento priečinok je rozdelený na tri podpriečinky:
* Algorithms - tu sa nachádzajú implementácie algoritmov, ktoré nijako neupravujú grafy
* DataStructures - v tomto priečinku sú implementácie datových štruktúr, ktoré sú využívane algoritmami
* Graphs - implementácie grafových tried (ich metód a vlastností)

#### Algorithms
Každý väčší algoritmus je v samostatnom súbore. Každý algoritmus je implementovaný v jemu príslušnej
statickej triede. Ak návratová hodnota algoritmu je komplexnejšia než jeden List, metóda by mala vraciať
inštanciu structu alebo triedy, ktorá obsahuje potrebné výstupné hodnoty. Napríklad metóda **GetSpanning**
vracia inštanciu triedy **SpanningTreeInfo**, ktorá obsahuje cenu kostry a samotný graf kostry.
Tipy na ďalšie algoritmy sú:
* Minimálne párenie
* farbenie grafu
* A*


#### DataStructures
V tomto priečinku sa nachádza implementácia haldy, kto