---
ns: HUD
aliases: ["_SET_DISPLAY_CONTEXT_STATE", "_SET_CUSTOM_MP_HUD_COLOR"]
confidence: rage.tools iter1-medium
---
## _SET_CUSTOM_UI_MESSAGE_HASH

```c
// 0x4CEC6D72819958AA
void _SET_CUSTOM_UI_MESSAGE_HASH(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C2CA0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x044C2CA0->0x044ef060: calls vfunc +0x68 on UI singleton 0x149e24da0 with uint/GUID hash (sibling of 0X9477CE7F7543E254 vfunc +0x70 before _PLAY_HUD_MESSAGE_04); co-occurs with _GET_GUID_HASH; NOT GTA V SET_CUSTOM_MP_HUD_COLOR."
}
```
