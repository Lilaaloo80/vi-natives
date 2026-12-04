---
ns: MISC
aliases: ["_CLEAR_TYPE_FLAG_OF_LOCATION"]
confidence: rage.tools iter1-medium
---
## _CLEAR_TAG_BIT_OF_LOCATION_GROUP

```c
// 0xB2BE85D00ECEEAB4
void _CLEAR_TAG_BIT_OF_LOCATION_GROUP(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CCE5D0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03CCE5D0->143cea6d0 looks up 0x78B entry in location SwissTable 0x149e25080 (FUN_14060bf10) and clears bit n in bitset +0x68. Paired in gamemodes.cs if/else with setter twin 0x627AE424B521075B passing (0xD7AA9C01,14); not MISC::CLEAR_BIT. Sorts in window."
}
```
