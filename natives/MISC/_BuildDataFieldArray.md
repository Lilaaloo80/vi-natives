---
ns: MISC
aliases: ["_CAM_CREATE_DATA_BINDING", "_BUILD_TYPED_ARRAY_FROM_DATA"]
confidence: rage.tools estimate low
---
## _BUILD_DATA_FIELD_ARRAY

```c
// 0xE217F6D11336F48E
Any _BUILD_DATA_FIELD_ARRAY(Any* p0, Any p1, Any p2, Any p3, int p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Return value

## Research
```json
{
 "rva": "0x03CCDAA0",
 "calls": 12,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "LOW: array twin of MISC::_READ_DATA_FIELD (0x9ED8): same 143cdba00 type lookup + 14448ae30(handle,typeId) block, copies every element (stride +0xa) into a new array; headerdata passes typeof(T). Window ATTACH_CAM_TO_PED_BONE..CHAL_ADD_*."
}
```
