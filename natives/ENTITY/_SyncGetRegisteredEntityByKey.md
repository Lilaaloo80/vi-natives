---
ns: ENTITY
aliases: ["_SYNC_GET_RECORD"]
confidence: rage.tools iter2-medium
---
## _SYNC_GET_REGISTERED_ENTITY_BY_KEY

```c
// 0x6831EE4F62630BBA
BOOL _SYNC_GET_REGISTERED_ENTITY_BY_KEY(Any* p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044657A0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Looks the 8-byte request key up in registry 147bd7930 (14101c480, as _SYNC_GET_REGISTERED_ENTITY_FROM_GUID) and writes the entity ref; returns found. shared.cs feeds it the key from _LOAD_GUID_ASSET(_WITH_KEY). Sorts before FROM_GUID."
}
```
