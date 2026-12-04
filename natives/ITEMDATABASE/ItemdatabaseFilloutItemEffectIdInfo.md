---
ns: ITEMDATABASE
confidence: corroborated
---
## ITEMDATABASE_FILLOUT_ITEM_EFFECT_ID_INFO

```c
// 0xD802E54030D2C9F2
BOOL ITEMDATABASE_FILLOUT_ITEM_EFFECT_ID_INFO(Hash effectKey, Any* info, int unused);
```

Looks up an item effect by its key in the item database and copies its 28-byte record to a buffer. Returns true when the effect exists, false otherwise.

### Where the keys come from
Effect keys are not item keys. Scripts get them as an array of hashes from `_ITEMDATABASE_FILLOUT_ITEM_EFFECT_IDS(itemKey, array, 0)` (the effect list of an item) and then call this native on each element. No literal effect key appears in any script.

### Record layout (read from the handler, not observed in the game)
The buffer receives 28 bytes (7 dwords), and scripts zero it first:

| Offset | Content |
| --- | --- |
| 0x04 | effect type hash. Scripts compare it with 0x923A16FE, 0x0E0EA75B, 0x1D7F9A9E, 0x274FD2E4, 0xCF57BB36, 0x1CD923B0, 0x9440DB87 and 0x283BF6DD to pick a behaviour, or with a value passed by the caller |
| 0x08 | amount (a signed integer; scripts convert it to float, test it for `> 0` or `< 0`) |
| 0x00, 0x0C, 0x10, 0x14, 0x18 | other fields copied from the table entry; the only one scripts use is 0x14 (a float in the stored entry, not read by scripts here); meaning not determined |

When the key is not found the buffer is left untouched and the result is false. The last parameter is always 0 in scripts and the handler never reads it.

### Why it was not run
The handler itself is a lock, a table lookup and a copy, with no use of the running script. But the only way to obtain a real effect key is `_ITEMDATABASE_FILLOUT_ITEM_EFFECT_IDS`, whose handler allocates a script array through the thread-local allocator and registers it; it was judged unsafe to call from a vi-scripting script, and keys were not guessed. So no key was ever tried and the layout above is unverified in the running game.

## Parameters
* **effectKey**: Hash key of an item effect, as found in the array returned by `_ITEMDATABASE_FILLOUT_ITEM_EFFECT_IDS` for an item.
* **info**: Buffer of at least 28 bytes that receives the effect record. Left untouched when the key does not exist.
* **unused**: Always 0 in scripts; the game ignores it.

## Return value
True when the effect exists and the buffer was filled, false otherwise.

## Examples
Check whether an item has an effect of a given type

```lua
local function hasEffectOfType(effectKeys, effectType)
    local info = NativeBuffer(28)
    for _, effectKey in ipairs(effectKeys) do
        if (ItemdatabaseFilloutItemEffectIdInfo(effectKey, info, 0) and info:ReadUInt(4) == effectType) then
            return true
        end
    end
    return false
end
```

## Research
```json
{
 "rva": "0x03E8CDF0",
 "calls": 22,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xCF2D360D27FD1ABF (ITEMDATABASE_FILLOUT_ITEM_EFFECT_ID_INFO)"
}
```
