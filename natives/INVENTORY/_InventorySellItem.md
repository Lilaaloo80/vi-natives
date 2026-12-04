---
ns: INVENTORY
aliases: ["_INVENTORY_REPLACE_INVENTORY_ITEM", "_INVENTORY_REQUEST_MOVE_ITEM"]
confidence: rage.tools iter2-medium
---
## _INVENTORY_SELL_ITEM

```c
// 0xBA84388F35C64927
int _INVENTORY_SELL_ITEM(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E8B110",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Script passes InventoryChangeSellData (type 0xEF1C886300B87CD0: guid +0x14, item +0x24, count, currency pathset) after _VALIDATE_ITEM_LIST; checked and submitted via 142ec31f0, returns transaction id or invalid. Exe ReleaseItemListener<X<SetItem"
}
```
