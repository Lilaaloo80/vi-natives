---
ns: PED
aliases: ["_GET_CARRIER_AS_PED"]
confidence: rage.tools r1-medium
---
## _GET_CHARACTER_CARRYING_PED

```c
// 0x21FFB32BF647C197
Ped _GET_CHARACTER_CARRYING_PED(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BCA850",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "Hash-identical to RDR2 community _GET_CARRIER_AS_PED: entity's carriable -> carrier ped. Twin 0x3720 (RDR2 _GET_CARRIER_AS_HUMAN) became _GET_CHARACTER_CARRYING_ENTITY for order; shared noun fits CHARACTER_CARRYING_ENTITY<x<GET_CLOSEST_PED. [RDR2 same native: _GET_CARRIER_AS_PED] [RDR2 same native: _GET_CARRIER_AS_PED]"
}
```
