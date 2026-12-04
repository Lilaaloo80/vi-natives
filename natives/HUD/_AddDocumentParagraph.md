---
ns: HUD
aliases: ["_ACTIVATE_UI_STATE", "_ACTIVATE_HUD_CONTEXT"]
confidence: rage.tools iter2-medium
---
## _ADD_DOCUMENT_PARAGRAPH

```c
// 0x21A883569B05C95E
void _ADD_DOCUMENT_PARAGRAPH(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044BBD00",
 "calls": 16,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Appends cmd 0x5D615E8F+label to UI queue. Fed after launching uiapp 'read_overlay': per entry body label (robbergetvehicle item.f_4; itemdb label type 0xD9C9E275 looped). Acquire<Add<Databinding. Twin of B344."
}
```
