---
ns: MISC
aliases: ["_GET_ALL_TERRITORIES_IN_GROUP"]
confidence: rage.tools iter2-medium
---
## _GET_ALL_FACTION_TERRITORIES

```c
// 0x01A9E2B2E1441547
Any _GET_ALL_FACTION_TERRITORIES(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C08B70",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "Faction record (lookup 142ace170, as _SET_EVENT_FACTION_*): array view ptr +0x18, count +0x14. Keys finalchapter/san4san/lapolillanegra; scripts pass each element to _GET_TOTAL_OF_COMPOUND_STAT. _GET_ALL_ENTITIES_WITH_TAG < x < _GET_ALL_TERRITORY_DATA."
}
```
