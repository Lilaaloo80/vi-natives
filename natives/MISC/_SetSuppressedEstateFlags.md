---
ns: MISC
aliases: ["_SET_SUPPRESSED_FEATURE", "_SET_SWITCH_STREAMING_FLAGS"]
confidence: rage.tools estimate low
---
## _SET_SUPPRESSED_ESTATE_FLAGS

```c
// 0xC5445812B8BAA3E4
void _SET_SUPPRESSED_ESTATE_FLAGS(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04462A30",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: ORs/clears (flags&3) into global 147bd5a54, in the estate/area block beside table 147bd5a40 (_GET_ESTATE_*); only writers are this and session resets. Script sets (1,1) before a fixed-coord car sequence, (1,0) after. Noun guessed."
}
```
