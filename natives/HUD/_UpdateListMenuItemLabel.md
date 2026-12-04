---
ns: HUD
aliases: ["UNLOCK_SET_UNLOCKED", "_UPDATE_HUD_ITEM_LABEL"]
confidence: rage.tools r1-medium
---
## _UPDATE_LIST_MENU_ITEM_LABEL

```c
// 0x42233A4468AF2D55
void _UPDATE_LIST_MENU_ITEM_LABEL(const char* text, int index);
```

## Parameters
* **text**:
* **index**:

## Research
```json
{
 "rva": "0x044CBA30",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Posts msg vtable 146197ef0 {copied text,index} on the list-menu queue whose sibling vtables e30/e70/f70/fb0 are _INSERT/_REMOVE/_TASK_CLEAR/_SET_FEATURED_LIST_MENU_ITEM; script list-menu Method, index-checked. HUD_ITEM->LIST_MENU_ITEM; in window."
}
```
