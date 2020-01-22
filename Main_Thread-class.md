## Main_Thread class
This class represents the engine of the the "MAZE OF WAZE" game.

**Main_Thread attributes:**
- Game
- MyGameGui
- stage - game scenario [0-23]
- mode- manual/ automate
- km - KML_Logger element for the KML files.

**Main_Thread operations:**
- public Main_Thread() - Constructor initialize Main_Thread attributes.
- public static void init() - Initialize the welcome fame frame and sets the mode and stage attributes by user input.
- public void run() -  This function starts the game based on the mode selected, move the robots ,update the robots,fruits collection and repaint the GUI.
- public static void main(String[]args) - in function , run the thread.