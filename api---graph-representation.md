In the src -> api folder, you can find the calsses that build our graph, which is the frame of the game.

pokemon are located on the graph edges, and the agents (pokemon trainers) running on the edges and nodes
of the graph.


## api Classes:

### DWGraph_DS
contains the implementation of directional weighted graph. supports large number of nodes (over 100,000).

```
    Map<Integer, node_data> Nodes = new HashMap<>(); //all nodes in the graph
    Map<Integer, HashMap<Integer, edge_data>> Edges = new HashMap<>(); //all node connect to a hashmap that contains<neighbor key, weight>
```
``` Nodes ``` Map representing all nodes in the graph.
``` Edges ``` Map representing the edges like: <first integer is the src node, <second integer is the destination node, edge_data is the edge information>>.

functions included:

- ``` getNode ``` - returns the node_data that linked with this key .
- ``` addNode ``` - adds new node to the graph.
- ``` connect(src, dest) ``` creates an edge src --> dest.
- ``` getEdge ``` - returns the edge src --> dest.
- ``` removeEdge ``` - remove the edge from the graph.
- ``` removeNode ``` - remove the node and all edges linked to it.

### edgeData
set of operations applicable on a directional edge(src,dest). contains functions:

- ``` getSrc ``` - returns  the src of the edge
- ``` getDest ``` - returns the dest of the edge
- ``` getWeight ``` - returns the Weight of the edge

### nodeData
represents the set of operations applicable on a node (vertex). contains functions :
- ``` getKey ``` - returns the id(key) of the node
- ``` getLocation ``` - returns location of the node (as an 3D point in space)

### graphGsonDeserializer
this class gets as an input a Jason String representing a graph, and with Gson 
  library (by google), build a directional weighted graph.

### DWGraph_Algo
contains algorithms that work on directional weighted graph such as: 
- ``` clone ``` - generate a deep clone from a given graph to the current graph this class is pointing on.
- ``` init ``` - initialized the class to operates on given graph (pointing to the given graph).
- ``` isConnected ``` - return true if the graph is STRONGLY connected (1 component) and false otherwise.
 in this class we used the ***BFS*** algorithm:
 takes an arbitrary source node, iterates through all the nodes
 that connected to it. to each node - if this node has not been visited yet - mark it as visited, put it 
 in a queue, and reduce a counter that initialize with the number of nodes in the graph, by one.
 After the iterating all source "neighbors", this steps occurs again, with the next node from the queue.
 if the queue becomes empty, and there is nodes that has not been visited (counter !=0), it means the 
 grapgh has more then 1 components (not connected) in the graph.
 and thats means the graph is not connected.
 we calls the BFS twice - once for the regular edges of the graph 
 and secondly on an reverseEdges structure that representing the edges of the graph after "reversing" the 
 arrows of the edge. if 3-->4 , in the reverse structure it will look like: 4-->3.
 more information you can find ***[here](https://www.geeksforgeeks.org/check-given-directed-graph-strongly-connected-set-2-kosaraju-using-bfs/)*** .

- ``` shortestPathDist ``` - return the shortest path distance between src node and dest node, calculates 
 by the edges weights.
 this function is based on the Dijkstra algorithm:
 ***Dijkstra*** algorithm - at the beginning of the code, with foreach loop, we marks all nodes in the graph 
 with Tag = INFINITY. the Tag label will represent the distance from the src node. src node Tag ==0.
 we used a PriorityQueue as a min-Heap, that will sort the values by the Tag label(compareTo function is 
 added to the node_info class).
 first, the src node pushed into the queue. while the queue is not empty, iterate through all nodes that 
 connected to src node,and update its Tag to = parent_node_Tag(src in the beginning) + current edge.
 After we going through all the nodes "neighbors" - mark it as visited so it wont checks it again.
 to each node, we updates its parent (in HashMap that designated for it).
 When arriving to the dest node - return its Tag . its Tag will be the summary of the shortest distance 
 from src to dest thanks to the priority queue that poll the nodes that holds the smallest Tag(distance).
 more about this algorithm in ***[this site](https://he.wikipedia.org/wiki/%D7%90%D7%9C%D7%92%D7%95%D7%A8%D7%99%D7%AA%D7%9D_%D7%93%D7%99%D7%99%D7%A7%D7%A1%D7%98%D7%A8%D7%94)***

- ``` shortestPath ``` - returns a list of node, representing the shortest path.
 This function uses the parent HashMap that the Dijkstra() function fills.
 Beginning with the destination node, we going "up" in the HashMap and by its key, pull out its parent.
 this parent, thank to Dijkstra() has the smallest Tag(smallest distance) from all potential other parents 
 of the dest node. In this order, it pulls the parent  till we arrive to the "final" parent - the src 
 node. now its looks like: dest--dest.parent--dest.parent.parent-------src.
 with the help of reverse() function in the Collection class, the list can be reversed and this is the 
 path.
 ``` Map<Integer, Integer> parents = new HashMap<>(); ```
 <first integer - node, second integer - parent node (leadind to src node by the shortest path).

- ``` save ``` - Save(file)- the graph is saved as JSON file.
- ``` load ``` - Creates an graph from JSON file (with the help of graphGsonDeserializer class)