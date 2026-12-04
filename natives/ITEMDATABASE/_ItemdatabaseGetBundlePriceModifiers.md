---
ns: ITEMDATABASE
confidence: rage.tools iter2-high
---
## _ITEMDATABASE_GET_BUNDLE_PRICE_MODIFIERS

```c
// 0x3FBA615FA8BDD24A
BOOL _ITEMDATABASE_GET_BUNDLE_PRICE_MODIFIERS(Hash p0, Any* p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E8D460",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Cost DB 14abb9aa8 +0x90 lookup then the modifier array writer of _GET_ITEM/_GET_AWARD_PRICE_MODIFIERS; shared.cs calls it on a bundle (beside IS_BUNDLE_VALID/GET_BUNDLE_INFO) and filters with 0xD60F. Sorts GET_BUNDLE_ITEM_DATA < x < GET_DEFAULT_ITEM_SLOT."
}
```
