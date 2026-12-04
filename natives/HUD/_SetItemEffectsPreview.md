---
ns: HUD
aliases: ["_SET_ISOLATED_BLIP_STYLE", "_SET_HUD_FOCUS_ELEMENT"]
confidence: rage.tools iter2-medium
---
## _SET_ITEM_EFFECTS_PREVIEW

```c
// 0x63FDF019F2DF4564
void _SET_ITEM_EFFECTS_PREVIEW(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C3510",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Resets the HUD effect state 149e24e00, looks the item up (+0xc80) and maps each effect id type to HUD flags/floats (+0x54..+0x5b, +0x104..+0x109, +0x16c..+0x171). shared.cs uses it when the list holds one item. 'Preview' inferred."
}
```
