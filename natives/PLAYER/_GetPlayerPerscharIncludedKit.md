---
ns: PLAYER
aliases: ["_GET_PLAYER_CHARACTER_WEAPON_ITEM_INFO"]
confidence: rage.tools estimate low
---
## _GET_PLAYER_PERSCHAR_INCLUDED_KIT

```c
// 0xB6A912351184D06A
BOOL _GET_PLAYER_PERSCHAR_INCLUDED_KIT(Hash perschar, Any* savedKit, Any* categoryKit, Any* extra);
```

Reads the kit the game has saved for a persistent character (Lucia or Jason). It returns true and fills the three outputs when a saved kit exists, otherwise false and leaves them at zero, which is what it did for both characters in a normal session.

### What it does

The game keeps one record per persistent character. The native looks the character up by hash. It returns `false` when the record has no saved kit (a 64-bit value kept in the record that scripts fill in through their own flow, not through a native a vi-scripting script can call). Otherwise it copies that saved value to the first output, looks through the character's included kits for the one whose kit category is `0xA9B16C2E`, copies that entry to the second output, and writes to the third output a count obtained from the character's kit data minus a second value stored in the record. The result is `true` only when such a kit entry was found.

### Outputs

The first two outputs are 8-byte included-kit values: the low 32 bits are a kit hash that `_DOES_KIT_EXIST` accepts, and scripts pass the first one straight into an `IncludedKit[]` or compare it with the kits of a model. The meaning of the third output is not established. When the result is `false` the first two outputs are set to zero and the third is not written, so read the outputs only after a `true` result.

### Observed state

In a normal session, with Lucia as the player, the call returned `false` for `player_lucia`, for `player_jason` and for the player's current character hash, and both outputs were 0. The saved kit is set up only in some story sequences (a script that applies Lucia's outfit in a cutscene reads it right after), so a successful result could not be produced on demand.

### Safety

The call only reads. An unknown character hash returns `false`.

## Parameters
* **perschar**: Hash of the persistent character, such as `player_lucia` or `player_jason`, or the hash returned by `_GET_PLAYER_CHARACTER_HASH`.
* **savedKit**: Output. The 8-byte included-kit value saved for the character; the low 32 bits are a kit hash. Zero when the result is false.
* **categoryKit**: Output. The 8-byte included-kit entry of the character whose kit category is 0xA9B16C2E, which scripts use as the kit and variation of an outfit item. Zero when the result is false.
* **extra**: Output. A count derived from the character's kit data; scripts keep it without testing it. Left untouched when the result is false.

## Return value
True when the character has a saved kit and a kit of category 0xA9B16C2E was found, otherwise false.

## Examples
Read the saved kit of Lucia when there is one

```lua
local found, savedKit, categoryKit = GetPlayerPerscharIncludedKit('player_lucia', nil, nil, nil)
if found then
    print(('saved kit %08X'):format(savedKit:ReadInt(0) & 0xFFFFFFFF))
else
    print('Lucia has no saved kit')
end
```

## Research
```json
{
 "rva": "0x03E86E00",
 "calls": 6,
 "arg_cells": 4,
 "return_cells": 1,
 "estimate": "PLAYER::_GET_PLAYER_PERSCHAR_INCLUDED_KIT",
 "estimate_confidence": "low",
 "estimate_evidence": "(character hash e.g. player_lucia, 3 outs) -> bool: walks the character's kit list for one whose +0x18 is 0xA9B16C2E and writes it to out1; scripts wrap out1 into IncludedKit[] beside _GET_INCLUDED_KITS_FOR_MODEL."
}
```
