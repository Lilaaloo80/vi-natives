---
ns: MISC
aliases: ["_CLAIM_COMPOUND"]
confidence: rage.tools iter1-medium
---
## _ADJUST_COMPOUND_SNAPSHOT_FLAGS

```c
// 0x1790CCB4DF2EC0CF
void _ADJUST_COMPOUND_SNAPSHOT_FLAGS(Hash p0, Hash p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C05280",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C05280->0x03c37750 stores (owner,flags) at +0x28/+0x2c of compound record (0x142afa5f0) on change and posts event type 2 (0x145cc9da0); shared.cs calls after _CREATE_SNAPSHOT_OF_COMPOUND. Not COPY_SCRIPT_STRUCT; fits ADD_VEG_MODIFIER_SPHERE..CREATE_GRAVITY_WELL."
}
```
