---
ns: PLAYER
aliases: ["_HAS_PLAYER_TELEPORT_FINISHED", "_HAS_PLAYER_GOT_STORED_VEHICLE_MODEL"]
confidence: rage.tools estimate low
---
## _HAS_PLAYER_STORED_CURRENT_VEHICLE

```c
// 0x822CE9FAF9E9B7DE
BOOL _HAS_PLAYER_STORED_CURRENT_VEHICLE(BOOL p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04502730",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: (bool default)->bool; resolves local player's current vehicle (14285bcd0), its spawn-record key (hash@+0x88,byte+0x19b) == player comp +0x1088 +0x130, which 0x16C3 writes on request type 3; returns arg if unresolved. Has.. window."
}
```
