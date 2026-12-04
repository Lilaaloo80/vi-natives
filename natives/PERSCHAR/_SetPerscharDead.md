---
ns: PERSCHAR
aliases: ["_SET_PERSCHAR_KEEP_ACTIVE", "_SET_PERSCHAR_DISMISSED"]
confidence: rage.tools iter2-medium
---
## _SET_PERSCHAR_DEAD

```c
// 0x98EC55ADF4C56654
void _SET_PERSCHAR_DEAD(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BDAD90",
 "calls": 22,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Perschar +0x158 state: sets +0x13 (dead) with escalating respawn timer (death count +0x18, now + table[count]h*3600), and +0x12 only if info flag +0x113 allows. _IS_PERSISTENT_CHARACTER_DEAD reads +0x12|+0x13. Coords < x < Model."
}
```
