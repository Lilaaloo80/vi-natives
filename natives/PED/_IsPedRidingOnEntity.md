---
ns: PED
aliases: ["_IS_PED_RESTRAINED"]
confidence: rage.tools estimate low
---
## _IS_PED_RIDING_ON_ENTITY

```c
// 0x10D1FB2EFD7EC52E
BOOL _IS_PED_RIDING_ON_ENTITY(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BD1730",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: true when the ped has a ground/attach physical (helper shared with IS_PED_STOPPED, +0x234/+0xb30); with the bool, a type-2 physical also needs the ped inside its bounding box. Window IS_PED_RESPONDING_TO_THREAT..IS_PED_RUNNING_*."
}
```
