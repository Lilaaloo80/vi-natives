---
ns: NETWORK
confidence: rage.tools iter2-stub
---
## _GET_PHYSICAL_ENTITY_OWNER_PLAYER

```c
// 0x3DF2532E5ACD9A72
Player _GET_PHYSICAL_ENTITY_OWNER_PLAYER(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0BFE0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Stub: ignores its entity and writes 0xFF (no player). Only caller compares it with GET_PLAYER_INDEX as a vehicle ownership test; noun a guess. Sorts GetPhysicalEntityOfPinnedMapEntity..GetPinnedMapEntity."
}
```
