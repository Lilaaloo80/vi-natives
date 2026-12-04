---
ns: LAW
aliases: ["_RESET_ENTITY_LAW_RECORDS_FOR_FACTION"]
confidence: rage.tools iter2-medium
---
## _RESET_ENTITY_LAW_RECORD_TIMERS_FOR_FACTION

```c
// 0x26641DC33E7A3E2C
void _RESET_ENTITY_LAW_RECORD_TIMERS_FOR_FACTION(Entity p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C1B3A0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Non-type-3 entity, law-record map under lock 1492c73e8: 142af0c70 -> 142aef2b0 stamps each record of the faction (and of its child factions, table +0x40/+0x48) at +0xec with the current base-year time. One call passes law."
}
```
