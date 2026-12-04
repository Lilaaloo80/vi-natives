---
ns: PERSCHAR
aliases: ["_OVERRIDE_PERSCHAR_SCHEDULE"]
confidence: rage.tools iter2-medium
---
## _OVERRIDE_PERSCHAR_AMBIENT_CONTROL

```c
// 0x89D1EBF498A64119
void _OVERRIDE_PERSCHAR_AMBIENT_CONTROL(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD2B40",
 "calls": 28,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Sets bit 0 of +0x1a4 on the perschar node and recursively on children (14198c500), resetting the ped's +0x1fc/+0x204; _ALLOW_PERSCHAR_AMBIENT_CONTROL clears the same bit. Called right after _FORCE_SPAWN_PERSCHAR/_CREATE_PERSISTENT_CHARACTER."
}
```
