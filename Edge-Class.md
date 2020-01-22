## Edge Class 
This class represent a directional edge(src,dest) in a (directional) weighted graph and operations applicable on it based on edge_data interface.  

**Edge attributes:**
- src
- dst
- tag
- weight
- info

**Edge operations:**
- public Edge()-default constructor.
- public Edge(node_data src,node_data dst ,double weight)- constructor.
- public int getSrc()- Return the id of the source node of this edge.
- public int getDest()- The id of the destination node of this edge.
- public double getWeight()-Return the weight of this edge (positive value).
- public String getInfo()- Return the remark (meta data) associated with this edge.
- public void setInfo(String s)- Allows changing the remark (meta data) associated with this edge.
- public int getTag()- Temporal data (aka color: e,g, white, gray, black) white=1, grey=2, black=3.
- public void setTag(int t)-  Allow setting the "tag" value for temporal marking an edge.

**Example:**
```java
Edge edge=new Edge(n1,n2,10);
```
