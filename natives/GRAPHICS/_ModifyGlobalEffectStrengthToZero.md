---
ns: GRAPHICS
confidence: rage.tools iter2-medium
---
## _MODIFY_GLOBAL_EFFECT_STRENGTH_TO_ZERO

```c
// 0x188CF7D85F250922
void _MODIFY_GLOBAL_EFFECT_STRENGTH_TO_ZERO(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C0F6B0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Leaf: target 147658390=0, rate 147658398=(0-current)/ms; exact twin of _MODIFY_GLOBAL_EFFECT_STRENGTH (same globals) with target 0. Scripts pass 10000. Sorts just before its twin (longer form first)."
}
```
