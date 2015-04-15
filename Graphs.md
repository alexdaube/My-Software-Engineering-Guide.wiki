# GRAPHS

Graphs are usually used to find the shortest path to something.

**Generalities**
* Graphs can be oriented or Not

* **Path length** ==> length of arcs + weight_of_each(if_present) from one node to another

![Path Length](https://www.enseignement.polytechnique.fr/informatique/INF431/X11-2012-2013/TD/TD8/td_8/images/grapheVille.png)

* **Cycle** => Origine = Destination and each node has been visited

![Graph Cycles](http://1.bp.blogspot.com/-vynFrk5TmFY/U5nUMhAbwCI/AAAAAAAABFA/aIlXAY-kY-I/s1600/cycle_graph.png)

* **Loop** => Cycle of length 1, on itself 

![Graph Loop Cycle](http://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Graph_single_node.svg/150px-Graph_single_node.svg.png)

**Oriented Graphs**
* Degree of exit arity => Number of arcs that leaves the Node
* Degree of entrance arity => Number of arcs that comes in the Node 

**Non Oriented Graphs**
* Arcs have a symmetric relation 1 goes to 5, 5 goes to 1...  
* Degree of a Node => Number of arcs touching it

2 ways of representing graphs programatically. In a matrix of adjacent nodes, or a dynamically linked list of successors.