## Robot class
This class represents the set of operations applicable on a robot.

**Robot attributes:**
- id
- value- represent the sum of collecting fruit values in the game.
- src- related to the source node that the robot is on it.
- dest- related to the destination node that the robot is moving to.
- Location
- speed- robot's speed, increases during the game when the robot collects fruits.

**Robot operations:**
- public Robot(String jsonSTR) - Constructor inits a robot attributes from a JSON string input.
- public Robot() - Default constructor
- public int getId() - Getter for the id of the robot.
- public void setId(int id) -  Setter for the robot id.
- public double getValue() - Getter for the robot value.
- public void setValue(double value) - Setter for the robot value.
- public int getSrc() - Getter for the robot source node that the robot is on it.
- public void setSrc(int src) - Setter for the robot source node that the robot is on it.
- public int getDest() - Getter for the robot destination node.
- public void setDest(int dest) - Setter for the robot destination node.
- public double getSpeed() - Getter for the robot's speed attribute.
- public void setSpeed(double speed) - Setter for the robot's speed.
- public Point3D getLocation() - Getter for the robot's location.
- public void setLocation(Point3D location) - Setter for the robot's location.
- public String toString() - Return a string that represents a robot .
