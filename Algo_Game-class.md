## Algo_Game class

This class represents the game when the mode is automated.

**Algo_Game attributes:**
- Game
- Graph_Algo ag= relevant for shortestPath calculation.
- robots_paths- HashTable that holds for each robot the list of nodes to the currently targeted fruit.
- fruits_paths - HashTable that holds for each robot it's targeted fruit.

**Algo_Gameoperations:**
- public Algo_Game() - Default constructor.
- public Algo_Game(Game game) - Constructor initialize Algo_game attributes.
- public void MoveRobots() -This method allocates next robot's destination
     - If the robot next node equals fruit node destination, invoke the use of the equation that making sure the robot 
       will collect the fruit.
     - Equation : dt=(n*w)/s
     - n= (distance fruit source node && fruit actual location)/(distance fruit source node && fruit destination node)
     - w= fruit's edge weight
     - s= robot's speed
- private void initRobotPath() - First init of the hashtable that hold each robot it's path to the targeted fruit.
- private int nextNode(int rid) -
     - Set the next node of the robot according to the list that holds the path to the targeted fruit.
     - When the robot moves to the next destination in the list, this destination is removed.
     - When the path list is empty it indicated that the robot reached the fruit and need to reallocate a new fruit to the 
       robot.
- private Fruit findClosestFruit(Robot robot) - Find the nearest fruit for each robot.
     - Fruit_status indicates if the fruit is available to be the target of the robot.
