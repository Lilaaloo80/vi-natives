---
ns: MISC
confidence: verified-high
---
## _DOES_KIT_EXIST

```c
// 0xE1E167B6AC1CD34E
BOOL _DOES_KIT_EXIST(int database, int kitHash);
```

Tells whether a kit with the given hash is defined in the game's kit table. Returns false for outfit hashes and for hashes the game does not know.

### Kits versus outfits

A kit is one piece of appearance: a head, a pair of shoes, a body shape. An outfit is a group of kits. Scripts walk the `IncludedKit` list returned by `GetIncludedKitsForModel` and call this native on each item: an item that exists as a kit is added to a collection, while an item that exists as an outfit (`DoesOutfitExist`) is expanded again.

### Behaviour

- The first argument is a database index. Scripts always pass `0`; any other value (such as `1`) found nothing in the game.
- Kits a character really wears, including body shape kits such as the `bodyshapeoverride` kit of the player, exist.
- Read-only: nothing is loaded or created.

## Parameters
* **database**: Index of the kit database to search. Scripts always pass 0.
* **kitHash**: Hash of the kit to look for.

## Return value
true when the kit exists in the database, false otherwise.

## Examples
List the real kits inside an outfit

```lua
local iModel = GetEntityModel(PlayerPedId())
local buf = NativeBuffer(64)
local tKits = {}
if (GetIncludedKitsForModel(0x8806044F, iModel, buf)) then
    local count, first, size = Memory.ReadScriptArray(buf:ReadInt64(0))
    for i = 0, (count or 0) - 1 do
        local item = string.unpack('<I4', Memory.ReadBytes(first + i * size, 4))
        if (DoesKitExist(0, item)) then
            tKits[#tKits + 1] = item
        end
    end
end
print(('%d real kit(s) in the outfit'):format(#tKits))
```

## Research
```json
{
 "rva": "0x03E83CF0",
 "calls": 18,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(byte db, hash) -> 140065fb0 lookup in table DAT_14ab566c0 + db*0x30 (0x58-byte records) != 0; scripts call (0, hash) on each IncludedKit hash returned by 0x417D; same manager 145c7c9d0 holds the outfit tables; the noun kit comes from the word-search type names ItemKitData/IncludedKit"
}
```
