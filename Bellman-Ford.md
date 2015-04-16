# Bellman-Ford Algorithm
_Execution time will be more costly than Dijkstra, but this algorithm **treats negative values**_

* **Negative length cycles** => Bellman-Ford does a check to make sure it does not happen, which is not the case in Dijkstra implementations

```
// Initialize each node cost and node predecessor
foreach node in GRAPH
    node.cost = INFINITY
    node.predecessor = NIL

// source node has no predecessor...
SOURCE.predecessor = 0

// Loop through all the nodes in the graph
for (GRAPH.nodes - 1).times

    // Loop through all the arcs of the graph
    for arc in GRAPH.arcs

        // Calculate temporary value of the arc P.S.: value and cost are synonyms
        temp = arc.source.cost + arc.weight

        // If new value is less than the one before on destination node i.e. relaxation...
        if temp < arc.destination.cost

            // Update to the new lower cost
            arc.destination.cost = temp

            // Set the predecessor to the arc's source
            arc.destination.predecessor = arc.source

// Verify if there is a negative cycle present
for arc in GRAPH.arcs

    // Return false if cost of destination of the arc is bigger than
    // cost of source of the arc plus the arc's weight
    if arc.destination.cost > arc.source.cost + arc.weight
        return FALSE
    
    // otherwise
    return TRUE          
```