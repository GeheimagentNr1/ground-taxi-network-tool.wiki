## Runways
### Exit
This is only the part of the holding point to the point where aircraft shall hold after vacating the runway.  
The line-ups and exits will be combined for the defined line-ups/exits.  

Regex pattern: ```[ ]*Exit[ ]*;[ ]*[0-3][0-9]([ ]*,[ ]*[0-3][0-9])*[ ]*;[ ]*[0-3][0-9]-(LEFT|RIGHT)([ ]*,[ ]*[0-3][0-9]-(LEFT|RIGHT))*[ ]*;[ ]*[^; \\n]+[ ]*;[ ]*[^; \\n]+(-[^; \\n]+)+([ ]*;[ ]*\\d+)?[ ]*;?[ ]*```  
Pattern: ```Exit; <Line Up Runways>; <Exit Runways>; <Intersection Name>; <Route>; [<Speed>;]```  

Line Up Runways: Runway identifiers separated by commas  
  for example, "05, 23"  
Exit Runways: Runway identifiers concatenated with a dash and LEFT or RIGHT defining if the exit is to the left or right of the runway  
  for example, "05-RIGHT, 23-LEFT  
Intersection Name: Name of the Exit/Intersection  
Route: [Check Route section](#Route)  
Speed (Optional): Taxispeed  
  Default: 10  

### Line Up
The part from the holding point to the point on the runway.  

Regex pattern: ```[ ]*LU[ ]*;[ ]*[0-3][0-9][ ]*;[ ]*[0-3][0-9][ ]*;[ ]*[^; \\n]+[ ]*;[ ]*[^; \\n]+(-[^; \\n]+)+" +
			"([ ]*;[ ]*\\d+)?[ ]*;?[ ]*```  
Pattern: ```LU; <Line Up Runway>; <Exit Runway>; <Intersection Name>; <Route>; [<Speed>;]```  

Line Up Runway: Runway identifier for which the Route is a line-up  
Exit Runway: Runway identifier for which the Route is an exit  
Intersection Name: Name of the Line-Up/Intersection
Route: [Check Route section](#Route)  
Speed (Optional): Taxispeed  
  Default: 10  

## Taxing
### Taxiways
Regex pattern: ```[ ]*[^; \\n]+[ ]*;[ ]*[^; \\n]+(-[^; \\n]+)+([ ]*;[ ]*[0-1][ ]*(;[ ]*\\d+)?)?[ ]*;?[ ]*```  
Pattern: ```<Taxiway Name>; <Route>; <Flag has Stands/Gate>; [<Speed>;]```  

Taxiway Name: Name of the Taxiway  
Route: [Check Route section](#Route)  
Flag has Stands/Gate: Has the Taxiway Stands or Gate?  
  Hint: Taxiway Names can be reused, but it is only one definition with stands or gates allowed!  
  Values: 0 for no, 1 for yes  
Speed (Optional): Taxispeed  
  Default: 20  

### Stands or Gates
Regex pattern: ```[ ]*(Stand|Gate)[ ]*;[ ]*[^; \\n]+[ ]*;[ ]*[^; \\n]+(-[^; \\n]+)+([ ]*;[ ]*[0-1][ ]*(;[ ]*\\d+)?)?[ ]*;?[ ]*```  
Pattern: ```<Stand|Gate>; <Stand/Gate Name>; <Route>; <Taxiout>; [<Speed>;]```  

Stand|Gate: Use "Stand" or "Gate", this is used for the naming in the Direct Taxi Routing menu "S<Gate/Stand Name>" for "Stand" and "G<Gate/Stand Name>" for "Gate"  
Stand/Gate Name: Stand/Gate Name/Number   
Route: [Check Route section](#Route)  
Taxiout: Is the Stand/Gate a Taxiout position?  
  Hint: Errors are shown, if  
    - a Taxiout is found, and the flag is 0  
    - no Taxiout is found and the flag is 1  
  Values: 0 for no, 1 for yes  
Speed (Optional): Taxispeed  
  Default: 10  

### Taxiout
Regex pattern: ```[ ]*Taxiout[ ]*;[ ]*[^; \\n]+[ ]*;[ ]*[^; \\n]+[ ]*;[ ]*[^; \\n]+(-[^; \\n]+)+([ ]*;[ ]*\\d+)?[ ]*;?[ ]*```  
Pattern: ```Taxiout; <Stand/Gate Name>; <Route>; [<Speed>;]```  

Stand/Gate Name: Stand/Gate Name/Number of the Taxiout   
Route: [Check Route section](#Route)  
Speed (Optional): Taxispeed  
  Default: 10  

## Route
