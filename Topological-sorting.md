# Topological sorting Algorithm
_To sort a graph in topologic order. Graph must be acyclic(without cycle)_

```
// Table with the indegree of each node
INDEGREE_LIST

// Queue list of nodes initially empty
NODES_QUEUE = {} 

// Put each node that has indegree of 0 in queue of nodes
for node in GRAPH.nodes

    if  INDEGREE_LIST[node] == 0
        NODES_QUEUE.push_back(node)

// If queue of nodes is still empty, we have a cycle. Return indegree list and False
if NODES_QUEUE.isEmpty()
    
    return (FALSE, INDEGREE_LIST)

// Counter for number of sorted nodes in topological order
topo_node_counter = 0

// Principal part of the algorithm
while NODES_QUEUE.isNotEmpty()

    
```
