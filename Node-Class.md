## Node Class 
This class represents a node (vertex) in a (directional) weighted graph and operations applicable to it based on node_data interface.
  
**Node attributes:**
- key
- location
- info
- tag
- weight

**Node operations:**  
- public Node(){} -default constructor.
- public Node(int key)- constructor.
- public Node(node_data n)- copy construcor.
- public int getKey()- Return the key (id) associated with this node.
- public Point3D getLocation()- Return the location (of applicable) of this node, if none return null.
- public void setLocation(Point3D p)- Allows changing this node's location.
- public double getWeight()- Return the weight associated with this node.
- public void setWeight(double w)- Allows changing this node's weight.
- public String getInfo()- return the remark (meta data) associated with this node. 
- public void setInfo(String s)- Allows changing the remark (meta data) associated with this node.
- public int getTag()-Temporal data (aka color: e,g, white, gray, black) which can be used be algorithms 
- public void setTag(int t)- Allow setting the "tag" value for temporal marking an node - common practice for marking by 
  algorithms.Temporal data (aka color: e,g, white, gray, black) white=1, grey=2, black=3.

**Example:** 
```java
Node node=new Node(0) 
```