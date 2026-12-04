---
ns: PERSCHAR
aliases: ["_IS_PERSISTENT_CHARACTER_IN_ACTIVITY", "_IS_PERSISTENT_CHARACTER_LOADED"]
confidence: rage.tools estimate low
---
## _IS_PERSISTENT_CHARACTER_ENTITY_READY

```c
// 0xCD0642905E055F22
BOOL _IS_PERSISTENT_CHARACTER_ENTITY_READY(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD1E70",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: perschar by hash -> spawned record +0x180 -> ped +0x38: true when ped +0xc0 != 0 and byte +0xcc set; gamemodes skips its outfit/kit work when true. Kept between _IS_PERSISTENT_CHARACTER_DEAD and the +0x12 reader 0x16DF."
}
```
