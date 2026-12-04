---
ns: HUD
aliases: ["_STOP_ACTIVE_UI_SELECTION", "_STOP_EVENTS_UI_PENDING"]
confidence: rage.tools estimate low
---
## _STOP_EFFECTS_PREVIEW

```c
// 0x3A3FE635D3778266
void _STOP_EFFECTS_PREVIEW();
```

## Research
```json
{
 "rva": "0x044BD0B0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: on HUD singleton 149e24e00 clears the three effect blocks (+8/+0xb8/+0x120 flags), +0x27c, +0x385 and stamps +0x37c: exactly what the item-effect setters 63FD/85DB/8171/D06D write. shared.cs calls it before switching the shown key. Stop* by neighbours."
}
```
