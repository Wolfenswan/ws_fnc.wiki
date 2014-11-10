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

### Modifying default values

The default values for parameters 5 & 6 are defined in the script-file. To modify those open _fn_createGarrison.sqf_ in a text-editor.

**Default classes**  
To change the default classes placed by createGarrison modify these lines:  
```
// Default classes (Arma 3)
// BLUFOR
ws_var_garrisonWest = ["B_Soldier_lite_F","B_Soldier_F"];
// OPFOR
ws_var_garrisonEast = ["O_Soldier_lite_F","O_Soldier_F"];
// INDEPENDENT
ws_var_garrisonIndp = ["I_Soldier_lite_F","I_Soldier_F"];
```

If for example you wanted to change the classes for the side _west_ to be FIA you would modify the line as such:
`ws_var_garrisonWest = ["B_G_Soldier_lite_F","B_G_Soldier_F"];`

**Default threshold**  
By default only up to 80% of a buildings possible positions will be filled by the function. To in- or decrease this value modify this line, modifying the value as needed:  
`_threshold = 0.8;`