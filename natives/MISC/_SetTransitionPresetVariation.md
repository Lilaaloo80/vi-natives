---
ns: MISC
aliases: ["_SET_TRANSITION_PRESET_STAGE"]
confidence: rage.tools estimate low
---
## _SET_TRANSITION_PRESET_VARIATION

```c
// 0xAD8AF72A3A7F5A90
void _SET_TRANSITION_PRESET_VARIATION(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E91770",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: current script's environment preset entry: if the hash is in its data's variation map (+0x28) or equals the default (+4), stores it at entry+0x10 (what 0x7F5A returns). Scripts restore a saved id with it. Window SetTimeScale < x < SetUse.."
}
```
