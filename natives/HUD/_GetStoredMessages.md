---
ns: HUD
confidence: rage.tools iter2-medium
---
## _GET_STORED_MESSAGES

```c
// 0x6F0BCBDE39C5E783
Any _GET_STORED_MESSAGES(int p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x044BF670",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Walks the same 100-entry ring (+0xd0, head +0x714, count +0x718) and returns a script array of string objects, filtered by type (or 5) when type != 0; gamemodes calls it after _GET_STORED_MESSAGE_COUNT."
}
```
