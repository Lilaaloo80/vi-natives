---
ns: INVENTORY
aliases: ["_INVENTORY_LOOKUP_ITEM_STATS"]
confidence: rage.tools exe-ghidra-consensus-3
---
## _INVENTORY_IS_ITEM_KIT_ENTRY_AT_INDEX

```c
// 0x0B88DA9E042A8057
BOOL _INVENTORY_IS_ITEM_KIT_ENTRY_AT_INDEX(int inventory, int item, int index, Any* key, Any* flagsA, Any* flagsB);
```

Reads one entry of an inventory kit item: the entry's key and two flag values. Returns false when the item is not a kit, or when the index is past the last entry.

### Behaviour

The game looks up the inventory, then the item with the given id in it. The item must be of kind 5 or 6 (an item kit); any other kind, an unknown inventory or item, or a negative `index` gives false. `index` must also be lower than the number of entries of the kit (the count that `_INVENTORY_GET_ALL_KIT_INFO` reports), otherwise the result is false and nothing is written.

Each entry is 12 bytes: a key and two flag integers. They are written to `key`, `flagsA` and `flagsB`. `flagsB` is optional: when it is null only the key and `flagsA` are written.

### How the game scripts use it

Scripts call `_INVENTORY_GET_ALL_KIT_INFO` first and loop `index` from 0 to the entry count. One script keeps the entries whose key is not 0. The other validates the key with `ITEMDATABASE_IS_KEY_VALID` and only keeps entries where `flagsA & flagsB & 2` is non-zero.

The item id is the one inventory change events carry for the item (the same id that `_INVENTORY_GET_ALL_KIT_INFO` takes). In the game's scripts the inventory and the item id travel together as a pair.

## Parameters
* **inventory**: Inventory id that holds the kit item.
* **item**: Id of the kit item inside that inventory.
* **index**: Zero-based entry index, below the kit's entry count.
* **key**: Receives the entry's key (a hash that can be checked with ITEMDATABASE_IS_KEY_VALID).
* **flagsA**: Receives the entry's first flag integer.
* **flagsB**: Receives the entry's second flag integer; may be null.

## Return value
True when the entry was read, false when the item is not a kit or the index is out of range.

## Examples
List the entries of a kit item

```lua
local index = 0
while true do
    local found, key, flagsA, flagsB = InventoryIsItemKitEntryAtIndex(inventory, item, index, nil, nil, nil)
    if not found then
        break
    end
    print(('entry %d: key %08X, flags %d and %d'):format(index, key, flagsA, flagsB))
    index = index + 1
end
```

## Research
```json
{
 "rva": "0x03E8AAB0",
 "calls": 2,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "Kind 5/6 item, index < entry count (+0x2c), reads 12-byte entry (key plus two flag ints) to three outs. Scripts then validate the key with ITEMDATABASE_IS_KEY_VALID and test flag bit 2. | third blind reading agrees: _INVENTORY_IS_ITEM_KIT_GET_ENTRY"
}
```
