---
ns: ENTITY
aliases: ["_GET_IS_PED_CARRY_TASK_ACTIVE"]
confidence: rage.tools estimate low
---
## _GET_IS_CARRYING_SOMETHING

```c
// 0xC422CF44DBFC497F
BOOL _GET_IS_CARRYING_SOMETHING(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0B1F0",
 "calls": 199,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: same carry component as 0xDBA0, returns (flags +0x130 & 0xA) != 0; scripts bail out when false before reading carried props. Sorts between 0xDBA0 and 0x386E in GET_IS_ANIMAL..GET_IS_PREDATOR."
}
```
