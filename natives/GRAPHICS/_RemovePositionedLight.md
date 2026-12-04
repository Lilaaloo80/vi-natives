---
ns: GRAPHICS
aliases: ["REQUEST_PLAYER_INFO", "_REQUEST_INTERACTION_BLOCKER_RELEASE"]
confidence: rage.tools r1-medium
---
## _REMOVE_POSITIONED_LIGHT

```c
// 0xF29380B47E3A6801
int _REMOVE_POSITIONED_LIGHT(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04505770",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Marks light record of 0x14A02D000 free (+0x7F=1, dirty +0x81), returns count still in use; inverse of 0x1136 _ADD_POSITIONED_LIGHT. RemoveManaged broke RemovePlayerInteractionContext<x<RequestInteraction; RemovePositioned fits, twin noun."
}
```
