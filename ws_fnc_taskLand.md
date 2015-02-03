The taskLand function is meant to be an easy way to call a helicopter to a specific location for evac or drop-off. It slightly adjusts the pilot behavior during run-time to lessen the effect of nearby enemies or incoming fire on the pilot's behavior.

### Usage  
Required are a named helicopter and a named object or marker to indicate the landing spot. You can spawn the function from either the on-act field of a way-point or any other script. No locality checks are in place, so make sure to spawn it only once. 

**Minimal:**  
[HeliName,"LZ"] spawn ws_fnc_taskLand 

**Full:**  
[HeliName,"LZ",waitTime,"Base"] spawn ws_fnc_taskLand  

**PARAMETERS**
```
1. The helicopter | MANDATORY
2. The position to land on | MANDATORY - can be marker, object or positional array
3. The max. time to wait after touching ground (will take off when full) | OPTIONAL - any number (default: 15s)
4. The position to move to after landing | OPTIONAL - can be marker, object or positional array (default: helo starting position)
```

### EXAMPLES
`[VehAAF_H,UnitAAF_CO] spawn ws_fnc_taskLand;`

would cause the helicopter named "VehAAF_H" to take off, fly towards the object named "UnitAAF_CO" and land to disgorge it's troops or wait for 15s. Then it moves back to it's starting spot.

`nul = [vehicle (leader group this),position this,30,"mkrExtract"] spawn ws_fnc_taskLand;`

in the on Act. Field of a helicopter's WP would cause the helicopter to land at the WP's center, wait for up to 30s and then move to the marker named "mkrExtract". I'd suggest to give the WP an activation radius of at least 200.