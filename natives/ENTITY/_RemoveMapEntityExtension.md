---
ns: ENTITY
aliases: ["_REMOVE_MAP_ENTITY_DEBRIS", "_REMOVE_MAP_ENTITY_DECORATOR"]
confidence: rage.tools iter1-medium
---
## _REMOVE_MAP_ENTITY_EXTENSION

```c
// 0x4EEB383E9AF1CFD9
void _REMOVE_MAP_ENTITY_EXTENSION(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C11090",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03C11090->0x03C29A00: expands 64-bit hash in 0x149df7928 (shared with _RELEASE_IPL_HASH/_SET_TOWN_PROP_GROUP_ACTIVE), looks up entities in 0x14a024230 and unlinks extension 0x14999b2ec via 0x145248740; syntheticslab cleanup. Not REMOVE_DOOR_FROM_SYSTEM."
}
```
