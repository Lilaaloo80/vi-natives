---
ns: PLAYER
aliases: ["REFRESH_PLAYER_STATE", "_REGISTER_ENTITY_OBSERVER"]
confidence: rage.tools r1-stub
---
## _REGISTER_GENERIC_MODEL_ACTIVE

```c
// 0xCE0D593AE3BF0383
void _REGISTER_GENERIC_MODEL_ACTIVE(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04504B30",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Stub (lock only). story000 calls it when a model's refcount in Dictionary<model,int> goes 0->1; the 1->0 path calls 0x5FA7 _UNMARK_ACTIVE_MODEL, so ITEM->MODEL shares that noun. Fits RegisterGenericInteractiveFocus<x<RegisterGenericTarget."
}
```
