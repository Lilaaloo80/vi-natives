---
ns: ITEMDATABASE
aliases: ["_ITEMDATABASE_GET_ITEM_SALE_INFO"]
confidence: rage.tools r1-medium
---
## _ITEMDATABASE_GET_ITEM_SHOP_MODIFIER_INFO

```c
// 0xF84A314BE7F31CCE
BOOL _ITEMDATABASE_GET_ITEM_SHOP_MODIFIER_INFO(Hash p0, Any* p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E8DAE0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Looks up the modifier record (141b604c0, as _DOES_PRICE_MODIFIER_APPLY) and fills {typeHash, hash array, pair array}. GetPriceModifierInfo sorted after GetItemShopOverrideInfo; renamed to fit GET_ITEM_SHOP_COST < x < GET_ITEM_SHOP_OVERRIDE_INFO."
}
```
