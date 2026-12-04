---
ns: WEAPON
confidence: rage.tools iter1-high
---
## _REMOVE_WEAPON_OBJECT_COMPONENT

```c
// 0x097C22FBD51D88D4
BOOL _REMOVE_WEAPON_OBJECT_COMPONENT(Object p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A8D440",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x04A8D440(impl 0x4aa4f10) resolves Object->weapon comp (0x144f39fd0), looks up componentHash in sorted table 0x14a922f88 (0x142551150) and applies removal (0x143b16cb0), returning BOOL; singular sibling of 0x04A8D4A0 _COMPONENTS (not void REMOVE_WEAPON_COMPONENT_...)."
}
```
