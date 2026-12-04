---
ns: ITEMDATABASE
confidence: verified-medium
---
## _ITEMDATABASE_FILLOUT_AWARD_ITEM_INFO

```c
// 0x229BB694EDE2DFFA
BOOL _ITEMDATABASE_FILLOUT_AWARD_ITEM_INFO(Hash awardKey, int index, Hash* entry, int unused);
```

Reads one entry of an award (a reward bundle in the item database): the item given, its amount and a third hash. Returns false when the award key or the index does not exist.

### Output record
The 12-byte buffer receives three dwords:

| Offset | Content |
| --- | --- |
| 0x00 | key of an item of the item database (accepted by `ItemdatabaseIsKeyValid` and `ItemdatabaseFilloutItemInfo`; for 0x2364C62B it is 0x7C407083, an item whose type is `joaat('currency')`) |
| 0x04 | amount of that item (1500 for award 0xAD2B0057, 10000 for 0x2364C62B, 1 for the entries of 0xF02040BE); scripts add it to cash totals or display it |
| 0x08 | another hash, different on every entry seen; its meaning was not determined |

The handler stores the third value from a different field of the stored entry than the second one (the two are swapped while copying), which is why the order is item, amount, hash.

### Iteration
An award holds several entries. Pass index 0, 1, 2... until the call returns false, or read the entry count first with the native scripts use for that (`_0x86A6E89EC0556D75(awardKey, 0)` in the scripts). Observed counts: 0xAD2B0057 has 1 entry, 0x2364C62B has 1, 0xF02040BE has 4 (two items with different hashes in the third dword).

### Failure cases
- Unknown award key, index past the last entry, or a negative index: returns false and the buffer is left untouched (the negative index was checked with a sentinel value).
- Null buffer: returns false (read in the handler, not run).
- The last parameter is always 0 in scripts and is ignored by the handler.

### Safety
The handler is a binary search in a sorted table, followed by a copy; it does not use the running script, and it ran without any fault outside a mission.

## Parameters
* **awardKey**: Hash key of the award, for example 0xAD2B0057, 0xF02040BE or 0x2364C62B.
* **index**: Zero-based index of the entry in the award. A negative index or one past the last entry makes the call return false.
* **entry**: Buffer of at least 12 bytes that receives the entry: item key, amount, and another hash. Left untouched when the call returns false.
* **unused**: Always 0 in scripts; the game ignores it.

## Return value
True when the entry exists and the buffer was filled, false otherwise.

## Examples
List the items and amounts of an award

```lua
local awardKey = 0x2364C62B
local entry = NativeBuffer(12)
local index = 0
while (ItemdatabaseFilloutAwardItemInfo(awardKey, index, entry, 0)) do
    local itemKey = entry:ReadUInt(0)
    local amount = entry:ReadInt(4)
    print(('entry %d: item 0x%08X x%d'):format(index, itemKey, amount))
    index = index + 1
end
```

## Research
```json
{
 "rva": "0x03E8CBB0",
 "calls": 11,
 "arg_cells": 4,
 "return_cells": 1
}
```
