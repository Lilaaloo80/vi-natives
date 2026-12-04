---
ns: WEAPON
confidence: rage.tools estimate low
---
## _IS_WEAPON_SUBLETHAL

```c
// 0xC76FC0DF746C020C
BOOL _IS_WEAPON_SUBLETHAL(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A8B910",
 "calls": 38,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: returns weapon info data +0x362 bit 0x20, the bit _IS_WEAPON_NON_THROWN and 0xFE84 exclude; scripts give it the lowest threat class (1) and a loadout slot of its own. Between 0x265C and _IS_WEAPON_TASER; noun a guess."
}
```
