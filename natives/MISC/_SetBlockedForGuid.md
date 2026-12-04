---
ns: MISC
aliases: ["_SET_BLOCKED_BY_GUID"]
confidence: rage.tools estimate low
---
## _SET_BLOCKED_FOR_GUID

```c
// 0xC5C952003FAF24C7
void _SET_BLOCKED_FOR_GUID(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8E5C0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: if the guid has a content record (map 0x14a922c08) TRUE inserts it into set 0x14a922ce8, FALSE removes it; 0xE309 reads the set. gamemodes sets 1 in one task method, 0 in its pair. Noun guessed."
}
```
