---
ns: SCRIPT
aliases: ["HAS_INTERIOR_LOADED_FOR_ENTITY"]
confidence: rage.tools estimate low
---
## _HAS_LOCKS_FOR_GUID

```c
// 0xDE48D6CE4243AB4E
BOOL _HAS_LOCKS_FOR_GUID(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A880B0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: GUID content-map record: true when int +0x64 is nonzero or any entry of list +0x78 (count +0x74) has byte +4 set; +0x64 is what _IS_ENABLED_FOR_GUID tests, so roughly its complement. Window HAS_INSTANT_FILL..HAS_PED_GOT_WEAPON."
}
```
