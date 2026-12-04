---
ns: PERSCHAR
aliases: ["VI_GET_PERSISTENT_CHARACTER"]
confidence: verified-medium
---
## _QUERY_PERSCHAR_INDEX_FROM_HASH

```c
// 0xCFF4391AEED220A9
Entity _QUERY_PERSCHAR_INDEX_FROM_HASH(Hash characterHash);
```

Looks up a persistent character (the game's long-lived named characters, such as the two protagonists) by the hash of its id and returns its handle, or the null entity when there is none.

### Notes

The argument is the `joaat` hash of the character id: scripts pass `Hash("player_lucia")` and `Hash("player_jason")` (in Lua a plain string is hashed for you). The result is a two-cell handle that other PERSCHAR natives take: `_GET_PERSCHAR_PED_INDEX` turns it into the character's ped, `_GET_PERSCHAR_INFO_HASH` gives the id hash back, and it is the same handle `_GET_PERSCHAR_INDEX_FROM_PED_INDEX` returns for the ped that is currently the player.

The two protagonists give two distinct handles. A script that gets the null entity for a character it expects creates it with `_CREATE_PERSISTENT_CHARACTER` (0x0427FF14.cs:375-380).

The handler takes the game's native lock and needs no mission script; it ran from a test with no script of its own.

### Uncertain

An unknown hash (12345, 0) gave the null entity in an earlier test; it was not repeated here. A reading of the handler suggests that, for a character that is not found, the game may ask for it over the network; no such effect was seen.

## Parameters
* **characterHash**: The joaat hash of the persistent character's id, for example the hash of 'player_lucia' or 'player_jason'.

## Return value
The handle of the persistent character, or the null entity if the game has no character with that id.

## Examples
Tell which protagonist the player is

```lua
local ped = PlayerPedId()
local current = GetPerscharIndexFromPedIndex(ped)
local lucia = QueryPerscharIndexFromHash('player_lucia')
local jason = QueryPerscharIndexFromHash('player_jason')
if current == lucia then
    print('The player ped is Lucia')
elseif current == jason then
    print('The player ped is Jason')
end
```

## Research
```json
{
 "rva": "0x04BD3B00",
 "calls": 12118,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "(hash)->2-cell perschar: FUN_144be5c70 looks the id hash up (thunk_FUN_145168730) and fills a perschar handle (FUN_140445690), else requests it over the network; scripts pass protagonist ids 0xD058819F/0x072B3FF4 and feed the result to _GET_PERSCHAR_PED_INDEX/_FORCE_DESPAWN_PERSCHAR; _0xE14D40F7 is its inverse (perschar->id hash); verb word guessed",
 "scripthook_vi_guess": "VI_GET_PERSISTENT_CHARACTER",
 "scripthook_vi_confidence": "verified-descriptive"
}
```
