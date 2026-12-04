---
ns: OBJECT
aliases: ["_IS_ENTITY_ITEM_IN_USE", "_DOES_ENTITY_ITEM_HAVE_USES_REMAINING"]
confidence: rage.tools iter2-medium
---
## _HAS_ENTITY_ITEM_BEEN_USED

```c
// 0x4E8B8FB65B80AA74
BOOL _HAS_ENTITY_ITEM_BEEN_USED(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C18120",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Item component 144fa4e80 +0x258 != 0, the use count _GET_ENTITY_ITEM_USE_COUNT returns (ratio = +0x258/+0x270); story skips an item-tagged entity unless true. Trailing unsorted handlers, no window; noun from the USE_COUNT siblings."
}
```
