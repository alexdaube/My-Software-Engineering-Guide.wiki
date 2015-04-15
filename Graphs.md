# GRAPHS

_Graphs are usually used to find the shortest path to something. Ex: AI, Roads, Game Engines..._

**Generalities**
* Graphs can be **Directed**(oriented) or Not

![Directed-Undirected](https://raw.githubusercontent.com/alexdaube/My-Software-Engineering-Guide/master/Data-Structures/img/Undirected-Directed-Graph.png)

* **Path length** ==> length of arcs + weight_of_each(if_present) from one node to another

![Path Length](https://raw.githubusercontent.com/alexdaube/My-Software-Engineering-Guide/master/Data-Structures/img/shortest_path.png)

* **Cycle** => Origine = Destination and each node has been visited

![Graph Cycles](https://raw.githubusercontent.com/alexdaube/My-Software-Engineering-Guide/master/Data-Structures/img/cycle_graph.png)

* **Loop** => Cycle of length 1, on itself 

![Graph Loop Cycle](https://raw.githubusercontent.com/alexdaube/My-Software-Engineering-Guide/master/Data-Structures/img/node_loop_cycle.svg.png)

* **Acyclic** => Graph with no cycles

![Directed-graph](https://raw.githubusercontent.com/alexdaube/My-Software-Engineering-Guide/master/Data-Structures/img/oriented-acyclic-graph.png)

* **Weighted** => Graph that each arc has specific value. Can be anything(ex: bool, int, string...)

![weighted-graph](https://raw.githubusercontent.com/alexdaube/My-Software-Engineering-Guide/master/Data-Structures/img/weighted-directed-graph.png)

**Oriented Graphs**
* **Degree** of _exit arity_ => Number of arcs that leaves the Node
* **Degree** of _entrance arity_ => Number of arcs that comes in the Node

* **Source** => Node with Entance Arity of 0, i.e. no arc arrives to this Node (**Red Node**)

![Pit-Source-Node](https://github.com/alexdaube/My-Software-Engineering-Guide/blob/master/Data-Structures/img/pit_soucre_graph.png)
* **Pit** => Node with Exit Arity of 0, i.e. no arc leaves this Node (**Blue Node**)

**Non Oriented Graphs**
* Arcs have a symmetric relation 1 goes to 5, 5 goes to 1...  
* Degree of a Node => Number of arcs touching it
* **Connected** => Path between any distinct node. An Isolated Node is always Connected.  

![undirected-connected-graph](https://raw.githubusercontent.com/alexdaube/My-Software-Engineering-Guide/master/Data-Structures/img/connected-undirected-graph.gif)
_Connected and Undirected Graphs always have a minimum of (number_of_nodes - 1) arcs_

2 ways of representing graphs programatically. In a matrix of adjacent nodes, or a dynamically linked list of successors.