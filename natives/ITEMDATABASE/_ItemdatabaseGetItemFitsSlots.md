---
ns: ITEMDATABASE
aliases: ["_INVENTORY_GET_INVENTORY_ITEM_FIT_SLOT"]
confidence: rage.tools iter1-high
---
## _ITEMDATABASE_GET_ITEM_FITS_SLOTS

```c
// 0x90507B02466E01E9
BOOL _ITEMDATABASE_GET_ITEM_FITS_SLOTS(Hash p0, Any* p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E8D820",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x03E8D820->0x143e9c020 checks DB 0x14abb6920, looks up itemKey via 0x140b1ed80, copies fits-slot hash list (def+0x28, count +0x30) into outFitSlots; shared.cs:273743 checks slotid_tattoo (0x1E13E02C); fixes INVENTORY ns and ITEMDATABASE_FILLOUT..IS_BUYABLE window [RDR2 same native: _INVENTORY_GET_INVENTORY_ITEM_FIT_SL"
}
```
