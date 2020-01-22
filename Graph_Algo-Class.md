## Graph_Algo Class 
This class represents the "regular" Graph Theory algorithms.

**Graph_Algo operations:**  
- public void init(graph g)- Init this set of algorithms on the parameter - graph.
- public graph copy()- deep copy. 
- init(String file_name) - Load graph from a file, using deserialize.
- save(String file_name)- save graph to file using serialize.
- isConnected()- Returns true if and only if (iff) there is a valid path from EVREY node to each the other node.
- double shortestPathDist(int src, int dest)- returns the length of the shortest path between src to dest. Based on 
  Dijkstra algorithm. Throws an exception if src node or destination node input does not exist or invalid input.
- List<Node> shortestPath(int src, int dest)- returns the shortest path between src to dest - as an ordered List of nodes.
- List<node_data> TSP(List<Integer> targets)- computes a relatively short path which visit each node in the targets List.

Algorithm implementation is based on Dijkstra's algorithm:
[https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)

**Example:**  
```java
	Graph_Algo algoTest=new Graph_Algo();
        graph graph=new DGraph(2);
        graph.connect(0,1,10);
        graph.connect(1,2,20);
        algoTest.init(graph) 
```