## KML_Logger class
This class represent a KML_Logger object that creates a KML file for each game.

**KML_Logger attributes:**
- stage
- StringBuilder - to concat all the game info.

**KML_Logger operations:**
- public  KML_Logger() - Default constructor.
- public KML_Logger(int stage) - Constructor, initialize the object and concat the standard start of a KML file.
- public void kmlStart() - Concat the opening string for the KML file and sets the elements of the game such as: node, fruit and robot that will be added as a placemark to the KML file.
- public void addPlaceMark(String id, String location) -  Add placemark to the KML file, each game element has a placemark id.
- public void kmlEnd() - Concat the closing string for the KML file and create a kml file name=stage.kml and save it to the data folder in this project.