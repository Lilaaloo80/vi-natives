---
ns: MISC
aliases: ["_GET_ELEMENT_INDEX_FROM_GUID", "_GET_ELEMENT_COUNT_FROM_GUID"]
confidence: rage.tools estimate low
---
## _GET_DYNAMIC_PRIORITY_FOR_GUID

```c
// 0x88F0FDBEF5048BA8
int _GET_DYNAMIC_PRIORITY_FOR_GUID(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A82EE0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: guid key -> map 0x14a922cf8/d00, returns the int16 at +0x18 (0 absent). gamemodes adds/removes a level delta (-500,-250,+250,+500,+1000) to it via setter 0x2476. Twin noun shared; window GetDriverOfVehicle<x<GetEntityAttached.."
}
```
