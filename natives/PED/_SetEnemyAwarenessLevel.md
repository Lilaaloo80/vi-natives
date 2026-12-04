---
ns: PED
aliases: ["SET_ENTITY_THREAT_TIER"]
confidence: rage.tools estimate low
---
## _SET_ENEMY_AWARENESS_LEVEL

```c
// 0x9BA014F6206A6627
void _SET_ENEMY_AWARENESS_LEVEL(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD6C70",
 "calls": 23,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: writes int +0x170 of perception comp 0x40, next to +0x16C (_SET_ENEMY_ALERT_LEVEL); swat scripts set 4/6 on combat peds, 0 to reset; renamed from EXERTION, which broke executable order (must sort EnemyAlert..EntityVulnerable)"
}
```
