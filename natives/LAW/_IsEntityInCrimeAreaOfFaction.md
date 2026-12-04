---
ns: LAW
aliases: ["_IS_ENTITY_IN_FACTION_ZONE"]
confidence: rage.tools iter2-medium
---
## _IS_ENTITY_IN_CRIME_AREA_OF_FACTION

```c
// 0x5AF525F1D06C8F78
BOOL _IS_ENTITY_IN_CRIME_AREA_OF_FACTION(Entity p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C1B100",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Same as 0xDF23 but 142af09a0 matches the faction hash, then each child faction of it (+0x40/+0x48 list of the faction record); scripts pass Hash(\"law\")."
}
```
