## MyGameGUI class
This class represents a Graphical User Interface - GUI of the game.

**MyGameGUI attributes:**
- Game .
- mode- manual /automate .

**MyGameGUI operations:**
- public MyGameGUI() - Default constructor.
- public MyGameGUI(Game g, int mode) - Constructor of MyGameGui initialize the game by a given stage input, mode of the game and the GUI frame.
- private void init() -Initialize the GUI frame, if the mode is manual , mouse listener is available.
- private double scale(double data, double r_min, double r_max, double t_min, double t_max) -  This function scale game elements given location into the GUI frame.
- public void paint(Graphics g) - Paint GUI, BufferedImage, Graphics2D- these variables are used for double buffering that disable frame flickering.
- private void paintGraph(Graphics2D g) - This function draws the graph elements- nodes, edges, and the direction of the edges.
- private void paintFruits(Graphics2D g) - This function draws the fruits.
- private void paintRobots(Graphics2D g) - This function draws the robots.
- public void mouseClicked(MouseEvent e) -
     - This function is relevant for manual mode, when the user click on the screen a MouseEven is caught.
     - The user insert for each robot the next destination node.
     - Robot next node destination allocation is allowed if and only if the robot destination is -1,
     - Robot destination equal to -1 in two options:
       1. The robot reached the previous destination allocation
       2. At the start of the game all robots destinations are set to -1.
     - Only neighbors nodes, source node and destination share an edge, are valid for robot movement.
     - New destination is set by the chooseNextEdge function from the game server. 
- private void showStageBestResults(int stage) - Using SQL query shows current stage best users score.
- private void showUserResults(int id) -  Using SQL query shows for each stage the best score of the user.
- private void showGameResults() -  Using SQL query shows all users scores for all stages.