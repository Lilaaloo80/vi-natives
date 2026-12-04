---
ns: PED
aliases: ["_IS_PED_VEHICLE_ENTRY_BLOCKED"]
confidence: rage.tools estimate low
---
## _IS_PED_USING_HAND_ITEM

```c
// 0x2F6EB4591092CCC0
BOOL _IS_PED_USING_HAND_ITEM(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF64F0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: false unless a hand slot (0/1) holds weapon class 4; true when not in a transport, else tests weapon state, move network 0x407CE5EF and motion flags set2 bits 1/0x14. gamemodes skips vehicle handling for the player when true."
}
```
