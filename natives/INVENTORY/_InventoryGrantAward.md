---
ns: INVENTORY
aliases: ["_INVENTORY_CONSUME_ITEM_REQUEST", "_INVENTORY_BUY_AWARD"]
confidence: verified-medium
---
## _INVENTORY_GRANT_AWARD

```c
// 0xD164F9540BA81328
int _INVENTORY_GRANT_AWARD(int inventoryId, Any* award);
```

Grants an award to an inventory and returns the transaction id, or 0 / -1 when the game refuses it. Awards are how the game pays out: cash rewards, sale proceeds and ammo all go through this native.

### The award object

The second argument points at a script object of type `0xC2C570759322BA5B`. The handler checks only that the object's type record holds this hash at +0x10, then reads the fields:

| Offset | Field |
|---|---|
| +0x00 | pointer to the type record (hash at +0x10) |
| +0x08 | reason hash. Scripts set `joaat("awards")` (0x43B7248B); a sale sets `joaat("sold")` |
| +0x0C | 0 in every cash payout |
| +0x10 | 0, or `joaat("cash")` in some callers |
| +0x14 | award hash |
| +0x18 | modifier array, or null |
| +0x20 | array of award-specific uint values, or null |

A script array has its element count at +0x08, the element size at +0x10 and the elements from +0x28. Each modifier element is `{int key, float value, byte flag}`. The object can live in the caller's own memory: it does not have to be in the script heap.

### Paying dollars

Award `0x4E18E5E7` with one modifier `{0x64C35A35, dollars as float}` adds that many dollars to the inventory's Cash item (`0x7C407083`). Tested in the game: the player's inventory went from 15 to 115 for 100. Scripts pick `0x84EE8711` instead when Cash is already held in slot `0x33D93B8C`; with the same modifier it added nothing in the test.

### Usage in game scripts

Scripts build the award record through the library's award helper (class `type_6178C7A6516D3812`, method `func_695540` in shared.cs). It checks that the inventory is valid, that the award is enabled and that the inventory does not already hold a one-time award, then calls this native. Selling items (`func_96E3E1`) grants award `0x79F62B3F` with the count times the sell price and the reason "sold".

## Parameters
* **inventoryId**: The inventory to pay, for the player `_INVENTORY_GET_INVENTORY_ID_FROM_PED(PlayerPedId())`.
* **award**: Pointer to the award object described above.

## Return value
The transaction id, or 0 / -1 when the award was refused.

## Research
```json
{
 "rva": "0x03E89B20",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "inventory transaction: request type 0xC2C570759322BA5B converted by 141a2c0e0 into a request (vtable 0x14670ed20, default hash 0x43B7248B), validated, executor 141bdfa40 with a thread flag (+0x1448); script returns Global on result 0; noun guessed | third blind reading agrees: _INVENTORY_CONSUME_ITEM | tested in the game: award 0x4E18E5E7 with modifier {0x64C35A35, 100.0} raised the player's Cash item from 15 to 115"
}
```
