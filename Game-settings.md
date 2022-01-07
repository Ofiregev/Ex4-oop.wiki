After initing the server from the command line with the number of the case we want to run, there are few function we can use to connect the server.

<a href="https://ibb.co/2SGRz0F"><img src="https://i.ibb.co/ypHKzmN/2022-01-07-125411.jpg" alt="2022-01-07-125411" border="0"></a>

1)	Get the underlining weighted (directed) graph (getGraph)

2)	Get the list of Pokemons (getPokemons), e.g., {"Pokemons":[{"Pokemon":{"value":5.0,"type":-1,"pos":"35.197656770719604,32.10191878639921,0.0"}}]} where value is the weight (grade), type is positive if the edge_dest > edge_src (else negative), and pos is the 2D position of it (we found the exact edge by the distance function in thr [Algo](https://github.com/Ofiregev/Ex4-oop/wiki/Classes#2-algo-class) class).

3)	Get a list of all the Agents (in case an agent is on a node its “dest” is -1).

4)	Locate each Agent on a node (addAgent) - before the game starts.

5)	Start a game - each game has a fixed time - mostly 30-120 seconds.

6)	Get the remaining time (in mili seconds) for the game to be played.

7)	Direct each agent to the next destination (chooseNextEdge) - this can be done only when the agent is on a node (not on an edge) - this is the main api for the algorithm.

8)	Move the agents: this is the main method that “plays the game” - in order 
for an Agent to grab a pokemon, the agent needs to be on the same (directed edge) & the server should be called (move) when the Agent is “close-enough” to the pokemon.

9)	Get the game info (getInfo): returns the grade, and the number of moves of the current game. This data is printed at the end of each game.(We added this data of the screen og the GUI as you can see [here](https://github.com/Ofiregev/Ex4-oop/wiki/UI-presentation#case-0))


