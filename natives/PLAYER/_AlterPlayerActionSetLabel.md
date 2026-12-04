---
ns: PLAYER
confidence: rage.tools estimate low
---
## _ALTER_PLAYER_ACTION_SET_LABEL

```c
// 0x4A38EC146ADCB8B0
void _ALTER_PLAYER_ACTION_SET_LABEL(Hash p0, Entity p1, Any p2, Vector3 p3, Any p4);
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
 "rva": "0x044FC760",
 "calls": 5,
 "arg_cells": 7,
 "return_cells": 0,
 "evidence": "LOW: (target, localized text) same path as 0xA752 but into override record +0x60 (FUN_1436d7d70 / FUN_1436d85e0); scripts pass formatted text with a blip-sprite arg for action 0xF0A64772; label vs help role guessed; peer _ALTER_PLAYER_ACTION_CLEAR_LABEL"
}
```
