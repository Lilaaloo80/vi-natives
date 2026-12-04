---
ns: MISC
confidence: verified-high
---
## _REMOVE_CONFLICTING_OUTFIT_COLLECTION_ITEMS

```c
// 0x24B7F84B4D189D25
void _REMOVE_CONFLICTING_OUTFIT_COLLECTION_ITEMS(int outfitCollection, Any zoneHashes);
```

Removes from an outfit collection every kit that belongs to the body zones named in an array of hashes: `headzone`, `upperzone`, `lowerzone` or `handzone`.

### What the array means

The game keeps a small table of four zone keys, each with a list of twelve kits that cover that zone. For every non-zero hash of the array that is one of these keys, the native removes all the kits of its list from the collection, as `_REMOVE_OUTFIT_COLLECTION_ITEM` would for each of them. The kits of the array itself are not touched, and a hash that is not a zone key removes nothing (`0x18CD978D`, a tank top, changed nothing).

| Key | Hash | Kits removed |
| --- | --- | --- |
| `headzone` | `0xA40C2AD1` | `0x01A3201B 0x18424D55 0x2773EBBC 0x28AEEE2E 0xF3B18438 0xF6ED0AAB 0x0255EBD6 0xCCEC8120 0xD6E014EB 0xDF3A25BB 0xEF7BC63E 0xF4184F5B` |
| `upperzone` | `0x6B1510E2` | `0x23D5541A 0x40910D8D 0x41620F33 0x4E82A970 0x4FB7ABDE 0x69E0602B 0x0159F203 0x13989680 0x9CD0A8EE 0xAF264D99 0xC043EFD4 0xF83FDFCF` |
| `lowerzone` | `0x186C51D3` | `0x0A8B072A 0x2D0CCC2D 0x3B4E68B0 0x505892C4 0x5FD331B9 0x821A7647 0x61D93E9C 0x6BA75238 0x7743CD8B 0x9920AD2A 0xA2F2C0CE 0xB4B66455` |
| `handzone` | `0xBA9DBD81` | `0x0A120615 0x1854A29A 0x435CF886 0x51181400 0xEE964F1E 0xFCB5EB5D 0x706B0406 0xA36169F2 0xB6C810BF 0xC7F9B322 0xDD88DE40 0xEBE77AFD` |

Several zones can go in one array. With a collection holding the twelve kits of each of `headzone`, `upperzone` and `lowerzone` plus shoes, an array of `upperzone` and `lowerzone` removed 24 of the 37 items and kept the head zone kits and the shoes.

### The array

The second argument is a script array. The native reads its count at byte `0x08`, the size of one element at `0x10` and the elements from `0x28`; it only uses the first four bytes of each element and skips zeros. An array that a native returns therefore works whatever its element size, as long as it holds the zone hashes. From Lua the simplest array is a `NativeBuffer` laid out that way, as in the example (`Memory.ReadScriptArray` does not recognise such a buffer, the native does). Write a hash above `0x7FFFFFFF` as a negative 32-bit value, which `joaat(name) - (1 << 32)` does.

### Reading the result

`_GET_ELEMENTS_OF_OUTFIT` hides the zone kits from its default listing (argument 0) and returns them with the argument 1, so use 1 to see what was inserted or removed.

### Failure

A collection of -1 is ignored. Nothing is returned.

### Usage in game scripts

The scripts call it twice, once on each of two collections with the same array, when a style flag of a character outfit asks for the zones to be cleared, and with the single hash `headzone` on two collections for one particular outfit (`0x4BDD4939`) so that no head zone kit stays in either.

## Parameters
* **outfitCollection**: The collection handle from `_REQUEST_OUTFIT_COLLECTION`. -1 is ignored.
* **zoneHashes**: A script array whose elements start with a zone hash (`headzone`, `upperzone`, `lowerzone` or `handzone`); zero entries and hashes that are not zones are skipped.

## Examples
Strip the head zone kits from a collection

```lua
local base = joaat('base')
local headKit, shoes = 0x01A3201B, 0xDC09F658

local collection = RequestOutfitCollection()
InsertOutfitCollectionItem(collection, headKit | (base << 32))
InsertOutfitCollectionItem(collection, shoes | (base << 32))

local zones = NativeBuffer(0x30)
zones:WriteInt(0x08, 1)
zones:WriteInt(0x10, 4)
zones:WriteInt(0x28, joaat('headzone') - (1 << 32))
RemoveConflictingOutfitCollectionItems(collection, zones.address)

local out = NativeBuffer(32)
GetElementsOfOutfit(collection, out, 1)
local count, first = Memory.ReadScriptArray(out:ReadInt64(0))
print(('%d item(s) left, first kit 0x%08X'):format(count, Memory.ReadInt(first) & 0xFFFFFFFF))
ReleaseOutfitCollection(collection)
```

## Research
```json
{
 "rva": "0x03E8EF60",
 "calls": 10,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "rejects collection -1 like the outfit-collection natives, copies non-zero hashes of the script array and passes them to 1427ca3e0, the remover _REMOVE_OUTFIT_COLLECTION_ITEM also reaches; scripts call it on two collections with one list | blind second reading: _REMOVE_BULK_OUTFIT_COLLECTION_ITEMS"
}
```
