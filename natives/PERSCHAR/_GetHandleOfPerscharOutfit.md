---
ns: PERSCHAR
confidence: verified-medium
---
## _GET_HANDLE_OF_PERSCHAR_OUTFIT

```c
// 0x0E21C2761D0FB0EB
int _GET_HANDLE_OF_PERSCHAR_OUTFIT(Hash perschar, Hash outfit);
```

Returns the handle of the outfit collection a persistent character stores under a given outfit hash, or 0xFFFF when the character has none under that hash.

The handle opens the collection in natives that read outfit collections, such as `_GET_ELEMENTS_OF_OUTFIT`, `_COPY_OUTFIT_COLLECTION_TO_PERSCHAR_OUTFIT` or `_REMOVE_OUTFIT_COLLECTION_ITEM`.

### Not found
When the outfit hash is 0 or unknown, or the character is unknown, the result is `0xFFFF` (65535), not -1: test for that value.

### Handles
The handle is stable between calls for the same character and outfit. For the worn outfit (`_GET_ACTIVE_PERSCHAR_OUTFIT_HASH`, `0x9D26590D` for both Lucia and Jason) the handle of Lucia was `0x10033` and the one of Jason `0x10012`. Scripts pass `joaat('player_lucia')` or `joaat('player_jason')` and the outfit hash the outfit is stored under.

### Reading the outfit
`_GET_ELEMENTS_OF_OUTFIT(handle, buffer, 0)` writes a script array of 8-byte elements, kit hash in the low 4 bytes and state in the high 4 bytes. Lucia's worn outfit holds three kits: `0xDC09F658` (shoes), `0x18CD978D` (tank top) and `0xDAF6AC13` (shorts).

## Parameters
* **perschar**: Hash of the persistent character, such as joaat('player_lucia').
* **outfit**: Hash under which the character stores the outfit, such as the value returned by _GET_ACTIVE_PERSCHAR_OUTFIT_HASH.

## Return value
The handle of the outfit collection, or 0xFFFF (65535) when the character has no outfit stored under that hash.

## Examples
List the kits of the outfit Lucia wears

```lua
local lucia = joaat('player_lucia')
local outfit = GetActivePerscharOutfitHash(lucia, false)
local handle = GetHandleOfPerscharOutfit(lucia, outfit)
local buffer = NativeBuffer(64)
if (handle ~= 0xFFFF and GetElementsOfOutfit(handle, buffer, 0)) then
    local count, first, size = Memory.ReadScriptArray(buffer:ReadInt64(0))
    for index = 0, count - 1 do
        print(('0x%08X'):format(Memory.ReadUInt(first + index * size)))
    end
end
```

## Research
```json
{
 "rva": "0x03E85A00",
 "calls": 143,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(perschar hash, outfit hash) -> int: 141143180 checks the outfit key list (142778150, shared with _SET_HANDLE_OF_PERSCHAR_OUTFIT) and binary-searches the perschar record's (key,value) pairs; 143 call sites.",
 "estimate": "PERSCHAR::_GET_HANDLE_OF_PERSCHAR_OUTFIT",
 "estimate_confidence": "medium",
 "estimate_evidence": "order-audit: after GET_HASH_OF_GUID; (perschar hash, outfit hash) -> int: FUN_141143180 checks the outfit key list (FUN_142778150) and the perschar, then binary searches the perschar record's (key, value) array and returns the value, else DAT_1498f7828 (scripts test != -1); the value is a handle of the outfit collection pool read by 0x279E and 0x7022; between GET_GROUND_Z_AND_NORMAL_FOR_3D_COORD a"
}
```
