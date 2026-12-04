---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_ASSIGNED_LOCATION_SLOT_ID

```c
// 0x8292BC7DDD7DFB5C
int _GET_ASSIGNED_LOCATION_SLOT_ID(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD0AB0",
 "calls": 117,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: 142f6a610 finds the location, climbs parents (+0x88) to the slotted one, finds the slot whose 0x28-byte entries hold the hash, returns its int (+0x2c, or entity comp 0x4BA17616 value via 145ed08b0). Result fed to _SET_PLAYER_ACTION_DISPLAY_INDEX."
}
```
