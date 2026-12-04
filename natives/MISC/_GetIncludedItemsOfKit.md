---
ns: MISC
aliases: ["_GET_HELD_ITEMS_FOR_GUID"]
confidence: verified-medium
---
## _GET_INCLUDED_ITEMS_OF_KIT

```c
// 0xD2FA4DD15D9B71AD
BOOL _GET_INCLUDED_ITEMS_OF_KIT(Any item, Any* includedItems);
```

Writes the list of hashes attached to a kit item's state record (its included items) as an array, and returns false when the record has no such list.

### Item argument

The first argument is a packed kit item: the kit hash in the low 32 bits and a non-zero state hash (usually `joaat('base')`) in the high 32 bits. A plain kit hash (state 0), 0 and an unknown kit return `false`.

### Output

The pointer receives a script array of 4-byte hashes. Read it with `Memory.ReadScriptArray(out:ReadInt64(0))` in the same tick, as the array lives in the game's script memory and is reclaimed soon after.

### Results seen

Most kits have no list. Among the 40 kits of the player character only a pair of shorts (kit `0xDAF6AC13`) returned one, with two hashes (`0x6E40CCF6`, `0xC2FE1439`); eyes, teeth, brows, hair, shoes, tank top and body shape kits returned `false`. The two hashes are not kits: `_DOES_KIT_EXIST` is false for both and no ped wears them as a kit.

The only script that calls it handles the hair kit of the player: it walks the returned hashes and sets a flag when one equals `0x86975F2F`.

The game looks the list up on the kit's record by the state hash and falls back to the kit's own entry when the state has none; the call reads data only.

## Parameters
* **item**: Packed kit item: kit hash in the low 32 bits, state hash (any non-zero hash, usually joaat('base')) in the high 32 bits.
* **includedItems**: Pointer to a buffer that receives the script array of 4-byte hashes.

## Return value
true when the kit record has a non-empty list; the hashes are then written to the output array. false otherwise.

## Examples
Read the included items of a kit

```lua
local item = (joaat('base') << 32) | 0xDAF6AC13
local out = NativeBuffer(16)
if GetIncludedItemsOfKit(item, out) then
    local count, hashes, size = Memory.ReadScriptArray(out:ReadInt64(0))
    for i = 0, count - 1 do
        print(('included 0x%08X'):format(Memory.ReadUInt(hashes + i * size)))
    end
end
```

## Research
```json
{
 "rva": "0x03E85B60",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "estimate": "MISC::_GET_INCLUDED_ITEMS_OF_KIT",
 "estimate_confidence": "low",
 "estimate_evidence": "(packed kit id, &HashString[]) -> bool: 143e49430 finds the kit record (stride 0xb8) and copies its +0x48 hash list into the script array; the one caller (case hair) loops the result. Noun guessed."
}
```
