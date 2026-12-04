---
ns: ITEMDATABASE
confidence: verified-medium
---
## ITEMDATABASE_FILLOUT_ITEM_INFO

```c
// 0x4023EC4D016F5443
BOOL ITEMDATABASE_FILLOUT_ITEM_INFO(Hash itemKey, Any* info, int unused);
```

Looks up an item in the game's item database by its key (a hash) and copies its 0x24-byte info record to a buffer. Returns true when the key exists, false otherwise.

### Record layout
The buffer receives 36 bytes (9 dwords). Offsets that were checked against three real keys:

| Offset | Content |
| --- | --- |
| 0x00 | the item key itself (checked: dword 0 equals the key passed in, for 0xD74179C5) |
| 0x04 | category hash (scripts compare it with values such as 0x5E6761A0 and 0x6960DBE2) |
| 0x08 | type hash (scripts compare it with `joaat('weapon')`, `joaat('currency')`, `joaat('vehicle')`; 0xD74179C5 gives 0x7B7BB1D7) |
| 0x0C | an integer (1 for 0xD74179C5, 0 for the other two keys) |
| 0x10, 0x18 | two 64-bit values, non-zero for 0xC3A087DC and 0x38AA25DF and zero for 0xD74179C5 (meaning not determined) |
| 0x20 | an integer, 0 for the three keys tested (meaning not determined) |

### Behaviour
- When the key is not in the database the buffer is left untouched (checked with key 0, sentinel values at offsets 0 and 0x20 survived) and the result is false.
- The lookup is a lock-protected binary search of a sorted table; the handler does not use the running game script, and it ran without any fault outside a mission.
- The last parameter is always 0 in scripts and the handler never reads it.
- Scripts always check `ItemdatabaseIsKeyValid(key, 0)` first and zero the buffer before the call. Keys come from `_GET_OBJECT_ITEM_HASH(entity)` or are literal hashes; that native was not run here.
- The category and type values are only known by comparison with constants found in scripts; the meaning of most of them (and of offsets 0x0C to 0x20) was not established.

## Parameters
* **itemKey**: Hash key of the item in the item database, for example 0xD74179C5.
* **info**: Buffer of at least 36 bytes that receives the item record. Left untouched when the key does not exist.
* **unused**: Always 0 in scripts; the game ignores it.

## Return value
True when the item exists and the buffer was filled, false when the key is not in the database.

## Examples
Read the category and type of an item

```lua
local itemKey = 0xD74179C5
local info = NativeBuffer(36)
if (ItemdatabaseIsKeyValid(itemKey, 0) and ItemdatabaseFilloutItemInfo(itemKey, info, 0)) then
    local category = info:ReadUInt(4)
    local itemType = info:ReadUInt(8)
    print(('category 0x%08X, type 0x%08X'):format(category, itemType))
end
```

## Research
```json
{
 "rva": "0x03E8CF10",
 "calls": 923,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xFE90ABBCBFDC13B2 (ITEMDATABASE_FILLOUT_ITEM_INFO)"
}
```
