---
ns: PED
aliases: ["_SET_SQUAD_FORMATION_ACTIVE", "_SET_GROUP_FORMATION_AUTO_ASSIGN_ENABLED"]
confidence: rage.tools iter1-medium
---
## _SET_SHOULD_GROUP_FORMATION_AUTO_ASSIGN

```c
// 0xD4CD8999683B8ADE
void _SET_SHOULD_GROUP_FORMATION_AUTO_ASSIGN(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BDB770",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04BDB770->0x04BDF4A0 resolves group formation (+0x1250, shared with _SET_FORMATION_MODE/SET_GROUP_FORMATION) and calls vfunc +0x100(bool); called before SET_GROUP_FORMATION in nieauthored/story000; renamed to fit SetSenses..SetStamina in SetScenario..Spawnpoints."
}
```
