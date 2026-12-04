---
ns: GRAPHICS
aliases: ["_GET_RAW_LIGHT_PRESET", "_GET_PRESET_INDEX_OF_LIGHT"]
confidence: rage.tools iter2-medium
---
## _GET_PRESET_OF_MANAGED_LIGHT

```c
// 0x4433B5071F5FDAB2
int _GET_PRESET_OF_MANAGED_LIGHT(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04501640",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Leaf: byte +0x44 of managed light record index*0x90 in 0x14a02d000+0x28; gamemodes light editor feeds the result to _GET_MANAGED_LIGHT_PRESET_MAX_INTENSITY/_INTENSITY_CURVE; sorts after GET_PRESET_MODELS_* before GET_READY_STATE_*"
}
```
