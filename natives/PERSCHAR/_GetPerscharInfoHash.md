---
ns: PERSCHAR
aliases: ["VI_GET_PERSCHAR_CHARACTER_HASH"]
confidence: verified-medium
---
## _GET_PERSCHAR_INFO_HASH

```c
// 0xE14D40F7F7B2B95D
int _GET_PERSCHAR_INFO_HASH(Entity perschar);
```

Returns the id hash of a persistent character, for example the joaat hash of 'player_lucia' or 'player_jason', or 0 for a null or unknown handle.

### Notes

The argument is a persistent-character handle, as returned by `_GET_PERSCHAR_INDEX_FROM_PED_INDEX` or `_QUERY_PERSCHAR_INDEX_FROM_HASH`; it is the inverse of the second. The value is a 32-bit hash returned as a signed `int`: Lucia's `joaat('player_lucia')` is 3495461279 and reads as -799506017 in Lua, so mask with `& 0xFFFFFFFF` before comparing it with `joaat`. Jason's (`joaat('player_jason')`, 120274932) is positive and needs no mask.

The handler reads the first dword of a record held by the character; a handle that does not resolve gives 0.

### Uncertain

Only the two protagonist characters and the null entity were tried.

## Parameters
* **perschar**: A persistent-character handle, from _GET_PERSCHAR_INDEX_FROM_PED_INDEX or _QUERY_PERSCHAR_INDEX_FROM_HASH; nil is the null entity.

## Return value
The 32-bit id hash of the character as a signed int, or 0 when the handle is null or unknown.

## Examples
Tell whether the player is Lucia

```lua
local perschar = GetPerscharIndexFromPedIndex(PlayerPedId())
local isLucia = GetPerscharInfoHash(perschar) & 0xFFFFFFFF == joaat('player_lucia')
print(isLucia and 'The player ped is Lucia' or 'Another protagonist')
```

## Research
```json
{
 "rva": "0x04BCDE10",
 "calls": 10410,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "resolves the perschar handle (FUN_140445600) and returns the first dword of *(pc+0x50); 10410 calls as X(_GET_PERSCHAR_INDEX_FROM_PED_INDEX(ped))==0x072B3FF4, the protagonist hash also passed to 0xCFF4391AEED220A9; handler between _GET_PERSCHAR_INDEX_FROM_PED_INDEX and _GET_PERSCHAR_MODEL_NAME",
 "scripthook_vi_guess": "VI_GET_PERSCHAR_CHARACTER_HASH",
 "scripthook_vi_confidence": "verified-descriptive"
}
```
