---
ns: MISC
confidence: rage.tools iter2-stub
---
## _FORCE_ENTITY_COP_BLIP_ALERT

```c
// 0x1B2FD25990E7ED74
void _FORCE_ENTITY_COP_BLIP_ALERT(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E846A0",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Empty body in retail (lock only). shared.cs calls (entity,1) for blip_style_cop/_persistent entities in state 2, (entity,0) by default, beside D738 for state 1. Window FORCE_APPLY_OUTFIT..<x<FORCE_LIGHTNING_FLASH."
}
```
