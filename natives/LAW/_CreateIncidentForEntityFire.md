---
ns: LAW
aliases: ["_FORCE_LAW_ON_LOCAL_PLAYER_IMMEDIATELY", "_CREATE_INCIDENT_WITH_ENTITY"]
confidence: rage.tools iter1-high
---
## _CREATE_INCIDENT_FOR_ENTITY_FIRE

```c
// 0x3C94A39B6A9AEF07
int _CREATE_INCIDENT_FOR_ENTITY_FIRE(Entity p0, int p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E83770",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "0x03E83770->0x143eb81f0 resolves Entity, finds its active fire record in pool 0x14ab83ed0 (SharedBy3_IsEntityOnFire), creates incident via 0x141c39210 returning id or -1; 4/1 cells (not GTA5 8-arg BOOL CREATE_INCIDENT_WITH_ENTITY); sorts before _CREATE_INCIDENT_WITH_PED [RDR2 same native: _FORCE_LAW_ON_LOCAL_PLAYER_IMM"
}
```
