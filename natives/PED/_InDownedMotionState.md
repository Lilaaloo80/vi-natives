---
ns: PED
aliases: ["_INCAPACITATION_IS_PED_DOWN", "_IS_PED_KNOCKED_DOWN"]
confidence: rage.tools iter1-medium
---
## _IN_DOWNED_MOTION_STATE

```c
// 0xD9AFB32292EBFD3B
BOOL _IN_DOWNED_MOTION_STATE(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BCF0D0",
 "calls": 25,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04BCF0D0->FUN_144be8760 checks move comp 0x2c (+0x16c<0 or state +0x16f0==0xCB033DBF); 25 calls OR with IS_PED_RAGDOLL/_IS_PED_LYING_DOWN/IS_PED_FALLING_OVER. Not _HAS_PED_KNOCKED_ON_DOOR; renamed to fit (HAS_MOTION_TYPE..INSTANTLY_FILL) after _HOW_DRUNK_IS_PED."
}
```
