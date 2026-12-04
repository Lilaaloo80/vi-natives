---
ns: HUD
aliases: ["_EVENTS_UI_POST_DELAYED_MESSAGE"]
confidence: rage.tools estimate low
---
## _SHOW_DIRECTIONAL_INDICATOR

```c
// 0xE20766938C210BCF
void _SHOW_DIRECTIONAL_INDICATOR(int p0, Hash p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044CCC50",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: zero args clear the indicator on UI object 14ab83dc8; else, if a player setting allows, stores duration (clamped), hash, a sequence id and an angle from the direction hash (Top/Left...45-degree steps). introboatchase: (2500, hash, 0)."
}
```
