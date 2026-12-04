---
ns: ENTITY
aliases: ["_IS_MOBILE_CARRY_ACTIVE", "_DOES_ENTITY_SUPPORT_ITEM_INTERACTION"]
confidence: rage.tools iter1-medium
---
## _IS_ENTITY_IN_ITEM_INTERACTION

```c
// 0xDEE7A3A2EA5A5AD9
BOOL _IS_ENTITY_IN_ITEM_INTERACTION(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C0250",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x044C0250->0x044f4310: ResolveDynamicEntityRef, returns SharedBy14_CanStartItemInteraction(entity,1)!=0; shared.cs checks target & player before _REQUEST_TASK_MOVE_NETWORK_STATE_TRANSITION, stuntpromoterstadiumjump pairs with GET_CARRIABLE_ENTITY_STATE. Fixed to IS_*."
}
```
