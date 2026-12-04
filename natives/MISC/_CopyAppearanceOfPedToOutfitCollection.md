---
ns: MISC
aliases: ["_IS_PED_PERSCHAR_OF_TYPE"]
confidence: verified-high
---
## _COPY_APPEARANCE_OF_PED_TO_OUTFIT_COLLECTION

```c
// 0xC4A66B60B1AB2291
BOOL _COPY_APPEARANCE_OF_PED_TO_OUTFIT_COLLECTION(Ped ped, int outfitCollection);
```

Copies a ped's body appearance (head, skin, body shape and the other appearance layers, not the worn clothes) into an outfit collection, replacing what the collection held, and returns true on success.

### What is copied

The collection receives the ped's appearance items only. On the player Lucia that was a few dozen kits, among them her body shape kit `0xE3213548`. The clothes she wears (shoes, tank top, shorts) are not copied: `_COPY_PED_BASE_OUTFIT_TO_COLLECTION` copies those, and `_COPY_PED_OUTFIT_TO_COLLECTION` copies both. The appearance and the base outfit of the same ped never share an item.

### Reading the result

These items are hidden from `_GET_ELEMENTS_OF_OUTFIT` unless its last argument is 1: with 0 it returns false and an empty array, with 1 it returns every item. Each element is 8 bytes, the kit hash in the low 4 bytes and its state in the high 4 bytes.

### Replacement

A copy replaces the content of the collection. Copying the appearance, then the base outfit, into the same collection leaves only the base outfit; copying the appearance twice leaves the same items once.

### Failure

The result is false when the ped does not exist or the collection handle is -1. The collection comes from `_REQUEST_OUTFIT_COLLECTION` and must be given back with `_RELEASE_OUTFIT_COLLECTION`.

### Usage in game scripts

Scripts that need to remember how a character looks fill a collection with this native and store it on the persistent character with `_COPY_OUTFIT_COLLECTION_TO_PERSCHAR_OUTFIT`, usually under the outfit hash `0x3DB5F65A`, right after the base outfit went to the active outfit `0x9D26590D`. Some scripts only do it when `_GET_ELEMENTS_OF_OUTFIT` finds that stored appearance empty.

## Parameters
* **ped**: The ped whose appearance is copied, usually the player or a persistent character's ped.
* **outfitCollection**: Handle of an outfit collection obtained from _REQUEST_OUTFIT_COLLECTION. Its previous content is replaced.

## Return value
true when the appearance was copied, false when the ped or the collection is invalid.

## Examples
Copy the player's appearance into a collection and count its items

```lua
local ped = PlayerPedId()
local collection = RequestOutfitCollection()
local copied = CopyAppearanceOfPedToOutfitCollection(ped, collection)
local buffer = NativeBuffer(32)
GetElementsOfOutfit(collection, buffer, 1)
local count, first, size = Memory.ReadScriptArray(buffer:ReadInt64(0))
print(('copied: %s, %d appearance items'):format(tostring(copied), count or 0))
ReleaseOutfitCollection(collection)
```

## Research
```json
{
 "rva": "0x03E835F0",
 "calls": 50,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "same outfit-copy body as 0x01905CE10F8F2159/0xB50C7619AE6B8700 (validates collection 0x141aab2b0, walks ped appearance layers +0x160/+0x168 and worn items into it) but adds only layers passing the per-layer check; scripts pass _REQUEST_OUTFIT_COLLECTION() | third blind reading agrees: _COPY_OUTFIT_COLLECTION_FROM_PED"
}
```
