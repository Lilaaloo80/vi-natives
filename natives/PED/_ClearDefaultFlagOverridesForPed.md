---
ns: PED
aliases: ["_CLEAR_ALL_PED_GLOBAL_FLAGS"]
confidence: rage.tools iter1-medium
---
## _CLEAR_DEFAULT_FLAG_OVERRIDES_FOR_PED

```c
// 0x0CB02CC860BE597F
void _CLEAR_DEFAULT_FLAG_OVERRIDES_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BC7930",
 "calls": 10,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04BC7930->144beebb0 zeroes qword +0x2f8 (+0x2f8/+0x2fc override masks reverting to static default table) on ped comp 0x20 (144eda820, sibling of setter 0X1E9DC3DD4AF70C88 & getter 0XA037B6BDB9712179); called among SET_PED_CONFIG_FLAG resets. Fits CLEAR_AREA_*..CLEAR_FACIAL_*."
}
```
