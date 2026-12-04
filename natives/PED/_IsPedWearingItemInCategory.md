---
ns: PED
confidence: verified-medium
---
## _IS_PED_WEARING_ITEM_IN_CATEGORY

```c
// 0xEF6490AA6C162BBA
BOOL _IS_PED_WEARING_ITEM_IN_CATEGORY(Ped ped, int categoryHash);
```

Returns true when the ped currently wears an item of the given item category, such as gloves, sunglasses or a tattoo.

### Categories

The category is the hash of a lowercase name (`joaat('gloves')`). The game keeps one table of the 71 categories it knows, each with a bit number from 0 to 70, and every ped's appearance holds a bit mask with one bit per category, set while the ped wears an item of that category. The native looks the hash up in the table and reads that bit.

Names matched in the game's table: `tattoo` (bit 28), `sunglasses` (38), `gloves` (42), `piercings` (10), `body_armor` (58) and `swimwear` (52). The other hashes of the table are not named yet, among them 0x00636E10 (bit 48), 0xBA97187D (bit 34) and 0xE960D617 (bit 66).

A hash that is not in the table (including 0) returns false, as does the null entity or an entity that is not a ped.

### What a ped wears

The low bits (0 to 22) are set for items every character wears as part of the body. In a running game Lucia had 22 of them and Jason 17, plus bits 24, 27, 28, 29 and 30 that only Jason had (the tattoo is bit 28). Neither wore gloves, sunglasses, swimwear or body armor.

### How scripts use it

Scripts test the player or the partner against a fixed category: 0x00636E10 on the female character before a collection flag is set, 0xA4DDCF46 around areas, and variants of bandanas and hats (the base, lowered or raised version is chosen by it). Some of the hashes scripts pass, such as 0x9C5D9C90, are not in the table of this build and always give false.

### Listing the table

With `Memory`, the table starts at game base + 0x90972AC: a 32-bit capacity, a 32-bit count, then entries of 8 bytes (hash, bit number) from offset 8, with 0 for an empty slot.

## Parameters
* **ped**: The ped to test.
* **categoryHash**: Hash of the item category name, for example joaat('gloves'). A hash that is not one of the game's 71 categories gives false.

## Return value
true when the ped wears an item of that category, false otherwise (also for an unknown category).

## Examples
Check whether the player wears gloves or sunglasses

```lua
local ped = PlayerPedId()
local wearingGloves = IsPedWearingItemInCategory(ped, joaat('gloves'))
local wearingSunglasses = IsPedWearingItemInCategory(ped, joaat('sunglasses'))
print(wearingGloves, wearingSunglasses)
```

## Research
```json
{
 "rva": "0x03E8C160",
 "calls": 19,
 "arg_cells": 3,
 "return_cells": 1,
 "estimate": "PED::_IS_PED_WEARING_ITEM_IN_CATEGORY",
 "estimate_confidence": "low",
 "estimate_evidence": "(ped, hash): appearance component through 1402255d0 looks the hash up in the global set 0x1490972ac and tests the ped's worn items; scripts pick bandana/hat variants (base/Down/raised) by it"
}
```
