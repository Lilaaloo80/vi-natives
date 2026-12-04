---
ns: MISC
aliases: ["_ARE_COMPOUND_ACTIVITIES_ENABLED"]
confidence: rage.tools estimate low
---
## _ARE_TASKS_OF_COMPOUND_ACTIVE

```c
// 0x1AD580815ED69C46
BOOL _ARE_TASKS_OF_COMPOUND_ACTIVE(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C059E0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: returns byte +0x90 of the compound record, the byte _SET_TERRITORY_ACTIVE writes (its getter); scripts skip compound task setup when false. Window forbids IS_*; sorts after _ARE_ALL_TASKS_OF_COMPOUND_CONFIRMED."
}
```
