You can find the main class of this game in: src -> gameClient -> Ex2
In this class, you will see the main steps of moving the pokemons trainers.

#### initialization of the pokemons trainers in the game Arena:
1. creating a priority Queue and add all the pokemons to the queue.
2. the queue will first polls the pokemon with the hieghst value. 
3. iterate through all trainers in the game.
4. for each trainer, choose the pokemon edge (src) as the init location.
5. with this steps we asure that each trainer lands near a pokemons with the hieghts rate.

### class Helper we create: EdgesWithPok.
 this class in a "helper" class, we build this to prevent the agents from walking to the same pokemon.
 this class contains one data structure = a Map build this way:
 <Integer - is the agent id, CL_Pokemon - is the chosen pokemon at a moment for the specific agent>.
 in this way we assure that pokemon "connected" to some agent wont be chose again.
 in the "init" function in the main class, we initiate that structure with all the agents at the specific 
 game, and each agent pokemon is "null"
 if the agent is "pointing" to null, we can know that no pokemon "connected" to him and we can choose new 
 one!
 this class has 3 functions:
 - addPok = connect agent to his chosen pokemon
 - getPok = return the pokemon that connected to the agent.
 - containsPok = function that checks if a specific pokemon is connected to some agent.
 - containsPok function is using the "equals" function. we override this function in the CL_Pokemon class.


#### Moving the pokemons trainers - this steps are really simple:
1. while the game is still running- iterating through the pokemons trainers.
2. for each pokemon trainer, we adding the pokemons currently in the Arena to a priorityQueue.
3. in this step, each pokemon holds the shortest distance to the pokemon trainer.
4. with the help of ``` EdgesWithPok ``` object we create in the Ex2 class, we check if the current 
   trainer is
   "connected" to a pokemon. we moving along with this pokemon.
   if not:
         - creating a priorityQueue. this queue sorts the pokemon by its path from the current trainer.
           its means it will poll the pokemon with the shortest path to that specific agent.
         - poll a pokemon from the queue and checking if this pokeon is already "taken" by another 
           trainer. if so - poll another one. connect this trainer to the chosen pokemon in EdgesWithPok 
           object we created.
5. send the chosen pokemon to a function called ``` toThePok ```.

### toThePok function
 this function returning the next node the agent need to move to.
 its doing this with the help of the EdgesWithPok class.
 this function is checking 2 things - first, if the agent is arrived to the src of the pokemon edge - if 
 true- returns the
 pokemon edge destination. (agent has caught his destination pokemon, he is no longet has a destination, 
 in the next iteration we will choose for him new pokmeon)
 and second thing, if the agent does not arrived to the pokemon edge src, it returns the next node in the 
 shortest path between the agent ans the pokemon edge src.

