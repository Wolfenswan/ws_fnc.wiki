The createGarrison function populates buildings in the given radius with units of the chosen side. With vanilla AI The units will be mostly stay on their given position but turn to engage known enemies.

### Calling the function

**Minimal**  
[center,radius,side] call ws_fnc_createGarrison
**Full**  
[center,radius,side,number,number,array] call ws_fnc_createGarrison

**Parameters**
```
1. Center of town. Can be marker, object or location | MANDATORY - string (markername) or object name  
2. Radius of area to be considered                   | MANDATORY - int  
3. Side of units to spawn                            | MANDATORY - side (east, west, resistance)  
4. Number of units.                                  | OPTIONAL - number - default is No. of available buildings/4  
5. threshold of building positions that can be occupied in the buildings in the area | OPTIONAL - number between 1 (=100%) and 0, default is set below  
6. Array of classes to spawn                         | OPTIONAL - array of strings  
```