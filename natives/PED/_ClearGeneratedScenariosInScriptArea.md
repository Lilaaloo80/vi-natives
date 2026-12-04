---
ns: PED
aliases: ["_CLEAR_FROM_SCRIPT_AREA_CONTINUOUSLY", "_CLEAR_GENERATED_POPULATION_TYPES_IN_SCRIPT_AREA"]
confidence: rage.tools iter2-medium
---
## _CLEAR_GENERATED_SCENARIOS_IN_SCRIPT_AREA

```c
// 0x307E2A711E175731
void _CLEAR_GENERATED_SCENARIOS_IN_SCRIPT_AREA(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0445C9E0",
 "calls": 169,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Area ext 0x98 holds flags&0x3ff (the 10-bit blocking mask _CLEAR_GENERATED_SCENARIOS_IN_VOLUME uses); 0 removes it; area refreshed. Script-area twin of that volume native and sorts just before it. Scripts pass 71 beside vehicle-generator disabling"
}
```
