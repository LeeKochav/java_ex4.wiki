## DGraph Class

This class represents a directional weighted graph that supports a large number of nodes (over 100,000) operations applicable to it based on graph interface.
Nodes implemented by HashMap (key=node.key value=node_data)
Edges implemented by HashMap (key=src node key, value= HashMap: key=dst node key, value= edge_data).

**Graph attributes:**    
- nodes
- edges
- change

**Graph operations:**
- public DGraph()-default constructor.
- public DGraph(int num) - num represents a number of nodes. This constructor is relevant for testing.
- public node_data getNode(int key)-return the node_data by the node_id.
- public edge_data getEdge(int src, int dest)- return the data of the edge (src,dest), null if none.
- public void addNode(node_data n)-  add a new node to the graph with the given node_data. If node already exist in the 
  graph throw RuntimeException.
- public void connect(int src, int dest, double w)- Connect an edge with weight w between node src to node dest. Connect 
  if and only if both src and dest exist in graph, if src node did not have edges yet create new edges parameter 
  otherwise, add the new edge.
- public Collection<node_data> getV()- This method returns a pointer (shallow copy) for the collection representing all 
   the nodes in the graph. 
- public Collection<edge_data> getE(int node_id)-This method returns a pointer (shallow copy) for the collection 
  representing all the edges getting out of the given node (all the edges starting (source) at the given node).  
- public node_data removeNode(int key)- Delete the node (with the given ID) from the graph and removes all edges which 
  starts or ends at this node.
- public edge_data removeEdge(int src, int dest)- Delete the edge from the graph.
- public int nodeSize()- return the number of vertices (nodes) in the graph.
- public int edgeSize()- return the number of edges (assume directional graph).
- public int getMC()-  return the Mode Count - for testing changes in the graph. changes can be : add/remove node, 
  add/remove edge.

**Example:**
```java
DGraph g= new DGraph();  
	Node n0 = new Node(0);
	Node n1 = new Node(1);
	g.addNode(n0);
	g.addNode(n1);
	g.connect(0, 1,10 ); 
```