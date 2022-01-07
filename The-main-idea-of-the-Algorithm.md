For scoring the most points in the game we decided to use a greedy algorithm that finds for each agent what is the next best vertex (“station”) he should go to.

When we thought about how to design our algorithm we thought about two main parameters:

1.	The game is online , so when the algorithm is running, we wanted to minimize the complexity of  the calculation about best catching pokemon.

2.	New pokemons can appear on the map all the time. so, the algorithm needs to check all the time what is the best pokemon to catch with his updated data.

We decided to iterate for each agent arriving at the vertex on the graph, and check what is the best pokemon for this moment to catch, when we choose one:

•	We mark the pokemon as “taken”, it prevents the other agent from trying to catch him.

•	We update the agent parameter of his pokemon target.

•	We update the list of the next station the agent is going.

To find the shortest path, and the stations the agent needs to do to catch a pokemon we use the Dijkstra algorithm from the current vertex of the agent .

The profit of pokemon built from his value dividing the time that will last to the agent to get to him.

This algorithm checks for each agent what is the best pokemon to take that no other agent takes already.
