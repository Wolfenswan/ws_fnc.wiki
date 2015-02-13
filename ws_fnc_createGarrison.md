The createGarrison function populates buildings in the given radius with units of the chosen side. All units will belong to the same group (for perfomance reasons) but engage individually. With vanilla AI The units will mostly stay on their given position but turn to engage known enemies.

A more in-depth usage guide can be found [here](http://www.folkarps.com/forum/viewtopic.php?f=48&t=1224&p=8310#p8310).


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

**Return value**  
The function returns an array of all units created.

### Modifying default values

The default values for parameters 5 & 6 are defined in the script-file. To modify those open _fn_createGarrison.sqf_ in a text-editor.

**Default classes**  
To change the default classes placed by createGarrison modify these lines:  
```
// Default classes (Arma 3)
// NATO
_garrisonNATO = ["B_Soldier_lite_F","B_Soldier_F"];
// CSAT
_garrisonCSAT = ["O_Soldier_lite_F","O_Soldier_F"];
// AAF
_garrisonAAF = ["I_Soldier_lite_F","I_Soldier_F"];
// FIA
_garrisonFIA = ["B_G_Soldier_lite_F","B_G_Soldier_F"];
// CIVILIAN
_garrisonCIV = [""];
```

If for example you wanted to change the classes for the nato faction to be FIA you would modify the line as such:  
`_garrisonNATO = ["B_Soldier_AR_F","B_Soldier_RAT_F"];`

To modify which faction is spawned for which side by default modify this this section:
```
// If default classes are being used, select the corresponding array
if (count _classes == 0) then {
 switch (_side) do {
  case west: {_classes = _garrisonNATO};
  case blufor: {_classes = _garrisonNATO};
  case east: {_classes = _garrisonCSAT};
  case opfor: {_classes = _garrisonCSAT};
  case resistance: {_classes = _garrisonAAF};
  case independent: {_classes = _garrisonAAF};
  case civilian: {_classes = _garrisonCIV};
 };
};
```

For example, to spawn FIA for the side west, you would change these values:
```
 case west: {_classes = _garrisonFIA};
 case blufor: {_classes = _garrisonFIA};
```

**Default threshold**  
By default only up to 80% of a buildings possible positions will be filled by the function. To in- or decrease this value modify this line, modifying the value as needed:  
`_threshold = 0.8;`


### Examples
`["mkrOutpost",50,resistance] call ws_fnc_createGarrison;`  
This will create units in buildings 50m around the marker named "mkrOutpost". The number of units will the the number of buildings in the radius divided by 2. The classes of the units will be taken from the default array (by default light riflemen).  

    `[UnitNATO_General,150,west,50,0.7,["B_Soldier_AR","B_Soldier_GL"]] call ws_fnc_createGarrison;`  
Place 50 NATO soldiers in buildings in a 150m radius around the Object (unit) named UnitNATO_General. All of them will be either AT or Grenadier. Only fill the buildings to 70% percent.
