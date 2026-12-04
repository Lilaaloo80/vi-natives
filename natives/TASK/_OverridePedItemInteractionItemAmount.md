---
ns: TASK
aliases: ["_OVERRIDE_PED_ITEM_INTERACTION_STATE"]
confidence: rage.tools estimate low
---
## _OVERRIDE_PED_ITEM_INTERACTION_ITEM_AMOUNT

```c
// 0xF121C1B254B9E9A0
void _OVERRIDE_PED_ITEM_INTERACTION_ITEM_AMOUNT(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C13D0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: ped's item-interaction task 0x162 and its item entity; amount (clamped >=0) -> fraction via 141a85970, entity gets 1-f, deferred via 1424ba0c0. storyhubs passes the cash shortfall (500 - cash) on the currency_cash event 9. After OPEN_SEQUENCE_TASK"
}
```
