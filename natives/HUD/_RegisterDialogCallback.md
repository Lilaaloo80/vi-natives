---
ns: HUD
aliases: ["_SET_UI_SCRIPT_CALLBACK", "_DATABINDING_REGISTER_CALLBACK_INVOKER"]
confidence: rage.tools iter1-high
---
## _REGISTER_DIALOG_CALLBACK

```c
// 0x2FF1727E1E30FCCF
void _REGISTER_DIALOG_CALLBACK(Any callback);
```

## Parameters
* **callback**:

## Research
```json
{
 "rva": "0x044CCE90",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "1444d0f70 stores per-thread delegate in table 0x149e24df8 (14131c0b0), shared exclusively with HUD::_SHOW_WARNING_MESSAGE_WITH_OPTIONS (0x8D57); native.cs:32343 registers func_02390B to dispatch dialog responses. Sorts after ReadInt, before RegisterObject."
}
```
