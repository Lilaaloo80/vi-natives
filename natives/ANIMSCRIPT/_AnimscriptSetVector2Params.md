---
ns: ANIMSCRIPT
aliases: ["_SET_ENTITY_PARAM_BANK_SCALARS"]
confidence: rage.tools estimate low
---
## _ANIMSCRIPT_SET_VECTOR2_PARAMS

```c
// 0xC42E612F78EF8E8D
void _ANIMSCRIPT_SET_VECTOR2_PARAMS(Any* p0, Any* p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03182A60",
 "calls": 9,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: walks a (ptr,count) script array of 0x20-byte {vec2, index byte +0x10, flag byte +0x11} and writes each vec2 into the anim-script param bank (144dab1a0, count 1). Twin of 0x25AB (full vector). Unsorted block, no window."
}
```
