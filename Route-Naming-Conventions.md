## Runways
### Exit
This is only the part of the holding point to the point where aircraft shall hold after vacating the runway.  
The line-ups and exits will be combined for the defined line-ups/exits.  

Regex pattern: ```[ ]*Exit[ ]*;[ ]*[0-3][0-9](L|C|R)?([ ]*,[ ]*[0-3][0-9](L|C|R)?)*[ ]*;[ ]*[0-3][0-9](L|C|R)?-(LEFT|RIGHT)([ ]*,[ ]*[0-3][0-9](L|C|R)?-(LEFT|RIGHT))*[ ]*;[ ]*[^; \\n]+[ ]*;[ ]*[^; \\n]+(-[^; \\n]+)+([ ]*;[ ]*\\d+)?[ ]*;?[ ]*```  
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

Regex pattern: ```[ ]*LU[ ]*;[ ]*[0-3][0-9](L|C|R)?[ ]*;[ ]*[0-3][0-9](L|C|R)?[ ]*;[ ]*[^; \\n]+[ ]*;[ ]*[^; \\n]+(-[^; \\n]+)+([ ]*;[ ]*\\d+)?[ ]*;?[ ]*```  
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
Pattern: ```<Taxiway Name>; <Route>; <Flag has Stands/Gate/Taxiout>; [<Speed>;]```  

Taxiway Name: Name of the Taxiway  
Route: [Check Route section](#Route)  
Flag has Stands/Gate/Taxiout: Has the Taxiway Stands, Gates or Taxiouts?  
  Hint: Taxiway Names can be reused, but it is only one definition with stands or gates allowed!  
  Values: 0 for no, 1 for yes  
Speed (Optional): Taxispeed  
  Default: 20  

### Stands or Gates
Regex pattern: ```[ ]*(Stand|Gate)[ ]*;[ ]*[^; \\n]+[ ]*;[ ]*[^; \\n]+(-[^; \\n]+)+([ ]*;[ ]*[0-1][ ]*(;[ ]*\\d+)?)?[ ]*;?[ ]*```  
Pattern: ```<Stand|Gate>; <Stand/Gate Name>; <Route>; [<Taxiout>; [<Speed>;]]```  

Stand|Gate: Use "Stand" or "Gate", this is used for the naming in the Direct Taxi Routing menu "S<Gate/Stand Name>" for "Stand" and "G<Gate/Stand Name>" for "Gate"  
Stand/Gate Name: Stand/Gate Name/Number   
Route: [Check Route section](#Route)  
  Special Conditions: The route contains only the "Stand/Gate Name" and "Taxiway Names" and optional "_" empty names. The points with the taxiway names are automatically added to the taxiway and the crossings are generated like this.  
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
  Special Conditions: The route contains only the "Stand/Gate Name" and "Taxiway Names" and optional "_" empty names. The points with the taxiway names are automatically added to the taxiway and the crossings are generated like this.  
Speed (Optional): Taxispeed  
  Default: 10  

## Route
The route is a concatenation of Crossing Names and dashes.  
The Crossing Names are used to automatically connect the taxiway, exits and line-ups by using the first found coordinate everywhere where the name is used.  
In case of Taxiouts and Gates/Stands only the Stand/Gate Name as target point and taxiway names are used. The points with the taxiway names are automatically added to the taxiways to connect them. Not need to define each crossing between Taxiway and Gate/Stand/Taxiout for the Taxiouts.  
Hint: This adds the effect, that you don't need to make the taxiways with Gates/Stands/Taxiouts perfectly detailed, because they're details from the automatically added Gate/Stand/Taxiout Crossing Points.  
A route has to have at least 2 Crossing Names. In this case, the first and the last point are the crossing, even if the path has more than 2 points.  
If a route has move than 2 Crossing Names, there has to be a Crossing Name for each point in the path. If a point does not have a crossing, use underscore (_) to make the point as a point without crossing.  
If one end of the Taxiway end without a connection or a line-up ends on the runway, use END a Crossing Name.