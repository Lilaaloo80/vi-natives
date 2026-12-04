---
ns: OBJECT
aliases: ["_DAMAGE_OBJECT_FRAGMENT_CHILD"]
confidence: rage.tools iter1-high
---
## _DAMAGE_OBJECT_FRAGMENT_BY_INDEX

```c
// 0x406466F555530CC3
void _DAMAGE_OBJECT_FRAGMENT_BY_INDEX(Object p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04C12D80",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04C12D80->0x144c20410 checks index<fragType child count (+0x36), reads group f16 strength and breaks it via 0x142690870; 2 args (Object,int = 3/0 cells, no damage float) matches RDR3 _DAMAGE_OBJECT_FRAGMENT_BY_INDEX, NOT 3-arg GTA5 DAMAGE_OBJECT_FRAGMENT_CHILD."
}
```
