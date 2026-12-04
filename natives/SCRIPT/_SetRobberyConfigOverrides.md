---
ns: SCRIPT
aliases: ["_SET_ROBBERY_OVERRIDES"]
confidence: rage.tools estimate low
---
## _SET_ROBBERY_CONFIG_OVERRIDES

```c
// 0xA7FDE5C56C8ECF4A
void _SET_ROBBERY_CONFIG_OVERRIDES(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0446A310",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: site in robbery table 14ab76980; allocates override block +0x228 (0x28 bytes, all -1.0 = default) and stores non-zero floats from struct +8/+0xc; airport heist passes {f_C=0.1}. Between _SET_PED_ROBBERY_ITEM_TASK and _SET_ROBBERY_FLAGS"
}
```
