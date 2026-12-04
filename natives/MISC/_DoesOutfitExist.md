---
ns: MISC
confidence: verified-high
---
## _DOES_OUTFIT_EXIST

```c
// 0x28E82D6395957260
BOOL _DOES_OUTFIT_EXIST(int database, int outfitHash);
```

Tells whether an outfit with the given hash is defined in the game's outfit table. Returns false for kit hashes and for hashes the game does not know.

### Outfits versus kits

An outfit is a named group of kits. Scripts call this native on every item of an `IncludedKit` list (from `GetIncludedKitsForModel`) to tell a nested outfit, which they expand again, from a plain kit, which they add to a collection. Use `DoesKitExist` for the kit side; a hash is never both.

### Behaviour

- The first argument is a database index. Scripts always pass `0`; any other value (such as `1`) found nothing in the game.
- Hashes read from `GetActivePerscharOutfitHash` (such as `0x9D26590D`) are outfits of a persistent character, not entries of this table, so they return false. The function also sign-extends its hash: mask with `0xFFFFFFFF` before reusing it.
- Read-only: nothing is loaded or created.

## Parameters
* **database**: Index of the outfit database to search. Scripts always pass 0.
* **outfitHash**: Hash of the outfit to look for.

## Return value
true when the outfit exists in the database, false otherwise.

## Examples
Expand an outfit and classify what it contains

```lua
local sOutfit = 0x8806044F
local iModel = GetEntityModel(PlayerPedId())
local buf = NativeBuffer(64)
if (DoesOutfitExist(0, sOutfit) and GetIncludedKitsForModel(sOutfit, iModel, buf)) then
    local count, first, size = Memory.ReadScriptArray(buf:ReadInt64(0))
    for i = 0, (count or 0) - 1 do
        local item = string.unpack('<I4', Memory.ReadBytes(first + i * size, 4))
        local sKind = DoesKitExist(0, item) and 'kit' or (DoesOutfitExist(0, item) and 'outfit' or 'unknown')
        print(('%08X is a %s'):format(item, sKind))
    end
end
```

## Research
```json
{
 "rva": "0x03E83D50",
 "calls": 21,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(byte db, hash) -> 1406d2a80 lookup in table DAT_14ab56730 + db*0x30 != 0; the same table (via 143e479a0) feeds 0x417D's IncludedKit[] list, and call sites test it before building IncludedKit arrays; sorts after _DOES_KIT_EXIST as handler order requires"
}
```
