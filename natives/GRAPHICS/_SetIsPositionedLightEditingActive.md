---
ns: GRAPHICS
aliases: ["_SET_IS_PHOTO_LIGHTING_ENABLED", "_SET_CUSTOM_LIGHTS_ENABLED"]
confidence: rage.tools estimate low
---
## _SET_IS_POSITIONED_LIGHT_EDITING_ACTIVE

```c
// 0x6FA839AEDCE7E1F0
void _SET_IS_POSITIONED_LIGHT_EDITING_ACTIVE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04506540",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: writes byte +0x58 of light manager 0x14a02d000 (records from _ADD_POSITIONED_LIGHT); gamemodes photo UI sets it true when the selected tab type is 4 or in edit state 2, 0 at cleanup. Sorts SetIsActionMode..<x<SetIsSwitchPartnerActive."
}
```
