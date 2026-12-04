---
ns: OBJECT
aliases: ["STOP_ARCADE_CAM", "_UNREGISTER_DOOR_CREATED_HANDLER"]
confidence: rage.tools iter2-medium
---
## _UNREGISTER_DOOR_ANY_EVENT_HANDLER

```c
// 0xF003D3B9496D287E
void _UNREGISTER_DOOR_ANY_EVENT_HANDLER();
```

## Research
```json
{
 "rva": "0x03CD9C80",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Removes every entry of this script from list 0x147c229a0 (lock 0x147c229e8), the list _REGISTER_ON_ANY_DOOR_EVENT fills; no door argument. Twin of that register; word order forced by _UNREGISTER_CALLBACK_HANDLER < x < _UNREGISTER_DOOR_ENTITY_HANDLER."
}
```
