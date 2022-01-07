For scoring the most points in the game We decide to use a greedy algorithm that finds for each agent what is the next best vertex (“station”) he should go to. 
  
when we think about how to design our algorithm we think about two main parameters:  
1.  The game is online , so when the algorithm is running we want the complexity of calculation about best catching pokemon to be low.
2.  New pokemons can appear on the map all the time. so the algorithm need to check all the time what is the best pokemon to catch with his updated data. 

We decide to iterate For each agent arriving at the vertex on the graph, and check what is the best pokemon for this moment to catch, when we choose one:  
- we mark the pokemon as “taken”, it prevents the other agent from trying to catch him.  
- we update the agent parameter of his pokemon target.  
- We update the list of the next station the agent is going.  
 
To find the short path, and the stations the agent needs to do to catch a pokemon we use the dijkstra algorithm from the current vertex of the  agent .  

the profit of pokemon built from his value dividing the time that will last to the agent to get to him.  

This algorithm checks for each agent what is the best pokemon to take that no other agent takes already.  
