---
ns: HUD
aliases: ["_0x3D12B03B73A11760", "_HUD_QUEUE_TEXT_ENTRY"]
confidence: rage.tools estimate low
---
## _INSERT_LIST_MENU_ITEM

```c
// 0x3D12B03B73A11760
void _INSERT_LIST_MENU_ITEM(Any p0, BOOL p1, BOOL p2, BOOL p3, int p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x044BFD00",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "LOW: queues 0x20 cmd (vtable 146197e30) with one localized text (obj +0x18), 3 flag bits and an int on the list-menu queue; shared Method_9 calls (text,1,p2,1,-1) then count++. Int -1 read as append index."
}
```
