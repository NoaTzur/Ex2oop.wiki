You can find the main class of this game in: src -> gameClient -> Ex2
In this class, you will see the main steps of moving the pokemons trainers.

#### initialization of the pokemons trainers in the game Arena:
1. creating a priority Queue and add all the pokemons to the queue.
2. the queue will first polls the pokemon with the hieghst value. 
3. iterate through all trainers in the game.
4. for each trainer, choose the pokemon edge (src) as the init location.
5. with this steps we asure that each trainer lands near a pokemons with the hieghts rate.

#### Moving the pokemons trainers - this steps are really simple:
1. while the game is still running- iterating through the pokemons trainers.
2. for each pokemon trainer, we adding the pokemons currently in the Arena to a priorityQueue.
3. in this step, each pokemon holds the shortest distance to the pokemon trainer.
4. poll the pokemon which holds the shortest distance.
5. send the next node in that path to the pokemon trainer destination.

