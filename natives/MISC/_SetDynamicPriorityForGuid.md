---
ns: MISC
aliases: ["_SET_ELEMENT_INDEX_FOR_GUID", "_SET_DURABILITY"]
confidence: rage.tools estimate low
---
## _SET_DYNAMIC_PRIORITY_FOR_GUID

```c
// 0x2476D3254738006C
void _SET_DYNAMIC_PRIORITY_FOR_GUID(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8F300",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: setter twin of 0x88F0: guid key inserted/updated in map 0x14a922cf8/d00, int16 stored at +0x18; only these two natives touch the map. Value is a per-guid bias from level deltas -500..+1000; noun guessed. SetDrivingWaypoint..<x<SetEmergency.."
}
```
