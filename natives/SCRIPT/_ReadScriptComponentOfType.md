---
ns: SCRIPT
aliases: ["_READ_DATA_FIELD"]
confidence: rage.tools iter2-medium
---
## _READ_SCRIPT_COMPONENT_OF_TYPE

```c
// 0x9ED8C3C3883D9C74
void _READ_SCRIPT_COMPONENT_OF_TYPE(Any p0, Any p1, int p2, Any p3, Any p4, int p5, Any* p6);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:

## Research
```json
{
 "rva": "0x03CD5650",
 "calls": 52,
 "arg_cells": 7,
 "return_cells": 0,
 "evidence": "143cdba50 resolves the component descriptor of typeof(T) (143cdba00), gets that component's storage for the handle (14448ae30) and memcpy's element [index] into out; no presence check. Unchecked twin of _TRY_GET_SCRIPT_COMPONENT_OF_TYPE; headerdata."
}
```
