---
ns: MOBILE
confidence: rage.tools estimate low
---
## _CAN_PED_USE_PHONE_WHILE_HOLDING_ITEM

```c
// 0x6B3565F08B6C6D72
BOOL _CAN_PED_USE_PHONE_WHILE_HOLDING_ITEM(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C12720",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: ped -> 144fc52b0(ped,0), +0xb1 bit2 clear, then the item-interaction task item (+0x550) judged via 1408a62e0/140704870; false if that blocks. Paired with 0x954E before entering the cell cam. Sorts after CanPedUsePhoneCamera."
}
```
