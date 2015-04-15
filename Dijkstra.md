# Dijkstra Algorithm
_Uses the principle of optimality, where every intermediary nodes belonging to the shortest path between 2 nodes are the result of the shortest path between these 2 intermediary nodes_

* **Negative weight** => Dijkstra should not be used with arcs of negative weight. There is a possibility of get into a loop where the shortest path always goes lower in the negative values. **To avoid**.

### Strategy
1. Start search with source_node = current_node
2. Find minimal_adjacent_node to current_node
3. Add minimal_adjacent_node to adjacent_node_list
4. Use the relaxation technic
5. 
3. For each adjust cost with (current_node + arc) if it's lower than before...
4. 


```
// Initialize node_cost and node_predecessor
foreach node in graph
    node_cost = INFINITY
    node_predecessor = NIL

node_predecessor 
```