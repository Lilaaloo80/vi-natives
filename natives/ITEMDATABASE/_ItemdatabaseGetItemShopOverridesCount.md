---
ns: ITEMDATABASE
aliases: ["_ITEMDATABASE_GET_ITEM_SELL_COSTS_COUNT"]
confidence: rage.tools iter1-medium
---
## _ITEMDATABASE_GET_ITEM_SHOP_OVERRIDES_COUNT

```c
// 0x007D089A5F4A8CBA
int _ITEMDATABASE_GET_ITEM_SHOP_OVERRIDES_COUNT(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E8DBA0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x03E8DBA0->0x03E9B950 checks blocked item, bsearches cost DB 0x14abb9aa8+0x60 (stride 40), returns u16 count at entry+0x20. Count twin of 0xF1F90ECDD790EABF used as loop bound in shared.cs:162097. Window ITEMDATABASE_FILLOUT_ITEM_INFO..ITEMDATABASE_IS_BUYABLE_AWARD_VALID."
}
```
