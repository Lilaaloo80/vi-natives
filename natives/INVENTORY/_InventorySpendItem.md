---
ns: INVENTORY
aliases: ["_INVENTORY_SPAWN_ITEM"]
confidence: verified-medium
---
## _INVENTORY_SPEND_ITEM

```c
// 0xC18C6FA3D796192A
int _INVENTORY_SPEND_ITEM(int inventoryId, Any* spend);
```

Charges an inventory for a fee item and returns the transaction id, or the invalid id when the game refuses it. Shops and robberies use it: the price of the fee item, times the count, comes out of the inventory's cash.

### The spend object

The second argument points at a script object of type `0x23D1470118D0F6AD`. The handler checks only that the object's type record holds this hash at +0x10, then reads the fields:

| Offset | Field |
|---|---|
| +0x00 | pointer to the type record (hash at +0x10) |
| +0x08 | reason hash, for example `joaat("given")` or `joaat("purchased")` |
| +0x0C | 0 |
| +0x10 | currency, `joaat("cash")` |
| +0x14 | item hash. Scripts pass only fee items (subcategory `0x52C1A636`) |
| +0x18 | count |
| +0x1C | `0x039094F0` in every call |
| +0x20 | optional array, or null |

The object can live in the caller's own memory: it does not have to be in the script heap.

### Tested in the game

The fee item "Base" (`0x8F09CCF8`, price 1) with count 1 took the player's cash from 16 to 15. A negative count is refused, so this native cannot pay out: `_INVENTORY_GRANT_AWARD` does that. The Cash item itself as the item returns a transaction id but changes nothing.

## Parameters
* **inventoryId**: The inventory to charge.
* **spend**: Pointer to the spend object described above.

## Return value
The transaction id, or the invalid id when the spend was refused.

## Research
```json
{
 "rva": "0x03E8B4D0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Inventory transaction: request typed 0x23D1470118D0F6AD (item, count, reason) submitted via 142ed4920, returns a transaction id or the invalid id; shared.cs passes inventoryChangeSpendData. Sorts _SET_TRANSFER_CALLBACK < x < _SWAP. | tested in the game: fee 0x8F09CCF8 count 1 took the player's cash from 16 to 15"
}
```
