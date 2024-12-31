Welcome to the ground-taxi-network-tool wiki!

This documents how to use this tool.

1.) Draw the Ground Layout Network in, for example Google Earth, and name the route following the [[naming convention|Route-Naming-Conventions]] and export it as a kml File.
2.) Go to the config/application.yml and edit the following values
  - app.inputKmlFile: set the path of the exported kml file
  - app.processedKmlFile: Set the path, where the result Ground Layout Network as kml shall be saved
  - app.groundLayoutFile: Set the path, of the result Ground Layout Network, which is added to the EuroScope files
3.) Run the application with mvn clean spring-boot:run in the command prompt
4.) Check if there were error shown in the logs, that you have to fix
5.) Import the result kml file into Google Earth, set a colour and width for the line and check if the points were correctly connected.
6.) Add the Ground Layout Network to the EuroScope files
