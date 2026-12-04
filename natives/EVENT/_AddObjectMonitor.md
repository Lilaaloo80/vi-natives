---
ns: EVENT
aliases: ["_ADD_OWNED_ENTITY", "_ADD_OWNED_ENTITY_RESOURCE"]
confidence: rage.tools iter1-medium
---
## _ADD_OBJECT_MONITOR

```c
// 0xF9190E61D22BD052
Entity _ADD_OBJECT_MONITOR(Object p0, BOOL p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03C04AD0",
 "calls": 69,
 "arg_cells": 4,
 "return_cells": 2,
 "evidence": "0x03C04AD0(impl 0x03c387e0) builds script resource 0x36 (Object,b1,b2)->2-cell handle for damage monitor 0x147bc4f40 (checked by 0x03C05F40, removed by 0x03C112D0; called on objects in story000/targetpracticerednecks). 0x03C049B0 is C++ bump; true win ..ADD_OWNED_EXPLOSION."
}
```
