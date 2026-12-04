---
ns: MISC
aliases: ["_SET_TERRITORY_ACTIVE"]
confidence: rage.tools r1-medium
---
## _SET_TASKS_OF_COMPOUND_ACTIVE

```c
// 0x8B744E64C8395EDC
void _SET_TASKS_OF_COMPOUND_ACTIVE(Hash compound, BOOL toggle);
```

## Parameters
* **compound**:
* **toggle**:

## Research
```json
{
 "rva": "0x03C16490",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Stores BOOL in compound byte +0x90 when changed and posts a compound event; getter _ARE_TASKS_OF_COMPOUND_ACTIVE reads +0x90. TERRITORY noun changed to the getter's; sorts TaskOfCompoundCompleted<X<ThermalVision."
}
```
