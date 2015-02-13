The taskAmbush will cause a group of AI to pick a spot over-looking the designated area to ambush. They will go into stealth mode until hostile targets are in the killzone or too close to the group itself. In any of these cases they will begin engaging.

### Usage  
Place a group of AI units and a trigger with a radius to indicate your killzone. Set the trigger's activation to the side of the convoy and "present", countdown and timeout are optional. The other settings don't matter.

**Minimal:**
[group this,triggerName] call ws_fnc_taskAmbush;

**Full:**
[group this,triggerName,max. distance to ambush, minimal distance to ambush] call ws_fnc_taskAmbush;

**PARAMETERS**
```
1. The ambush group | MANDATORY
2. The killzone | MANDATORY - needs to be a trigger with activation set to "convoy side - present"
3. The radius in which to find a spot overlooking the ambush site | OPTIONAL (default: 350)
4. The minimal distance the overwatch has to be from the ambush location | OPTIONAL (default: 100)
```