---
ns: MISC
confidence: verified-high
---
## _GET_ELEMENTS_OF_OUTFIT

```c
// 0x279EBA5C6B88DD2F
BOOL _GET_ELEMENTS_OF_OUTFIT(int outfit, Any outArray, int flags);
```

Reads the kits held by an outfit collection into a script array and returns whether it found any.

The collection handle is the one a script gets from `_REQUEST_OUTFIT_COLLECTION` or `_GET_HANDLE_OF_PERSCHAR_OUTFIT`. The second argument receives a pointer to a script array: write it to a `NativeBuffer` of at least 24 bytes (scripts use a three-cell value) and read the array address from the first 8 bytes.

### Reading the result

`Memory.ReadScriptArray(buffer:ReadInt64(0))` gives the count, the address of the first element and the size of one element, which is 8. Each element is two 32-bit values: the kit hash, then a second hash that is the state of that kit in the outfit (the `base` hash `0x44E21C90` for some kits, other hashes for others). Scripts that loop over the items with `foreach` get the first value; the whole element is what `_INSERT_OUTFIT_COLLECTION_ITEM` takes back. The array belongs to the scripts' memory and is reclaimed after the next `Wait`, so read it in the tick of the call.

### Flags

Bit 0 of `flags` decides whether the game's own filter is applied. With `0`, kits the filter rejects are left out; with `1`, every kit is copied. For Lucia's `0x3DB5F65A` outfit, which holds her body kits (it includes her body shape kit `0xE3213548`), `0` returns `false` and no array while `1` returns 36 kits. An outfit made only of worn clothes gives the same result with both values.

### Result

The native returns `true` when the array holds at least one kit, and `false` for an empty collection or an outfit whose kits are all filtered out. In the `false` cases the array address is not written. Handle `-1` is refused by the game's code and also gives `false`.

### Typical use

Scripts feed it a handle from `_GET_HANDLE_OF_PERSCHAR_OUTFIT(perschar, outfit)` with the hash from `_GET_ACTIVE_PERSCHAR_OUTFIT_HASH` to list what a character wears, or a collection filled with `_COPY_PED_OUTFIT_TO_COLLECTION`, then copy the kits into another collection with `_INSERT_OUTFIT_COLLECTION_ITEM`.

### Buffer size

The second argument receives a three-cell value (24 bytes), not a single pointer. A `NativeBuffer` smaller than 24 bytes is overrun: the game keeps running for a few seconds, then crashes. With 32 bytes, thirty reads in a row leave the game running, and the listing is complete.

## Parameters
* **outfit**: Handle of an outfit collection, from `_REQUEST_OUTFIT_COLLECTION` or `_GET_HANDLE_OF_PERSCHAR_OUTFIT`.
* **outArray**: Receives the address of a script array of 8-byte elements (kit hash and state hash). Pass a `NativeBuffer` of at least 24 bytes.
* **flags**: Bit 0: 1 copies every kit of the outfit, 0 leaves out the kits the game's filter rejects.

## Return value
`true` if the array holds at least one kit, `false` otherwise.

## Examples
List the kits a character wears, and the kits of the base outfit

```lua
local function listKits(outfit, flags)
    local out = NativeBuffer(32)
    local found = GetElementsOfOutfit(outfit, out, flags)
    local kits = {}
    if (not found) then
        return kits
    end
    local count, first, size = Memory.ReadScriptArray(out:ReadInt64(0))
    for index = 0, (count or 0) - 1 do
        kits[#kits + 1] = Memory.ReadUInt(first + index * size)
    end
    return kits
end

local perschar = GetPerscharInfoHash(GetPerscharIndexFromPedIndex(PlayerPedId()))
local worn = GetHandleOfPerscharOutfit(perschar, GetActivePerscharOutfitHash(perschar, true))
local base = GetHandleOfPerscharOutfit(perschar, 0x3DB5F65A)

for _, kit in ipairs(listKits(worn, 0)) do
    print(('worn: 0x%08X'):format(kit))
end
print(('base outfit: %d kits with flags 0, %d with flags 1'):format(#listKits(base, 0), #listKits(base, 1)))
```

## Research
```json
{
 "rva": "0x03E85370",
 "calls": 111,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(collection handle, out managed array, flags) -> bool: FUN_141143140 resolves the handle in the outfit collection pool (lock DAT_147895ab8), copies its 8-byte item entries into a new script array (skipping items FUN_1411d6060 rejects unless flag 1), counts them by item category into the array header, returns non-empty; scripts feed it _0x0E21(perschar, outfit) and loop the items; after GET_CRIME_D"
}
```
