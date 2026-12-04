---
ns: SCRIPT
aliases: ["_TAG_GET_ITEM_ENTITY"]
confidence: rage.tools exe-ghidra-medium
---
## _TAG_GET_ITEM

```c
// 0x6F91CCCA2BDFBA5F
Entity _TAG_GET_ITEM(Hash tag);
```

## Parameters
* **tag**:

## Return value

## Research
```json
{
 "rva": "0x04466A00",
 "calls": 1586,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "(tag) -> entity: 145cda660 resolves the tag with record type 0xA22723E1 (the type _TAG_GET_OR_ADD_ITEM adds), sibling of _TAG_GET_PED/_TAG_GET_PROP; scripts SET_ENTITY_VISIBLE / DELETE_OBJECT the result."
}
```
