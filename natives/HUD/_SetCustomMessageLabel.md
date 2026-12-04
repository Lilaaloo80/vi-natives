---
ns: HUD
aliases: ["_SET_DISPLAY_CONTEXT_PRIORITY", "_SET_CUSTOM_MESSAGE_STYLE"]
confidence: rage.tools estimate low
---
## _SET_CUSTOM_MESSAGE_LABEL

```c
// 0x9477CE7F7543E254
void _SET_CUSTOM_MESSAGE_LABEL(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C2C50",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: forwards the int to vfunc +0x70 of UI singleton 149e24da0 (sibling 0x4CEC uses +0x68); sole caller passes the same label hash it gives _CREATE_LOCALIZED_TEXT, then posts _PLAY_HUD_MESSAGE_04. _SET_CURRENT_MAP_ZONE < name < _SET_CUSTOM_UI"
}
```
