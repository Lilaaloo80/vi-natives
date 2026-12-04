---
ns: POPULATION
aliases: ["_CANCEL_POPULATION_SUPPRESSION_TIMER"]
confidence: rage.tools estimate low
---
## _RESET_POPULATION_SUPPRESSION_TIMER

```c
// 0x39409F8B32EAC52D
void _RESET_POPULATION_SUPPRESSION_TIMER();
```

## Research
```json
{
 "rva": "0x044FCD40",
 "calls": 4,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: leaf, zeroes global 0x149E25660 (per-frame ms countdown scaling ambient spawning, beside the 0x149E2566C type bytes); called with 0x9629 after CLEAR_AREA/REMOVE_ALL_SHOCKING_EVENTS. Verb Reset to sort > _CHANGE_PED_SPECIAL_ABILITY_METER."
}
```
