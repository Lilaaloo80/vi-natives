---
ns: OBJECT
aliases: ["_RESET_CARRIABLE_STATE_OF_ENTITIES"]
confidence: rage.tools iter2-medium
---
## _RESET_CARRIABLE_PROPS_VISIBILITY

```c
// 0x7B825B109C4BF96D
void _RESET_CARRIABLE_PROPS_VISIBILITY(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C11C90",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Object array: per object via attach parent clears task flag +0x53 bit 0x40 and calls 141d0b690(comp,2) like _RESET_ALL_PED_PROPS_VISIBILITY; reset twin of _REQUEST_PROPS_VISIBILITY (7564); called before DETACH_CARRIABLE_ENTITY. Noun inferred."
}
```
