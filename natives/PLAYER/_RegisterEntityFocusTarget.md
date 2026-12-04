---
ns: PLAYER
aliases: ["_REGISTER_ENTITY_HANDLE_FROM_STRUCT"]
confidence: rage.tools estimate low
---
## _REGISTER_ENTITY_FOCUS_TARGET

```c
// 0x11FC6C41BCF22916
int _REGISTER_ENTITY_FOCUS_TARGET(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04504990",
 "calls": 33,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: builds the kind-4 entity focus descriptor (FUN_145072400, shared with the interactive-focus registers) from struct f_0, ints f_10/f_14, flag f_18, adds it to registry 0x1478b1a68 and returns the id; target-practice props; 0xD5763288 removes it."
}
```
