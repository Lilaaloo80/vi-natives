---
ns: HUD
aliases: ["_SET_BLIP_SUPPRESSION_AREA"]
confidence: rage.tools estimate low
---
## _SET_COMPASS_OBJECTIVE_AREA

```c
// 0x100DBD1AE690A29E
void _SET_COMPASS_OBJECTIVE_AREA(Vector3 p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C2B10",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: writes centre (+0x40) and radius (+0x50) of UI state manager 1474f8b28 and notifies its listener; shared calls it with the wanted search radius just before 0xF2E4(\"escaping\",1). Noun kept from prior label; window _SET_CATALOG.._SET_COVER"
}
```
