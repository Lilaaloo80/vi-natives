---
ns: LAW
aliases: ["_SET_WANTED_ACTION_STYLE", "_SET_WANTED_RESPONSE_STYLE"]
confidence: rage.tools r1-medium
---
## _SET_WANTED_AI_COMBAT_INFO

```c
// 0xC359E06DA2A87B62
void _SET_WANTED_AI_COMBAT_INFO(int incidentId, Hash style);
```

## Parameters
* **incidentId**:
* **style**:

## Research
```json
{
 "rva": "0x03E919B0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Validates the hash in the ped combat-info table 0x149e407a8/b0 that _SET_PED_COMBAT_INFO uses ('aggressive','LAW') and stores it at +0xb264 of a type-1 incident. RESPONSE_STYLE broke ActivePursuit<x<Alerted; AiCombatInfo fits."
}
```
