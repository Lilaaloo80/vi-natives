---
ns: MISC
aliases: ["_TRY_GET_RECORD_FOR_LOCATION", "_TRY_GET_RECORD_VALUE"]
confidence: rage.tools iter2-medium
---
## _TRY_GET_RESTRICTION_EXPIRY_TIME

```c
// 0x50C39669FE3B360B
BOOL _TRY_GET_RESTRICTION_EXPIRY_TIME(int p0, int p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04A96900",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Looks up key (location<<16|0x200|byte) in timer map 147bd6130, writes the stored time if not yet past, returns found. Getter of 0x2FD5's kind-2 entry; gamemodes sets/clears content-location flag 17 from it. Sorts after _TRY_GET_OBJECT_GUID."
}
```
