---
ns: HUD
aliases: ["GET_IS_TUTORIAL_FLAG_SET", "_GET_IS_UI_MENU_ITEM_SELECTABLE"]
confidence: rage.tools estimate low
---
## _GET_IS_UI_LIST_MENU_ITEM_ENABLED

```c
// 0xD3F95347D3DD9734
BOOL _GET_IS_UI_LIST_MENU_ITEM_ENABLED(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044BED00",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: index < menu count +0x16c, then byte +0x11 of 0x18-byte entry at +0x170; shared tests it on SELECT before the item callback. Flag likely set by _UPDATE_HUD_ITEM_STATE. UI_ forced by window > GET_IS_TASK_ACTIVE."
}
```
