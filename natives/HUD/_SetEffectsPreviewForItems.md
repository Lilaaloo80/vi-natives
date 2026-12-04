---
ns: HUD
aliases: ["_SET_ENABLED_BLIP_STYLES", "_SET_ENTITLED_ITEM_HASHES"]
confidence: rage.tools iter2-medium
---
## _SET_EFFECTS_PREVIEW_FOR_ITEMS

```c
// 0x85DB40816CF87C8E
void _SET_EFFECTS_PREVIEW_FOR_ITEMS(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C2F00",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Array form of _SET_ITEM_EFFECTS_PREVIEW: resets the HUD effect state, clears +0x37c and applies the item-effect callback 142391290 to each hash of a HashString[]; mode 0 with >1 item. Sorts _SET_DRIVE_TASK_TARGET_COORD < x < _SET_ENTITY_*."
}
```
