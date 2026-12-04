---
ns: PERSCHAR
aliases: ["_REGISTER_PERSCHAR_REMOVED_CALLBACK"]
confidence: rage.tools iter2-medium
---
## _REGISTER_PERSCHAR_OUTFIT_ITEMS_CHANGED_CALLBACK

```c
// 0xB31A695CA55825E5
void _REGISTER_PERSCHAR_OUTFIT_ITEMS_CHANGED_CALLBACK(Any* p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E8EC80",
 "calls": 23,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Twin of 0x0166 on list 0x1478aba30. Callbacks get Cells5 (perschar hash+flag, item lists with categories helmets/masks/hats) and reset dirt zones or reapply damage packs. Sorts after 0x0166, before _REGISTER_STORED_CHARACTER_ITEM_IN_SLOT."
}
```
