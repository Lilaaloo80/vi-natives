---
ns: MISC
aliases: ["_SET_INSTANCE_LOADING"]
confidence: rage.tools estimate low
---
## _SET_INSTANCE_INITIALIZED

```c
// 0x9EBFC4FFDE6EFF9F
void _SET_INSTANCE_INITIALIZED(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A8FED0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: instance pool 14a922ec8 record; if +0x52 is 0, finds its GUID in map 14a922c10 and calls each listener vfunc +0x10 with the data; gamemodes calls it once (flag 256) after _SET_INSTANCE_STATE(h,0) and callback event 4"
}
```
