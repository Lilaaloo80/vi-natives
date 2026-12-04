---
ns: MISC
confidence: verified-high
---
## _REMOVE_OUTFIT_COLLECTION_ITEMS_WITH_TAG_VALUE

```c
// 0xE9714D059B583460
BOOL _REMOVE_OUTFIT_COLLECTION_ITEMS_WITH_TAG_VALUE(int outfitCollection, int tag, int value);
```

Removes every item of an outfit collection that carries a given tag with a given value, and returns true when at least one item was removed.

### Tags and values
An item's kit lists tags, and each tag lists values. The native removes the items whose kit has the tag and, when the value is not 0, whose value list for that tag also holds the value. Scripts always pass `pedappearance` as the tag, with values such as `HIGH_HEELS`, `0x1868C65D` or `0x11BD1F84`.

### Behaviour
- With a value of 0 it is the same as `_REMOVE_OUTFIT_COLLECTION_ITEMS_WITH_TAG`.
- Returns false when nothing matches, when the collection is empty and when the handle is invalid or already released.
- On a collection copied from Lucia's outfit, `pedappearance` with 0x11BD1F84 removed only her shoes kit, whereas `joaat('HIGH_HEELS')` and 0x1868C65D matched nothing. Value 0 removed six items (the shoes, the shorts and four appearance kits).
- Scripts use it to strip high heels from the outfit they are about to apply.
- Only the collection changes; a ped that already wears the items keeps them.

## Parameters
* **outfitCollection**: Handle of the outfit collection, from `_REQUEST_OUTFIT_COLLECTION`.
* **tag**: Hash of the tag the items must carry (scripts pass `pedappearance`).
* **value**: Hash of the value the tag must hold; 0 matches any value, which removes by tag alone.

## Return value
true if at least one item was removed from the collection, false otherwise.

## Examples
Remove the items with a given appearance value from a copy of the player's outfit

```lua
local collection = RequestOutfitCollection()
CopyPedOutfitToCollection(PlayerPedId(), collection)
local removed = RemoveOutfitCollectionItemsWithTagValue(collection, joaat('pedappearance'), 0x11BD1F84)
print(('Items with that appearance value removed from the copy: %s'):format(tostring(removed)))
ReleaseOutfitCollection(collection)
```

## Research
```json
{
 "rva": "0x03E8F110",
 "calls": 11,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(outfitCollection int16, tag, value) -> bool: 1427a4a80 (lock 0x147895ab8, collection +0x7b ready) walks items +0x50, binary-searches the tag list of each item (+0x30, 24-byte entries) for tag, and when value != 0 also its value list (+0x10/+0xc), removing matches; sorts before 0xE046 because '_' < end of name"
}
```
