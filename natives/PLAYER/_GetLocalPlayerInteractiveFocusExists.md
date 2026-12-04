---
ns: PLAYER
aliases: ["_GET_LOCAL_PLAYER_IS_HANDLE_VALID"]
confidence: rage.tools iter2-medium
---
## _GET_LOCAL_PLAYER_INTERACTIVE_FOCUS_EXISTS

```c
// 0xC1E644041A135A95
BOOL _GET_LOCAL_PLAYER_INTERACTIVE_FOCUS_EXISTS(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044FFDE0",
 "calls": 165,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "True when the id is live in one of the two interactive-focus pools 0x149e24f58/60 that _REGISTER_ENTITY/GENERIC_INTERACTIVE_FOCUS fill; scripts guard the 0x0F47A25C release with it (224x). Sorts GetLocalPlayerInteractionTypeInMask<x<GetLocalPlayerLight."
}
```
