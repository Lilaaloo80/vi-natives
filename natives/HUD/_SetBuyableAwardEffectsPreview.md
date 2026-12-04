---
ns: HUD
aliases: ["_SET_BLIP_STYLE_TAG", "_SET_CATALOG_ITEM_HASH"]
confidence: rage.tools iter2-medium
---
## _SET_BUYABLE_AWARD_EFFECTS_PREVIEW

```c
// 0xD06D42772CD2D365
void _SET_BUYABLE_AWARD_EFFECTS_PREVIEW(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C2AC0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Resets the HUD effect state, finds the buyable award (lookup shared with IS_BUYABLE_AWARD_VALID) and applies 142391650: its effect id list (+8/+0x10) into the same HUD flags. Mode 2 of the shared.cs item/bundle/award switch."
}
```
