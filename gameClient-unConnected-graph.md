### What is happens when the graph isnt strongly connected ? 
### How do the pokemons trainers will know which pokemon he can catch ?
### How we asure that each trainer will locate in different componnent in the graph 
(so we can get to all of the graph component in order to catch them all ? )

**In this case, we used the DFS alforithm:**
- [URL to an explanation on Wikipedia you can find here:](https://en.wikipedia.org/wiki/Depth-first_search)
 
Our implementation can be find in: ***src -> gameClient -> DFS***

this class representing an improved DFS, and returning a list of Integer, each Integer will
represent one (and different) component in an directional un-connected graph.
we will use this funcin the initialization of the pokemons trainers in the game, to be sure every agent covers another component in the graph, and that all the graph is reachable by the agents.

### Example of an unConnected graph:

![Capture](https://user-images.githubusercontent.com/72066777/101984287-08c13d00-3c89-11eb-9684-fa13e0869022.PNG)

### picture from the game: 
graph is "cutting" into 2 components

![unconnected Graph](https://user-images.githubusercontent.com/72066777/102651197-ca3ded80-4174-11eb-8ef9-a1a90555cf1a.PNG)


