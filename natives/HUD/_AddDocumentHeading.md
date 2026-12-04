---
ns: HUD
aliases: ["_BEGIN_UI_STATE", "_DEACTIVATE_HUD_CONTEXT"]
confidence: rage.tools estimate low
---
## _ADD_DOCUMENT_HEADING

```c
// 0xB34477990F300C57
void _ADD_DOCUMENT_HEADING(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044BBF90",
 "calls": 13,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: appends cmd 0xD802307A+label to same queue as 21A8; per read_overlay entry heading (item.f_0 before 21A8 item.f_4; itemdb single type 0x5417D16B). Subblock edge: read as head of 17.1 (<BLIP_ADD_FOR_COORDS)."
}
```
