---
ns: MISC
aliases: ["_GET_FACTION_HOSTILITY_LEVEL", "_GET_FACTION_HOSTILITY_AREA"]
confidence: rage.tools estimate low
---
## _GET_ESCALATION_AREA

```c
// 0x29D25E8CEB64B77F
Hash _GET_ESCALATION_AREA(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0AB80",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: faction record dword +0xC, written by 0xAD44 _SET_ESCALATION_AREA, zeroed by _CLEAR_RETALIATION_FOR_FACTION; scripts switch on place hashes. Getter noun aligned with the renamed setter trio; fits _GET_ENTITY_WORLD_POSITION_OF_DIMENSIONS < x."
}
```
