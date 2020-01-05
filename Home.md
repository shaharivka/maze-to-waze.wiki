Welcome to the maze-to-waze wiki!
This project represent 5 calsses:
- nodedata Class:
This class will build a single node.
Each node contains:
Key - the ID of the created node in the graph.
Tag - the tag of the current node is going to change if we will visit the nod .
Weight - Each node will have a weight that will represented the cost that will take you to get throw this node.
Location - Each node will have a location (x,y,z) . it will help us after to build the graph.
Info - this is for us to have info on what we are working on.
In order to build Node there is some constructor:
- Defult constructor 
- Constructor that get: key, location ,weight and tag.
- Copy constructor .
- edgedata Class:
This class will build a single edge.
Each Edge contain:
Src - from witch nod the edge is coming from (we will find this node with his key).
Dest - the detestation of the edge . that mean the node we are headed to (we will find this node with his key) .
Tag - the tag of the current edge is going to change if we will pass this edge. 
Weight - Each edge will have a weight that will represented the delay that will cost you If you choose this edge.
Info- this is for us to have info on what we are working on.
In order to build Edge there is some constructor:
- Defult constructor.
- Constructor that get Src, Dest, Weight and tag.
- Copy constructor.
- DGraph Class: will build a graph that that its built by points and edges. 
each graph contain a collection of node (with the help of 
node class) and a collectiom of edges (with the help of edges class)
our graph data is save in a Hash table . 
we have one Hash table for all our nods and one more for our edge(we can find by the src\des)
main methods:
AddNode: This method will add a node to the graph.
Connect: This method connect between 2 node(src,des) and like this we have our new edge in the graph.
RemoveNode: This method will delete a certain node from the graph , but also we need to check all the edges that connected
to this node and delete them.
RemoveEdge: This method delete certain edge from the graph.
GetV: This method will give us the nodes collection of the graph.
GetE: This method will give us the edges collection of the graph.
Node size.
GetMC: bring the modeCount
- GUI Class
This class draw the the grap.
- Graph_Algo Class: In this class we have difrent algoritems that solve diffrents problems on our graph! 
Init: This method will get a graph from the user or from a file and create a Dgraph.
Copy: This method will copy(a deep copy) this graph.
Save: This method saves the graph to a file.
IsConnected: This method will check if the graph is connect. that mean wee will check if each nod can get to each other 
node in the graph. when we do the connect we add a new edge. if this edge is already exist(we have this surc and des but not the same weight) we will add the new edge with the new weight. 
ShortestPathDist: This method returns the length of the shortest path between src to dest.
ShortestPath: with this method we can have the shortest pass between 2 node (src,des).
TSP: This method will get a list of nods and will find a path that will visits all those node on the list. first we will 
send the graph to our IsConnect function. if the graph is connect we continue to tsp and receive a path that include all the nod in the list.if the graph is not connect we have a function that will coppy aour graph, remove all the nod that aren't on the list. we will send this new graph to IsConnect and then if its true we send it to TSP and we have the path. if this new graph is not connect then we return null.   

 



