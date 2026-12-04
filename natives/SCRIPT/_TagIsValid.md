---
ns: SCRIPT
confidence: rage.tools exe-ghidra-medium
---
## _TAG_IS_VALID

```c
// 0x562C7EF61621054C
BOOL _TAG_IS_VALID(Hash tag, int flags, BOOL p2);
```

## Parameters
* **tag**:
* **flags**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04467F80",
 "calls": 979,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(tag,flags,bool): 144471150 resolves the tag to an entity (142a05390) and checks it with 140437210(ent,flags) (shared with _IS_PED_ACTIVE), optionally 143ce1050; scripts call (tag,1024,0) before _TAG_GET_PED."
}
```
