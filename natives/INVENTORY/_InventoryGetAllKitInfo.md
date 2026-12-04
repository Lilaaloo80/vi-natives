---
ns: INVENTORY
aliases: ["_INVENTORY_GET_CHILD_QUERY_RESULTS"]
confidence: rage.tools estimate low
---
## _INVENTORY_GET_ALL_KIT_INFO

```c
// 0xB16211843394CBCF
BOOL _INVENTORY_GET_ALL_KIT_INFO(int inventoryId, int itemId, Any* outInfo);
```

Reads the summary of a kit item (an inventory item of kind 5 or 6 that holds entries) into a 16-byte buffer and returns whether the item was found. Scripts use the second integer as the number of entries to walk.

### Behaviour

The inventory is looked up by its id, then the item by its item id inside that inventory. The call fails (returns false, buffer untouched) when the inventory or the item does not exist, or when the item is not of kind 5 or 6. Scripts check `_INVENTORY_GET_INVENTORY_ITEM_CATEGORY(inventoryId, itemId) == 5` first.

On success four 32-bit integers are written:

| Offset | Meaning |
| --- | --- |
| `+0x0` | A value stored in the item's record (not used by scripts) |
| `+0x4` | Number of kit entries. Scripts loop `i = 0 .. count - 1` and read entry `i` with `INVENTORY_REMOVE_INVENTORY_ITEM_WITH_ITEMID(inventoryId, itemId, i, out)` |
| `+0x8` | A second count-like value of the item's record (not used by scripts) |
| `+0xC` | A value read through the item's virtual accessor (not used by scripts) |

### Item ids

`itemId` is the id an inventory change event carries, not the item hash stored in a slot: in the game, the hashes of the items equipped in the player's slots are not accepted (the category lookup returns 0 and this native returns false), and the table of item ids of every inventory is empty when nothing is changing. A script therefore gets the id from the inventory change callback it registered.

## Parameters
* **inventoryId**: Id of the inventory, for example the one `_INVENTORY_GET_INVENTORY_ID_FROM_PED` returns for a ped.
* **itemId**: Id of the kit item inside that inventory, as given by an inventory change event.
* **outInfo**: A 16-byte buffer that receives four integers (see Behaviour); the second one is the number of kit entries.

## Return value
True when the item exists and is a kit item (kind 5 or 6), false otherwise.

## Examples
Count the entries of a kit item

```lua
local function GetKitEntryCount(inventoryId, itemId)
    local info = NativeBuffer(16)
    if not InventoryGetAllKitInfo(inventoryId, itemId, info) then
        return 0
    end
    return info:ReadInt(4)
end
```

## Research
```json
{
 "rva": "0x03E89F60",
 "calls": 25,
 "arg_cells": 3,
 "return_cells": 1,
 "estimate": "INVENTORY::_INVENTORY_GET_ALL_KIT_INFO",
 "estimate_confidence": "low",
 "estimate_evidence": "inventory+0x10 lookup by item id (same as INVENTORY_REMOVE_INVENTORY_ITEM_WITH_ITEMID), requires type +0xEC in 5..6, writes four ints (+4,+0xc,+0x2c count, vfunc+0x68 +8); scripts call it only after 0x370F(..)==5, loop over IncludedKit entries"
}
```
