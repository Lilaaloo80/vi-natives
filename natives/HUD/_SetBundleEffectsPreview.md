---
ns: HUD
aliases: ["_SET_BLIP_STYLE_GROUP", "_SET_BUNDLE_ITEM_HASHES"]
confidence: rage.tools iter2-medium
---
## _SET_BUNDLE_EFFECTS_PREVIEW

```c
// 0x81713D36EB4F689D
void _SET_BUNDLE_EFFECTS_PREVIEW(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C2A70",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Resets the HUD effect state, finds the bundle (+0x3188, bundle lookup) and applies 142391290 to each member item: walks its effect ids (14194e780, as FILLOUT_ITEM_EFFECT_ID_INFO) and sets HUD flags/floats. Mode 1 of shared.cs switch."
}
```
