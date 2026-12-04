---
ns: PED
aliases: ["DISABLE_CINEMATIC_SLOW_MO_THIS_UPDATE", "_DOES_AI_PED_FLAG_SET"]
confidence: rage.tools iter2-medium
---
## _DID_PED_INITIATE_COMBAT

```c
// 0xDF8B1477D845EC92
BOOL _DID_PED_INITIATE_COMBAT(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD01D0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Returns byte +0x1a24 of ped combat comp (slot 0xf). story000: when ped and player fight each other, true -> state 2 like 'player damaged by ped' (ped aggressor). Window DETACH_CAM..DOES_CAM_EXIST; breaks only label _DISABLE_CAM_ATTACHMENT."
}
```
