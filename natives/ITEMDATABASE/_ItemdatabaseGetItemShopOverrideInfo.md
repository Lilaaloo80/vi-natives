---
ns: ITEMDATABASE
aliases: ["_ITEMDATABASE_GET_ITEM_SELL_COST"]
confidence: rage.tools iter1-medium
---
## _ITEMDATABASE_GET_ITEM_SHOP_OVERRIDE_INFO

```c
// 0xF1F90ECDD790EABF
BOOL _ITEMDATABASE_GET_ITEM_SHOP_OVERRIDE_INFO(Hash p0, int p1, Any* p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x03E8DB40",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "0x03E8DB40->0x03E9B9E0 checks blocked item, bsearches cost DB 0x14abb9aa8+0x60 (stride 40), copies 0x30B entry[index] & builds cost array 0xC66227DC. shared.cs:162100 loops i<0x007D089A5F4A8CBA. Window ITEMDATABASE_FILLOUT_ITEM_INFO..ITEMDATABASE_IS_BUYABLE_AWARD_VALID."
}
```
