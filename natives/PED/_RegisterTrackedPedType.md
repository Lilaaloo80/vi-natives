---
ns: PED
aliases: ["RELEASE_MISSION_ASSET", "_RELEASE_ASSET_GROUP"]
confidence: rage.tools estimate low
---
## _REGISTER_TRACKED_PED_TYPE

```c
// 0xA5E119F695244DFB
void _REGISTER_TRACKED_PED_TYPE(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD5B90",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: if the id is in ped criteria table 0x1492e2808 and not already active, appends it to active list 0x1492e1db0 and scans existing peds (143b2a900). shared.cs calls it on creating and re-enabling the ped tracker; undone by 0xC846."
}
```
