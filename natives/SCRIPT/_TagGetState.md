---
ns: SCRIPT
confidence: rage.tools iter2-medium
---
## _TAG_GET_STATE

```c
// 0x5F456E2725862BDD
int _TAG_GET_STATE(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04467920",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(tag, type) -> u16: 142a19040 only for type ped 0x34D90761 finds the tag in the current script scope and returns its state word; one caller passes Hash(\"ped\"). Getter of the _TAG_SET_*_PED_STATE family; order forbids _TAG_GET_PED_STATE"
}
```
