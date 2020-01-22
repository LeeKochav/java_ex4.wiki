## Algo_Game class

This class represents the game when the mode is automated.

**Algo_Game attributes:**
- Game
- Graph_Algo ag= relevant for shortestPath calculation.
- robots_paths- HashTable that holds for each robot the list of nodes to the currently targeted fruit.

**Algo_Gameoperations:**
- public Algo_Game() - Default constructor.
- public Algo_Game(Game game) - Constructor initialize Algo_game attributes.
- public void run() - While game is running, for each robot allocate it's next destination, if the robots destination is  
  -1, based of the robot list path.
- private void initRobotPath() - First init of the hashtable that hold each robot it's path to the targeted fruit.
- private int nextNode(int rid) -
     - Set the next node of the robot according to the list that holds the path to the targeted fruit.
     - When the robot moves to the next destination in the list, this destination is removed.
     - When the path list is empty it indicated that the robot reached the fruit and need to reallocate a new fruit to the 
       robot.
