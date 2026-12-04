---
ns: SCRIPT
aliases: ["HAS_COLLISION_FOR_MODEL_LOADED", "_HAS_ENTRY_FOR_PED", "_HAS_MEMBERSHIP_FOR_PED"]
confidence: rage.tools estimate low
---
## _HAS_FORCED_EVENT_PED

```c
// 0xAF22F749C8DEC91C
BOOL _HAS_FORCED_EVENT_PED(Hash p0, Ped p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04469580",
 "calls": 18,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: resolves the ped and asks each filter in the hash's list in map 14ab76cf8 (vfunc +0x18) whether it matches; the list 0xE57D adds to and 0x6768 removes from. Scripts test PLAYER_PED_ID beside _GET_FIXTURE_ROBBERY_INFO. Window HAS_CLIP_SET..HAS_MODEL."
}
```
