---
ns: MISC
aliases: ["_CLEAR_SLOT_OF_PERSCHAR"]
confidence: rage.tools exe-ghidra-medium
---
## _CLEAR_STORED_CHARACTER_ITEM_IN_SLOT

```c
// 0x43B461B03BE025BF
void _CLEAR_STORED_CHARACTER_ITEM_IN_SLOT(Hash character, int slot);
```

## Parameters
* **character**:
* **slot**:

## Research
```json
{
 "rva": "0x03E83310",
 "calls": 9,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "binary-searches perschar table 0x1478aba10 for the hash and resets slot (<23) records; script: if _GET_STORED_CHARACTER_ITEM_IN_SLOT(c,s)!=item then this(c,s) then 0x0FE70805F79483CA(c,item,s); loops clear slots 0..10"
}
```
