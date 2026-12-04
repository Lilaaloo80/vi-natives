---
ns: LAW
aliases: ["_SET_WANTED_ACTIVE_FLAG", "_SET_WANTED_SUPPRESSION_BLOCKED"]
confidence: rage.tools estimate low
---
## _SET_WANTED_ALERT_SUPPRESSION_BLOCKED

```c
// 0xC2F0F59F0FE34DE2
void _SET_WANTED_ALERT_SUPPRESSION_BLOCKED(int incidentId, BOOL toggle);
```

## Parameters
* **incidentId**:
* **toggle**:

## Research
```json
{
 "rva": "0x03E91A00",
 "calls": 10,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: sets bit 32 of +0xb240; enabling it below response level 3 clears bit 21 via 14595d420, which refuses to set bit 21 while bit 32 holds. SUPPRESSION broke AiCombatInfo<x<Alerted; ALERT_ keeps the adjudicated noun in order."
}
```
