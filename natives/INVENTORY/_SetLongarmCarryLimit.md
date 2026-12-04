---
ns: INVENTORY
confidence: rage.tools estimate low
---
## _SET_LONGARM_CARRY_LIMIT

```c
// 0x8534B36C6846E0EF
BOOL _SET_LONGARM_CARRY_LIMIT(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A90490",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: (inventoryId,n)->found: 141AAC8D0 clamps n to max +0x24C into +0x234, counts carried weapons of class 3 (+0x30==3) and removes/drops the excess (reason 0x8F86DE4F); reset twin 0xE099; class 3 = longarm is a guess"
}
```
