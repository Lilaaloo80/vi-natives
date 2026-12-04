---
ns: HUD
aliases: ["UNLOCK_SET_VISIBLE", "_UPDATE_HUD_ITEM_STATE"]
confidence: rage.tools r1-medium
---
## _UPDATE_LIST_MENU_ITEM_STATE

```c
// 0x9D63480FCE794239
void _UPDATE_LIST_MENU_ITEM_STATE(BOOL toggle, int index);
```

## Parameters
* **toggle**:
* **index**:

## Research
```json
{
 "rva": "0x044CBAE0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Posts msg vtable 146197f30 {index,bool} on the same list-menu queue as _INSERT/_REMOVE_LIST_MENU_ITEM; armoredcarrobbery passes a per-entry enabled flag. Noun aligned with LABEL/TEXT twins; STATE kept so LABEL<STATE<TEXT holds."
}
```
