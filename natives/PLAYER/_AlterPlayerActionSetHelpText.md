---
ns: PLAYER
confidence: rage.tools estimate low
---
## _ALTER_PLAYER_ACTION_SET_HELP_TEXT

```c
// 0xA752236B2DB6B400
void _ALTER_PLAYER_ACTION_SET_HELP_TEXT(Hash p0, Entity p1, Any p2, Vector3 p3, Any p4);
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
 "rva": "0x044FC690",
 "calls": 3,
 "arg_cells": 7,
 "return_cells": 0,
 "evidence": "LOW: (target, localized text) text copied into override record +0x70 string (FUN_1436d7fc0 / hash-only FUN_1436d86d0); 0x4A38 is the +0x60 twin. Scripts pass _CREATE_LOCALIZED_TEXT; which UI string +0x70 is, is guessed. Sorts SetFlag<X<SetLabel"
}
```
