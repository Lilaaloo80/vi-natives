---
ns: HUD
confidence: rage.tools estimate low
---
## _SET_ARREST_UI_ENABLED

```c
// 0x48AD9944E854D3CD
void _SET_ARREST_UI_ENABLED(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF84E0",
 "calls": 29,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: byte 14ab73228+0x3131 = arg; siblings +0x3132 _SET_ARREST_ACTIVE, +0x3130 0xF3A4, beside _SET_UI_STATE +0x3128; shared.cs law-incident UI writes the same bool to a databinding. Noun kept with the label family."
}
```
