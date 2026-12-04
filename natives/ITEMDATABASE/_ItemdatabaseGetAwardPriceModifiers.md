---
ns: ITEMDATABASE
aliases: ["_ITEMDATABASE_GET_AWARD_COST_MODIFIERS"]
confidence: rage.tools exe-ghidra-medium
---
## _ITEMDATABASE_GET_AWARD_PRICE_MODIFIERS

```c
// 0x5C7B18AA17E2FC87
BOOL _ITEMDATABASE_GET_AWARD_PRICE_MODIFIERS(Hash award, Any* outModifiers, int p2);
```

## Parameters
* **award**:
* **outModifiers**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E8D220",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(key, &array, 0): cost DB 14abb9aa8 table +0xa8 lookup, then the same array writer as _GET_ITEM_PRICE_MODIFIERS; script filters the result with 0xD60F (price modifier applies). Dump calls it _GET_AWARD_COST_MODIFIERS. [RDR2 same native: _ITEMDATABASE_GET_AWARD_COST_MODIFIERS] [RDR2 same native: _ITEMDATABASE_GET_AWARD_"
}
```
