---
ns: MISC
confidence: verified-high
---
## _REMOVE_OUTFIT_COLLECTION_ITEMS_WITH_TAG

```c
// 0xE046A2B252AF148F
BOOL _REMOVE_OUTFIT_COLLECTION_ITEMS_WITH_TAG(int outfitCollection, int tag);
```

Removes every item carrying a given tag from an outfit collection and returns true when at least one item was removed.

### Tags
The tag is looked up in the data of each item's kit and the kits it inherits from. A kit category name is also a tag: a collection copied from Lucia's outfit loses her shoes kit to `joaat('shoes')` and her tank top to `joaat('tankTops')`. Scripts also use tags such as `hats`, `helmets`, `cowboy`, `fedora`, `headphones`, `camera` and `pedappearance`.

### Behaviour
- Equivalent to `_REMOVE_OUTFIT_COLLECTION_ITEMS_WITH_TAG_VALUE` with a value of 0.
- Returns false when no item carries the tag, when the collection is empty and when the handle is invalid or already released.
- A collection filled by `_COPY_PED_OUTFIT_TO_COLLECTION` also holds the ped's appearance layers (heads, hands, feet, hair and so on) that `_GET_ELEMENTS_OF_OUTFIT` hides unless its flags argument is 1. Removing `pedappearance` took 6 of the 39 items of such a copy of Lucia: the shoes, the shorts and four appearance kits.
- Only the collection changes; a ped that already wears the items keeps them.

## Parameters
* **outfitCollection**: Handle of the outfit collection, from `_REQUEST_OUTFIT_COLLECTION`.
* **tag**: Hash of the tag: every item whose kit carries it is removed.

## Return value
true if at least one item was removed from the collection, false otherwise.

## Examples
Remove the shoes from a copy of the player's outfit

```lua
local collection = RequestOutfitCollection()
CopyPedOutfitToCollection(PlayerPedId(), collection)
local removed = RemoveOutfitCollectionItemsWithTag(collection, joaat('shoes'))
print(('Shoes removed from the copy: %s'):format(tostring(removed)))
ReleaseOutfitCollection(collection)
```

## Research
```json
{
 "rva": "0x03E8F170",
 "calls": 14,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(outfitCollection int16, tag) -> bool: same core 1427a4a80 as 0xE971 with value 0, so any item carrying the tag is removed from the collection"
}
```
