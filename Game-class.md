## Game class

This class represents a game scenario of the "MAZE OF WAZE game" depends on a stage, [0-24], that is given.
This class uses a given an imported jar file -Game_Server that implemented a set of operations applicable to a game.

**Game attributes:**
- graph - directed weighted graph, this is the board that the robots and fruits are located on.
- fruits- a data structure that holds the fruit's elements -arrayList , that the robots need to collect.
- robots- a data structure that holds the robots elements- hashTable , this a synchronized data structure.
- scale_x, scale_y- attributes that hold the minimum and maximum of the X-axis and Y-axis of the graph nodes relevant for drawing.

**Game operations:**
- public Game() - Default constructor.
- public Game(int num_scenario) - Constructor, input a game scenario [0-24], launch a game service and init the game attributes.
- public dataStructure.graph getGraph() - Getter for the graph attribute.
- public void setGraph(dataStructure.graph graph) - Setter for the graph attribute .
- public ArrayList<Fruit> getFruits() - Getter for the fruits collection attribute.
- public void setFruits() - Setter for the fruits collection attribute:
     - This method call the "getFruits" function that method returns a list of strings that updates the fruits 
       collection, implemented in the game server.
     - After setting the fruits the collection of the fruits is being sorted by the value of the fruits.
     - The km parameter is an attribute of the Main_Thread class the relevant for the creation of the KML files for each 
       game.
- public Hashtable<Integer, Robot> getRobots() - Getter for the robots collection.
- private void initRobots() -
     - At the beginning of the game this function add the robots to the game and locate them in a strategic location.
     - The initialization location of each robot determinate's by the source node of the fruit edge.
     - This method call the function "toString" that method returns a string that represents the game state ,implemented 
       in the game server.
     - This string contains the number of robots that are applicable for this stage.
- public void setRobots() - Setter for the robots collection attribute.
     - This method call the "getRobots" function that method returns a list of strings that updates the robots 
         collection,implemented in the game server.
     - The km parameter is an attribute of the Main_Thread class the relevant for the creation of the KML files for each 
        game.
- public game_service getMy_game() - Getter for the game_service attribute.
- public void setMy_game(game_service my_game) - Setter for the game_service attribute.
- public void Update() -  This function updates the robots and fruits collections by using their set functions.
- private void setFruitsEdge(Fruit fruit) - 
     - This method connect fruit to his edge on the graph based on the fruit type , location and the nodes location.
     - Fruit is connect to an edge if and only if the distance between the the source node and the fruit,
       and the fruit to the destination node is equivalent,(<=Epsilon), to the distance between the source and the destination nodes.
     - Apple= type 1 -indicates that the fruit edge is from source lower key node to higher destination node key.
     - Banana= type -1 -indicates that the fruit edge is from source higher key node to lower destination node key.
- private void find_min_max_axis() - Iterate over the graph nodes and find the min, max X axis.
- private void find_min_max_yais() - Iterate over the graph nodes and find the min, max Y axis.
- public double[] getScale_x() - Getter for scale_x attribute.
- public void setScale_x(double[] scale_x) - Setter for scale_x attribute.
- public double[] getScale_y() - Getter for scale_y attribute.
- public void setScale_y(double[] scale_x) - Setter for scale_y attribute.