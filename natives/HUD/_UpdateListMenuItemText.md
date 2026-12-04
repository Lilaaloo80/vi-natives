---
ns: HUD
aliases: ["UNREGISTER_SCRIPT_EVENT_HANDLER", "_UPDATE_HUD_ITEM_TEXT"]
confidence: rage.tools r1-medium
---
## _UPDATE_LIST_MENU_ITEM_TEXT

```c
// 0x0F8F552D681885A3
void _UPDATE_LIST_MENU_ITEM_TEXT(const char* text, int index);
```

## Parameters
* **text**:
* **index**:

## Research
```json
{
 "rva": "0x044CBB30",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Twin of 0x4223 with msg vtable 146197eb0 {copied text,index} on the list-menu queue (sibling vtables of _INSERT/_REMOVE_LIST_MENU_ITEM); script list-menu Method, index-checked. HUD_ITEM->LIST_MENU_ITEM; in window."
}
```
