---
ns: GRAPHICS
aliases: ["_GET_MOVABLE_LIGHT_INTENSITY"]
confidence: rage.tools iter2-medium
---
## _GET_MANAGED_LIGHT_FALLOFF

```c
// 0x67EC1C807B7699DB
float _GET_MANAGED_LIGHT_FALLOFF(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x045001A0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Reads light record (mgr+0x28, stride 0x90) float +0x4C, the field _SET_LIGHT_FALLOFF writes; gamemodes shows value/50*100. Between _GET_MANAGED_LIGHT_COUNT and _POSITION."
}
```
