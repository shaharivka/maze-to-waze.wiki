*Welcome to the OBeEX2 wiki- The maze of waze!*
![תמונה לויקי](https://user-images.githubusercontent.com/57682267/71815554-83043d00-3088-11ea-8625-55c611cb2d22.png)

![](https://im6.ezgif.com/tmp/ezgif-6-173f9b98fb86.png)

This project represent 5 calsses:

**nodedata Class:**

This class will build a single node,Each node contains:
*Key* 
- the ID of the created node in the graph.
*Tag*
the tag of the current node. Tag is something build for us to mark in some functions if we will visit the node .
*Weight*
Each node will have a weight that will represented the cost that will take you to get throw this node.
*Location* 
Each node will have his own location (x,y,z) 
*Info* 
A string that helps us save information about a node.
In order to build nodedata there is some constructor:
- Defult constructor 
- Constructor ( key, location ,weight ,tag)
- Copy constructor-gets another node and copy it .

**edgedata Class:**

This class will build an edge between two nodes.
Each Edge contain:
*Src*
 the node the edge is coming from.
*Dest*
the detestation of the edge,that mean the node we are headed to .
*Tag*
 the tag of the current edge ,tag is something build for us to mark in some functions if we will visit the edge
*Weight*
 Each edge will have a weight that will represented the cost you have if you choose this edge.
*Info*
this is for us to have info on what we are working on.
In order to build Edge there is some constructor:

-  Defult constructor.
-  Constructor that get (Src, Dest, Weight ,tag)
-  Copy constructor.

***DGraph Class:*** 

A graph builts by points and edges. 
Each graph contain a collection of node and a collectiom of edges, 
Our information of nodes and edges is saves on HashMaps to helps us gets information effectively.

**main methods:**

**- AddNode:**

 This method will add a node to the graph.

**- Connect:**

 This method connect between 2 node(src,des), in this way we have our new edge on the graph.

**- RemoveNode:**

This method will delete a certain node from the graph , with each node that we are deleting we will also delete all of the nodes that are connectes to it.To do so we will first delete the specific node from our collection of nodes (from the HashMap), and then we will pass on all HashMaps of edges and delete all the edges that connect to this node.

**- RemoveEdge:**

 This method delete an edge from the graph.

*- GetV:* 
This method will give us the collection of nodes in the graph.

*- GetE:* 
This method will give us the collection  of edges in the graph.

*- GetMC:*
 brings the modeCount

***GUI Class***

This class draw the the grap.

**Graph_Algo Class:**
In this class we have difrent algoritems that solve diffrents problems on our graph! 

**Init:** 
This method will get a graph from the user or from a file and create the graph.

**Copy:** 
This method will copy a graph.

**Save:** 
This method saves the graph as a file.

**IsConnected:** 

This method will check if the graph is connect.
A connect graph is a graph witch each node can get to all other 
node in the graph.
when we want to connect a new edge,if this edge is already exist(we have this src and dest but not the same weight) we will add the new edge with the new weight. 

**ShortestPathDist:**
This method returns the length of the shortest path between src to dest.
ShortestPath: with this method we can have the shortest pass between 2 node (src,des).

**TSP:** 

This method will get a list of nodes and will find a path that will visits all those node on the list.  
We will send the graph to the IsConnect function, if the graph is not connected we have a function that will copy our graph, remove all the nodes that aren't on the list, and then if the graph is conneded- we will send back the new graph to TSP function, if not we will return null (because TSP is working only on a connecnted list.
If the graph is connect the Tsp function works as follows:
we go over the list of targets that we got, with 2 pointers, one pointer that stands on the "src" node and one function that stands on the "dest" node. each time we will call the Shortpass function and mark this node(tag) as a node that we already visit it. and then delete this node that we marked from the return list, in that way we will go over all the targets that we got.

 



