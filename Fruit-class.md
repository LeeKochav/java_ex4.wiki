## Fruit class
This class represents the set of operations applicable on a fruit.

**Fruit attributes:**
- Location
- Value
- Type- Apple/Banana
- Edge- which fruit is located on

**Fruit operations:**
- public Fruit(String jsonSTR) - Constructor init fruit attributes from a JSON string input.
- public Fruit() - Default constructor
- public int getType() - Getter for type attribute:
     - Type is terminate for each fruit by the game server.
     - Type can be - Apple/Banana
     - Apple - indicates that the fruit edge is from a source lower-key node to a higher destination node key.
     - Banana- indicates that the fruit edge is from a source higher key node to a lower destination node key.
- public Point3D getLocation() -  Getter for location attribute.- 
- public String toString() - toString- return the string that represents a fruit.
- public double getValue() - Getter for the value attribute of the fruit.
- public void setEdge() - Setter for the edge that the fruit is on it.
- public edge_data getEdge() - Getter for the edge that the fruit is on it.