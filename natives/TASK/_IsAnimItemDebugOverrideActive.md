---
ns: TASK
confidence: rage.tools iter2-stub
---
## _IS_ANIM_ITEM_DEBUG_OVERRIDE_ACTIVE

```c
// 0x883D8E175F579543
BOOL _IS_ANIM_ITEM_DEBUG_OVERRIDE_ACTIVE();
```

## Return value

## Research
```json
{
 "rva": "0x04952B60",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Stub: no arguments, handler writes constant 0 to the return cell; sits before _SELECT_ANIM_ITEM among the anim-item natives with no window, so the name is a guess kept from the prior label."
}
```
