In the src -> api folder, you can find the calsses that build our graph, which is the frame of the game.

pokemon are located on the graph edges, and the agents (pokemon trainers) running on the edges and nodes
of the graph.

### Representation of the graph :

```
    Map<Integer, node_data> Nodes = new HashMap<>(); //all nodes in the graph
    Map<Integer, HashMap<Integer, edge_data>> Edges = new HashMap<>(); //all node connect to a hashmap that contains<neighbor key, weight>
```
Nodes Map representing all nodes in the graph
Edges Map representing the edges like -> <first integer is the src node, <second integer is the destination node, edge_data is the edge information>>.

### Classes info :

- DWGraph_DS : directional weighted graph class. supports large number of nodes (over 100,000).
  contains functions like 
  - get node by its id 
  - add new node to the graph
  - connect between two nodes (creates an edge), and so on...
- edgeData : set of operations applicable on a directional edge(src,dest). contains functions:
  - get the src of the edge
  - get the dest of the edge
  - get the Weight of the edge
- NodeData: represents the set of operations applicable on a node (vertex). contains functions :
  - get the id(key) of the node
  - get location of the node (as an 3D point in space)
- graphGsonDeserializer : this class gets as an input a Jason String representing a graph, and with Gson 
  library (by google), build a directional weighted graph.
- DWGraph_Algo: class that contains algorithms that work on directional weighted graph such as: 
  - clone - deep copy from a given graph.
  - init - initialized the class to operates on given graph.
  - isConnected - return true is thr graph is STRONGLY connected (1 component) and false otherwise.
  - shortestPathDist - return the shortest path distance between src node and dest node, calculates by the 
    edges weights.
  - shortestPath - returns a list of node, representing the shortest path.
  - save - take a graph and save it in a file as Jason format.
  - load - loads a new graph from file written in Jason foramt.