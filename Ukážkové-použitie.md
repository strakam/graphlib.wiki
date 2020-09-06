## Toto je príklad, ako sa dá využiť graphlib.

**Problém**: Máme csv súbor, ktorý pre každý program obsahuje zoznam ďalších programov, ktoré musia byť nainštalované pred ním (dependencies).
Chceme prísť na to, v akom poradí máme tieto programy inštalovať tak, aby vo chvíli inštalovania daného programu boli všetky
jeho dependencies už nainštalované. 

**Riešenie**: Pomocou triedy **OrientedGraph** a jej metód vytvoríme graf, reprezentujúci vzťahy medzi programami.
Vizuálne vyzerá takto:

![dependencypicture](https://user-images.githubusercontent.com/19777512/92326386-fb753080-f051-11ea-9d75-273ad4c33051.png)

Následne na vytvorený graf zavoláme metódu TopologicalOrdering triedy Toposort. Tým dostaneme indexy vrcholov topologickom poradí.
Kód:

```c#
using System;
using System.Collections.Generic;
using graphlib;

namespace example
{
    public class Example
    {
        /// <summary>
        /// This is example program that reads CSV file containing dependencies
        /// for installing different programs and outputs order in which 
        /// programs have to be installed so that no dependencies are missing 
        /// when programs are installed.
        /// </summary>
        public static void Main()
        {
            OrientedGraph og = new OrientedGraph();
            // Read input data
            string[] lines = System.IO.File.ReadAllLines("dependencies.csv");

            // Assign index to every program (create pairing - name, index)
            Dictionary<string, long> programs = new Dictionary<string, long>();
            string [] names = new string[lines.Length];
            int i = 0;
            // Parse input, add vertices to graph and remember their indices
            foreach(string line in lines)
            {
                string programName = line.Split(',')[0];
                programs.Add(programName, i);
                names[i] = programName;
                og.AddVertex(i);
                i++;
            }
            
            // Add edges to a graph
            foreach(string line in lines)
            {
                string[] dependencies = line.Split(',');
                for(int j = 1; j < dependencies.Length; j++)
                {
                    long destination = programs[dependencies[j]];
                    long source = programs[dependencies[0]];
                    og.AddEdge(source, destination);
                }
            }
            // Find topological ordering of dependencies
            List<long> topoOrder = Toposort.TopologicalOrdering(ref og);
            
            // Print order in which programs have to be installed
            Console.WriteLine("Install in following order:");
            for(int j = 0; j < topoOrder.Count; j++)
            {
                Console.Write(names[topoOrder[j]] + " ");
                if(j+1 < topoOrder.Count)
                {
                    Console.Write("--> ");
                }
            }
            Console.WriteLine();
        }
    }
}
```
Výstup je:
> Install in following order:
> xorg-xinit --> zsh --> pandoc --> wget --> snapd --> which --> systemd --> python3 --> tar --> mono --> sxhkd --> unzip --> graphlib
