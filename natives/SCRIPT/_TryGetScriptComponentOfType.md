---
ns: SCRIPT
aliases: ["_TRY_REGISTER_SCRIPT_DATA_ENTITY"]
confidence: rage.tools iter2-medium
---
## _TRY_GET_SCRIPT_COMPONENT_OF_TYPE

```c
// 0xECBFED88A18A9D7F
BOOL _TRY_GET_SCRIPT_COMPONENT_OF_TYPE(Any p0, Any p1, int p2, Any p3, Any p4, int p5, Any* p6);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:

## Return value

## Research
```json
{
 "rva": "0x03CD9870",
 "calls": 62,
 "arg_cells": 7,
 "return_cells": 1,
 "evidence": "143cdb8a0 validates the pooled handle (143cdb9f0), checks typeof(T)'s component bit in the handle's mask (1444b5900), then copies element [index] like 0x9ED8; false when absent. headerdata bails on false. Sorts after _TRY_GET_MAPPED_GUID."
}
```
