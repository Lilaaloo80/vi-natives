---
ns: CAMERA
aliases: ["_REVOKE_CAMERA_EFFECT"]
confidence: rage.tools iter2-medium
---
## _REVOKE_SCREEN_FADE_OUT

```c
// 0x4CEEDCC24AA10604
void _REVOKE_SCREEN_FADE_OUT(Hash p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03CD6350",
 "calls": 247,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Removes the caller's (hash) hold from category 3 of hold table 0x14a9ec928 (remover 141dc5300) carrying {duration,type}; _INITIATE_SCREEN_FADE_OUT adds to category 3. Scripts pass own hash,1500/250,21 to fade back in. Rev* like the other removers."
}
```
