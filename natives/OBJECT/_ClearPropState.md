---
ns: OBJECT
aliases: ["_CLEAR_DYNAMIC_ENTITY_STATE", "_CLEAR_PINNED_MAP_ENTITY_STATE"]
confidence: rage.tools estimate low
---
## _CLEAR_PROP_STATE

```c
// 0x765B9BD2CFF1E0E3
void _CLEAR_PROP_STATE(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04C127F0",
 "calls": 132,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: prop-state comp (slot 14abbf41b, as 0x3C83/0x78CF): if busy +0x100 defers via +0x101, else releases the +0x280 asset from map 1492ab2e8; scripts call it before 0x3C83 and 0x78CF on props, vehicles, pinned map entities."
}
```
