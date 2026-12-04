---
ns: PERSCHAR
aliases: ["_IS_PERSISTENT_CHARACTER_SPAWNED"]
confidence: rage.tools r1-high
---
## _IS_PERSISTENT_CHARACTER_PERMANENTLY_DEAD

```c
// 0x39740738427EBD93
BOOL _IS_PERSISTENT_CHARACTER_PERMANENTLY_DEAD(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD1F30",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "By-handle twin of 0x16DF: perschar -> info +0x50 -> +0x158 byte +0x12, the permanent-death flag 0xA21A sets (DEAD 0x59F8 reads +0x12|+0x13). 2 arg cells -> PersChar. Sorts after the _BY_HASH form, before _IS_PERSISTENT_CHARACTER_VALID."
}
```
