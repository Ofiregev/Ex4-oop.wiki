>UML diagram of the project: 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/BwtgNyf/Ex4-uml.png" alt="Ex4-uml" border="0"></a>

in our project we run 3 main classes and 4 auxiliary classes.

## The main classes:

### 1: Digraph class
This class saves every list of the vertexes that exist in the graph.

We decided to match this object with a dictionary data structure for access to every node information with his exclusive key by O(1) Complexity.
Each key is a node id and each value is a node data (e.g {0:(id: 0, pos:(1,1,1)).

This class saves all the basic data about the inserted graph and it allowed for the user to add and remove edges and nodes.
***
### 2: Algo class
This class contains the "brain" of the game, it has the algorithms that need to be run on the given data and give back the best choices for the next station for each agent.

The algorithms:

1) ShortestPath- returns the shortest path from node id1 to node id2 using Dijkstra’s Algorithm. (All the edges have positive values). It returns a list that contains the value of the path between the two vertexes and the path by vertexes id (e.g. [3.54325,[1,3,5,2]]).

2) "distance" function- this function finds the edge which every pokemon is on. This maid by find the straight equation of each edge in the edges list and positioning  the pokemon pos in this equation. Because the graph is a directed graph the result of the function is define by the type of the pokemon( if the type is 1 it returns the answer which the source vertex is smaller than the destination vertex).

3) "min_price" and "time_to_take"-Those function calculate the value of the path by considering the speed of the specific agent and the pokemon value.

***
### 3: startGame class:
This class is based on the DiGraph class and on the Algo graph.

We may say that if the Algo class is the "brain" of the project, this class is the "heart" of the project.

It has the connection to the server that run the game and bring all the data for start the game and for running the GUI presentation.

Except of bringing all the data from the client it main function is to take all the classes and link them. This is done by the function : "next_station" that it mission is to choose for each agent the best next vertex to go.
***
## The auxiliary classes:

### 1: Node class
Node represent the details about each vertex.
Each node contains:
1) id (an int number)
2) position (string: "x value, y value,z value")
and has two dictionaries of edges:
I) “inEdge”: saves for every node the destination of the edge that goes from it and holds its weight.
II) “outEdge”: saves for every node the src of the edge that goes to it, and its weight.
each dictionary of the edge save the for other id node in the edge and the weight of the edge (e.g Node 1 {3:4.56, 0:7.98})
________________________________________
### 2: Edge class
The Edge object has 3 arguments:

The source node.

The destination node.

The weight of the edge.

Each edge is saved in the fit node and the fit dictionary (inEdge,outEdge..)
***

### 3: pokemon class
The Pokemon object has 7 arguments:
1)	info – all the data from the client in a list.
2)	The value of the pokemon.
3)	Position on the game board.
4)	Edge-the edge the pokemon is on(define by the distance function in the "Algo" class).
5)	Type- 1/-1, depend on the vertexes of the edge which the pokemon is on. (if the source vertex id is bigger than the destination vertex id the type is -1)
6)	Taken- resembles the status of the pokemon.
***

### 4: Agent class
The Pokemon object has 7 arguments:
1)	info – all the data from the client in a list.
2)	Src -the vertex id which the agent is on.
3)	Dest-the vertex id which the position needs to go.
4)	Speed
5)	Busy-represent the status of the agent (if is on a mission already).
6)	Pos-contains the pokemon position that taken.


