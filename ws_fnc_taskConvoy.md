The taskConvoy function provides a way to keep AI convoys reliably en route and in formation. Once the convoy reaches it's destination or is being engaged all infantry in cargo as well as the drivers of non-combat vehicles will dismount and move to "sentry"-waypoints within a small radius. The function owes a lot to [Norrin's ARMA2 convoy script](http://forums.bistudio.com/showthread.php?152279-norrin-s-ArmA2-scripts-ported-to-ArmA3), especially the math part.

### Usage  
Place an un-grouped selection of vehicles. All trailing vehicles should share the name of the leading vehicle followed by _n, where n is an incrementing number (e.g.: veh, veh_1, veh_2).  
Place markers indicating the convoy route, ideally on roads. All markers should share the name of the first marker followed by _n, where n is an incrementing number (e.g.: mkr, mkr_1, mkr_2).  
The vehicles should have generous spacing between them. The more markers you place the better.

Give the first vehicle a move waypoint a few m away and put this in it's _on activation_ field:

**Minimal:**  
[leadingVehicleName,"firstMarker"] spawn ws_fnc_taskConvoy  
**Full:**  
[leadingVehicleName,"firstMarker",speedLimit] spawn ws_fnc_taskConvoy  

**PARAMETERS**
```
1. The leading vehicle (all other vehicles should share the same naming template) | MANDATORY - object
2. The first marker indicating the convoy route (all other markers should share the naming template) | MANDATORY - can be marker, object or positional array
3. Speed limit in km/h (the slower the more reliably the convoy will move) | OPTIONAL - any number (default: 14)
```

### EXAMPLE
`[cv,"cvwp"] spawn ws_fnc_taskConvoy`  
All vehicles sharing the cv-name (cv,cv_1,cv_2...) would follow the route indicated by the markers sharing the "cvwp"-name ("cvwp","cvwp_1","cvwp_2"...)