---
ns: HUD
aliases: ["_DISABLE_UILOG_THIS_FRAME"]
confidence: rage.tools iter1-medium
---
## _DISABLE_PENDING_ITEMS_THIS_FRAME

```c
// 0xAEB8E37D5C576D96
void _DISABLE_PENDING_ITEMS_THIS_FRAME();
```

## Research
```json
{
 "rva": "0x03E83BE0",
 "calls": 10,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0x03E83BE0->0x143eb6320 ORs bit 0 into 0x149dc5c30+0xa0 (per-frame cleared, blocks pending-items UI reporter); 10 calls in cubanintro/fightchallenge with _ADD_CONTROL_REQUEST_THIS_FRAME; sorts after _DISABLE_INCIDENTS_THIS_FRAME (rules out DISABLE_FRONTEND_THIS_FRAME)"
}
```
