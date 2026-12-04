---
ns: MISC
confidence: verified-medium
---
## _COPY_PED_OUTFIT_TO_COLLECTION

```c
// 0xB50C7619AE6B8700
BOOL _COPY_PED_OUTFIT_TO_COLLECTION(Ped ped, int outfitCollection);
```

Copies what a ped wears into an outfit collection you requested, so that its items can be read or edited. Returns true when the copy was made.

### Usage

Scripts call `RequestOutfitCollection` to get a collection handle, copy a ped into it, read or change it (`GetElementsOfOutfit`, `RemoveOutfitCollectionItem`, `InsertOutfitCollectionItem`), then hand it to something that consumes it (for example a persistent character outfit) and finally `ReleaseOutfitCollection`. One script copies the player and removes the `HIGH_HEELS` tagged items from the collection before reusing it.

### What a copy holds

For the player ped (Lucia), the collection held the three worn clothing items: shoes `0xDC09F658`, tank top `0x18CD978D` and shorts `0xDAF6AC13`. The body, head, skin and body shape are part of the base appearance and are not in the collection. `CopyPedBaseOutfitToCollection` gave the same three items for the player, while `CopyAppearanceOfPedToOutfitCollection` gave none.

### Limits

- The collection must come from `RequestOutfitCollection` and be released afterwards.
- The ped must be a character ped; scripts pass the player ped or a ped they obtained from a persistent character.
- Applying a collection back to a ped (`ForceApplyOutfitFromCollectionToPed`) answered true for the player in tests but did not change what the ped wore.

## Parameters
* **ped**: The ped whose worn outfit is copied.
* **outfitCollection**: Handle of an outfit collection obtained from RequestOutfitCollection; it receives the copy.

## Return value
true when the ped's outfit was copied into the collection.

## Examples
Read the items a ped is wearing

```lua
local function readItems(collection)
    local buf = NativeBuffer(64)
    local items = {}
    if (GetElementsOfOutfit(collection, buf, 0)) then
        local count, first, size = Memory.ReadScriptArray(buf:ReadInt64(0))
        for i = 0, (count or 0) - 1 do
            items[#items + 1] = string.unpack('<I4', Memory.ReadBytes(first + i * size, 4))
        end
    end
    return items
end
local ped = PlayerPedId()
local collection = RequestOutfitCollection()
local copied = CopyPedOutfitToCollection(ped, collection)
local items = readItems(collection)
for _, kit in ipairs(items) do
    print(('worn item %08X'):format(kit))
end
ReleaseOutfitCollection(collection)
```

## Research
```json
{
 "rva": "0x03E83710",
 "calls": 17,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "same wrapper as 0x01905CE10F8F2159 but copies every appearance layer and worn item; scripts copy a tagged ped's look into a fresh collection or a perschar outfit handle, then strip tag items (HIGH_HEELS) | blind second reading: _COPY_PED_INVENTORY_ITEMS_TO_OUTFIT_COLLECTION"
}
```
