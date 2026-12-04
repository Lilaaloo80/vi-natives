---
ns: VEHICLE
aliases: ["RELEASE_SCRIPT_ASSET", "_RELEASE_BUNDLE"]
confidence: rage.tools estimate low
---
## _REGISTER_TRACKED_VEHICLE_TYPE

```c
// 0x11DFF31D77ECA3F6
void _REGISTER_TRACKED_VEHICLE_TYPE(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD5BE0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: if the id is in vehicle criteria table 0x1492e2848 and not already listed, appends it to active list 0x1492e1dc0. Vehicle twin of 0xA5E1, same shared.cs Method_4 (create/re-enable); undone by 0x9B1C."
}
```
