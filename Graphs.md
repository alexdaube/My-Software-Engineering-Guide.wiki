# GRAPHS

Graphs are usually used to find the shortest path to something.

**Generalities**
* Graphs can be oriented or Not
* Path length ==> length of arcs + weight_of_each(if_present) from one node to another
* Cycle => Origine = Destination and each node has been visited
*

**Oriented Graphs**
* Degree of exit arity => Number of arcs that leaves the Node
* Degree of entrance arity => Number of arcs that comes in the Node 

**Non Oriented Graphs**
* Arcs have a symmetric relation 1 goes to 5, 5 goes to 1...  
* Degree of a Node => Number of arcs touching it

2 ways of representing graphs programatically. In a matrix of adjacent nodes, or a dynamically linked list of successors.