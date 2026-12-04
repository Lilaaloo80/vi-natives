---
ns: MISC
aliases: ["_GET_LOCATION_COORDS"]
confidence: rage.tools estimate low
---
## _GET_LINKED_KEYS

```c
// 0x3B9F6C4A576A5640
Entity _GET_LINKED_KEYS(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD23C0",
 "calls": 11,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: same lookup as 0x004F on index +0x90 of singleton 0x1492dfb80; returns span {ptr,count,stride 4} of u32 hashes; native.cs takes element 0 when count>0. Same native.cs wrapper family as 0x1709/0xB33E. Sorts before _GET_LOCATION_BLIP_COORDS."
}
```
