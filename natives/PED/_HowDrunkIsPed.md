---
ns: PED
aliases: ["_IMPAIRMENT_GET_PED_DRUNKNESS", "_GET_PED_DRUNKNESS"]
confidence: rage.tools iter1-high
---
## _HOW_DRUNK_IS_PED

```c
// 0xB965429790489BBD
float _HOW_DRUNK_IS_PED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BCF050",
 "calls": 56,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04BCF050->FUN_145e8f180 reads ped drunkness float (+0xd50 or max channel) from slot 0x2d (56 calls compare >0.4f). Exact RDR3 _GET_PED_DRUNKNESS (0x6FB76442469ABD68, NativeDB notes _H*/_I*); renamed _HOW_DRUNK_IS_PED to fit HAS_MOTION_TYPE..INSTANTLY_FILL. [RDR2 same native: _GET_PED_DRUNKNESS] [RDR2 same native: _GE"
}
```
