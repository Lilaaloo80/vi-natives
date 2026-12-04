---
ns: MISC
confidence: verified-high
---
## _UPDATE_OUTFIT_COLLECTION_ITEM

```c
// 0xE06C2F161AC98A65
BOOL _UPDATE_OUTFIT_COLLECTION_ITEM(int collection, Any item);
```

Changes the state of a kit that is already in an outfit collection: the item that has the same kit is rewritten with the new state, and the native returns true when something changed.

### Item format

An item is 8 bytes packed in one Lua integer: the kit hash in the low 32 bits and the state hash in the high 32 bits, `kit | (state << 32)`. `joaat('base')` is the default state. The same format is used by `_INSERT_OUTFIT_COLLECTION_ITEM`, and `_GET_ELEMENTS_OF_OUTFIT` reads a collection back as an array of these items.

### Behaviour

The collection is searched for an item whose kit matches the kit of `item`; its state is replaced by the state of `item`.

| Call | Result |
| --- | --- |
| Kit present, new state | `true`, the state is replaced |
| Same state as the stored one | `false`, nothing changes |
| Kit not in the collection | `false`, the collection is not modified (use `_INSERT_OUTFIT_COLLECTION_ITEM` to add it) |
| State `0` | `false`, nothing changes (game scripts call `_REMOVE_OUTFIT_COLLECTION_ITEM` for that) |

The other items are never touched, and the state is not checked against the kit: a state that no script uses for that kit is stored all the same.

### Usage in game scripts

One helper in the game scripts synchronises a collection with a list of wanted items: for each item, it removes the kit when the wanted state is 0, calls this native when the kit is already present, and inserts it otherwise. Other scripts use it to switch a hair kit of the player character between `base` and a variant state (`0xC9DA2588`), on the character's persistent outfit collection.

## Parameters
* **collection**: Handle of the outfit collection, from `_REQUEST_OUTFIT_COLLECTION` or `_GET_HANDLE_OF_PERSCHAR_OUTFIT`.
* **item**: The kit to update and its new state, packed as `kit | (state << 32)`.

## Return value
True if the state of the kit was replaced; false if the kit is not in the collection, the state is already the one given, or the state is 0.

## Examples
Switch a kit of a collection to a variant state

```lua
local kit = 0xDC09F658
local collection = RequestOutfitCollection()
InsertOutfitCollectionItem(collection, kit | (joaat('base') << 32))
local changed = UpdateOutfitCollectionItem(collection, kit | (0xC9DA2588 << 32))
print(changed)
ReleaseOutfitCollection(collection)
```

## Research
```json
{
 "rva": "0x03E93010",
 "calls": 16,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(collection handle, item key) -> bool: FUN_142777970 locks DAT_147895ab8 (outfit collections), resolves the handle (FUN_142772490), finds the 8-byte item whose first dword matches (+0x50, count +0x4c) and replaces its second dword, true if it changed; scripts pass an item built by func_02151F (category 0x5981C47E); after UNPIN_INTERIOR (DEACTIVATE_INTERIOR_ENTITY_SET starts the next run)"
}
```
