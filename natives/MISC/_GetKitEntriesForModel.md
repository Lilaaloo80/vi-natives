---
ns: MISC
aliases: ["_GET_KIT_COLLECTIONS_FOR_MODEL"]
confidence: verified-descriptive
---
## _GET_KIT_ENTRIES_FOR_MODEL

```c
// 0xE8BF3A800EA89901
Any _GET_KIT_ENTRIES_FOR_MODEL(Any model);
```

Takes a ped model hash and returns a script array of 8-byte entries (two hashes each) that the game keeps for that model; it was empty for every model tried.

### Reading the result

The return value is the address of a script array. Read it in the same tick with `Memory.ReadScriptArray(result)`; each entry is two 32-bit hashes. Scripts walk it with the pair's second hash matched against a value derived from the character's persistent info hash, and take the first hash of the matching entry as the character's look.

### Observed

For the model of the player character, the model of the partner character, and two other model hashes, the array was valid but had zero entries, so the entry contents were never observed. The values scripts pass are always the model of the player ped.

## Parameters
* **model**: The hash of the ped model to look up, as returned by GetEntityModel.

## Return value
A script array of two-hash entries for the model; empty in every case tried.

## Examples
List the kit entries of the player model

```lua
local model = GetEntityModel(PlayerPedId())
local entries = GetKitEntriesForModel(model)
local count, first, size = Memory.ReadScriptArray(entries)
print(('The player model has %d kit entries'):format(count or 0))
for i = 0, (count or 0) - 1 do
    local entry = first + i * size
    print(('0x%08X 0x%08X'):format(Memory.ReadUInt(entry), Memory.ReadUInt(entry + 4)))
end
```

## Research
```json
{
 "rva": "0x03E86340",
 "calls": 12,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: model -> script array (class 0x5997E5F56D5B68C6) of {hash, hash, flag} copied from the model's outfit/kit table that _REQUEST_OUTFIT_FROM_MODEL uses; called with GET_ENTITY_MODEL(PLAYER_PED_ID). Between _GET_KIT_CATEGORY and _GET_KIT_PROPERTY_VALUES."
}
```
