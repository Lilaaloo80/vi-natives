---
ns: VEHICLE
aliases: ["_GET_WHEELS_TOUCHING_GROUND"]
confidence: rage.tools estimate low
---
## _GET_WHEELS_SHIELDED

```c
// 0x5B532239C068DB3A
BOOL _GET_WHEELS_SHIELDED(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A87D20",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: reads bit 4 of +0x224 (comp 144db7a10), the bit _SHIELD_VEHICLE_PARTS sets with SET_VEHICLE_STRONG/proofs; impact code adds reaction 3 for damage>200 when false. Getter forced into GetWe..GetWi; old TOUCHING_GROUND contradicted a script flag."
}
```
