---
ns: MISC
aliases: ["_REGISTER_TERRITORY_IN_GROUP", "_REGISTER_SCRIPT_COMPOUND_FACTION"]
confidence: rage.tools iter2-medium
---
## _REGISTER_SCRIPT_COMPOUND_FOR_FACTION

```c
// 0x8637ED34701B9A10
void _REGISTER_SCRIPT_COMPOUND_FOR_FACTION(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C10710",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Gets/creates the faction record in table 0x147bd1c88/90 (142afa610) and appends the compound id unless present; script passes faction ('criminal' for type 2) and the compound read by _GET_METADATA_OF_COMPOUND. Between _REGISTER_SCRIPT_AREA and _ENTITY_"
}
```
