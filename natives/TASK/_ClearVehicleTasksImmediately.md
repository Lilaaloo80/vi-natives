---
ns: TASK
aliases: ["_CLEAR_VEHICLE_TASKS"]
confidence: rage.tools exe-ghidra-medium
---
## _CLEAR_VEHICLE_TASKS_IMMEDIATELY

```c
// 0x7283AAD6EBE439B3
void _CLEAR_VEHICLE_TASKS_IMMEDIATELY(Vehicle p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044BD7D0",
 "calls": 665,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "vehicle intelligence: aborts every task (140637e40, shared with CLEAR_VEHICLE_TASKS/_SECONDARY), resets landing-gear/driving state and flags; 666 call sites, used right before engine off, explode or halt [RDR2 same native: _CLEAR_VEHICLE_TASKS] [RDR2 same native: _CLEAR_VEHICLE_TASKS] [RDR2 same native: _CLEAR_VEHICLE_"
}
```
