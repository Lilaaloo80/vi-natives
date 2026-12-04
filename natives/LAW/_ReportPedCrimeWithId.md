---
ns: LAW
confidence: rage.tools exe-ghidra-consensus-3
---
## _REPORT_PED_CRIME_WITH_ID

```c
// 0x034AA91DFBAF133D
Any _REPORT_PED_CRIME_WITH_ID(Entity ped, Any* factionTraceInfo, Any recordId);
```

Records a crime described by a faction trace info object against a ped for a faction, and returns the id of the record created.

### Parameters
The first argument is the ped the record is attached to (scripts pass the player ped or the vehicle ped). The second is a pointer to a script object that scripts call `factionTraceInfo`; the code reads these fields: `f_8` the faction hash (scripts pass `Hash("law")`), `f_C` an entity (the player ped in the scripts read, resolved as a ped by the game), `f_1C` the crime type (must be non-zero), `f_20` an array of hashes, `f_28` a position, `f_38` a float, `f_3C` a float duration in minutes (`-1.0` for no limit, converted to game time by the game), `f_40`, `f_41`, `f_42` booleans (scripts set `f_40` and `f_41` to true). The third argument is an id (scripts pass 0 or a value obtained from another script call) stored in the record.

### What the game does
It returns 0 without doing anything when the ped does not resolve, when `f_1C` or `f_8` is 0, or when `f_C` does not resolve to a ped; with the null ped it returned 0. Otherwise it packs the two entity handles, the crime, the faction, the radius, the duration and the booleans into a record and adds it to the crime records, returning the record id.

### Not tested
A call with a real object was not run: it needs the game's script object, with 16-byte aligned fields read by the code and a script array, and a crime record on the player in a shared game could start a police response. Everything about real calls comes from the code and the scripts.

## Parameters
* **ped**: The ped the crime record is attached to. The null entity makes the native return 0.
* **factionTraceInfo**: Pointer to the script object holding the faction hash (f_8), the entity (f_C), the crime type (f_1C), a hash array (f_20), a position (f_28), a float (f_38), the duration in minutes or -1 (f_3C) and booleans (f_40 to f_42).
* **recordId**: An id stored with the record; scripts pass 0 or an id from another call.

## Return value
The id of the crime record created, or 0 when nothing was recorded.

## Research
```json
{
 "rva": "0x03C1B330",
 "calls": 7,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "143c1b870 needs a struct with crime type (f_1C), faction (f_8) and offender ped (f_C), converts f_3C minutes to game time and records it on the entity's law data under the id from 0xCA27; scripts fill law/PLAYER_PED_ID/crime hash first. | third blind reading agrees: _REPORT_CRIME_WITH_INCIDENT_ID"
}
```
