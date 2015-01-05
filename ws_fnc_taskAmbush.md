The taskAmbush will cause a group of AI to pick a spot over-looking the designated area to ambush. They will go into stealth mode until hostile targets are in the killzone or too close to the group itself. In any of these cases they will begin engaging.

### Usage  
Place a group of AI units and the center point of your killzone (can be anything but I suggest using an empty marker).
Give the AI group a move waypoint and in this waypoint's _on activation_ field put:

**Minimal:**
[group this,"MarkerName"] call ws_fnc_taskAmbush;

**Full:**
[group this,"MarkerName",[killzone x,killzone y],max. distance to ambush, minimal distance to ambush] call ws_fnc_taskAmbush;

**PARAMETERS**
```
1. The ambush group | MANDATORY
2. The position to be ambushed | MANDATORY - can be marker, object, group or positional array
3. The killzone in [x,y]around the position (if enemies enter, the group engages) | OPTIONAL (default: [50,50])
4. The radius in which to find a spot overlooking the ambush site | OPTIONAL (default: 400)
5. The minimal distance the overwatch has to be from the ambush location | OPTIONAL (default: 100)```