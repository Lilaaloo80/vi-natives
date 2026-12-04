---
ns: MISC
aliases: ["_GET_NUM_DATA_ENTRIES_IN_SET", "_GET_NUM_LOCATION_LINKED_IDS"]
confidence: rage.tools iter1-medium
---
## _GET_NUM_LOCATION_LINKS_TO

```c
// 0xE0746C9CC3C338A1
int _GET_NUM_LOCATION_LINKS_TO(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x045007A0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "144517580 twin of 0x9385 in location graph 0x149e25720 returning second link-array count (+16+4); shared.cs:1113862/1113884 bounds 0x65C6 (_TRY_GET_LOCATION_LINKED_AT_INDEX). Not GET_NAME_OF_ZONE; sorts after 0x9385, before GET_NUM_MODELS_IN_POPULATION_SET."
}
```
