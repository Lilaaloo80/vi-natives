---
ns: LAW
aliases: ["_GET_LAST_KNOWN_ESCAPE_COORDS_FOR_PED", "_GET_LAW_ALERT_COORDS"]
confidence: rage.tools estimate low
---
## _GET_LAW_ALERT_VEHICLE

```c
// 0x1526D90058E77B0B
Vehicle _GET_LAW_ALERT_VEHICLE(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E86450",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "LOW: wanted record of (ped,faction) -> index +0x1c or fallback +0xac34 into pool 0x14abbe8c8 (the vehicle pool many VEHICLE natives use), returned as a 2-cell guid, not coords. Twin 0xF956 returns a ped handle. Fits _GET_KIT_TYPE.._GET_LAW_PED_."
}
```
