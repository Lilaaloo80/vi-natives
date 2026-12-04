---
ns: STREAMING
aliases: ["_IS_MODEL_AN_OBJECT"]
confidence: rage.tools iter1-high
---
## _IS_THIS_MODEL_AN_OBJECT

```c
// 0xF3059961D8B11E46
BOOL _IS_THIS_MODEL_AN_OBJECT(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044605A0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x044605A0->0x04482590 checks model hash in table 0x1476d5d20 or CBaseModelInfo +0x52 bit 1 (1/1); wrapped in native.cs:9636 after IS_MODEL_A_PED/VEHICLE. Renamed from RDR3 _IS_MODEL_AN_OBJECT to match C++ IsThisModel* order in IS_SWITCH_TO_MULTI..IS_THREAD_EXIT_REQUESTED. [RDR2 same native: _IS_MODEL_AN_OBJECT] [RDR2 "
}
```
