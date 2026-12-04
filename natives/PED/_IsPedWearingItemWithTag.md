---
ns: PED
confidence: rage.tools exe-behaviour-medium
---
## _IS_PED_WEARING_ITEM_WITH_TAG

```c
// 0x71047516D733B7C2
BOOL _IS_PED_WEARING_ITEM_WITH_TAG(Ped ped, int category, int tag);
```

Returns true if an item the ped is wearing carries the given tag under the given tag category; scripts always pass the category 'pedappearance'.

### Behaviour
The native returns false when the ped is invalid or when the category or the tag is 0. Otherwise it looks up the ped's appearance and walks the definitions of the worn items, binary-searching the category in each definition's sorted tag table and scanning its list of tag values, then following parent definitions. It only reads.

### Usage
Game scripts pass the hash of 'pedappearance' as the category and a tag hash as the value, for example 'scuba_gear', 'swimwear', 'swimsuit', 'suit' or 'skirt_long', or hash-only tags used to detect heels, helmets or disguises. Several dozen such tags were tried on the player character in a tank top and shorts and all returned false, as did a swapped category and tag and a tag of 0.

## Parameters
* **ped**: The ped whose worn items are checked.
* **category**: Hash of the tag category; scripts pass 'pedappearance'.
* **tag**: Hash of the tag to look for among the worn items.

## Return value
True if a worn item has the tag.

## Research
```json
{
 "rva": "0x03E8C1C0",
 "calls": 145,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "(ped, key, value) -> bool: FUN_1427aa550 -> FUN_1427a8b60(appearance + 200, key, layers 7, value) walks the worn items' definitions, binary searches a sorted (key, count, values) table and returns true if value is listed under key; key and value as tag category and tag is a guess; sorts after IS_META_PED_USING_COMPONENT and before IS_POSITION_OCCUPIED"
}
```
