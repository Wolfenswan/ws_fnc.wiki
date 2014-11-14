The function will mount the units of the passed groups into the passed vehicles. Crew seats can either be ignore or slotted and fireteam cohesion can be respected (i.e. groups won't be split between vehicles). The function has also been included into as F3 as the [F3 PreMount component](http://ferstaberinde.com/f3/en//index.php?title=PreMount_Component).

## USAGE
**Minimal:**  
[\[array of vehicles],[array of strings]] call ws_fnc_loadVehicle  
**Full:**  
[[array of vehicles],[array of strings],boolean,boolean] call ws_fnc_loadVehicle

**PARAMETERS**
```
1. Array containing all vehicles to be loaded                      | Mandatory - array with object-names
2. Array containing all groups to be loaded                        | Mandatory - array with group-names as strings
3. Whether to load into crew slots or not                          | Optional - default is true
4. Whether to prioritize filling vehicles over group cohestion     | Optional - default is false
```

**Returns**  
An array of all units which couldn't be loaded.

**Note**  
If a unit isn't local to where the function is called it won't be moved into the vehicle. To load player units it's best to call this function before the init.sqf is processed, e.g. from a logic initialization field.