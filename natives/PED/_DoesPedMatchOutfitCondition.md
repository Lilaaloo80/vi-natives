---
ns: PED
confidence: verified-medium
---
## _DOES_PED_MATCH_OUTFIT_CONDITION

```c
// 0x96E960A6566F49B5
BOOL _DOES_PED_MATCH_OUTFIT_CONDITION(Ped ped, Hash condition);
```

Returns whether a ped's worn items satisfy one of the game's built-in outfit conditions, each identified by a hash and defined as a set of item tags that must or must not be worn.

### Conditions

The game keeps a sorted table of 21 conditions. Each entry is a hash followed by a list of `(tag, rule)` pairs, where the tag is a `pedappearance` tag hash such as `HIGH_HEELS`, `swimwear`, `skirt_long`, `scuba_gear` or `tattoo` (the same tags `_IS_PED_WEARING_ITEM_WITH_TAG` reads), plus some extra range data that has not been decoded.

- A tag with rule `0xFF` is forbidden: while the ped wears an item with that tag the condition is false.
- A tag with rule `1` counts toward the condition when worn; some conditions also have tags with other rules (`2`, `5`, `0xA`, `0xFD`, `0xFE`) that were not isolated.
- A condition hash that is not in the table returns false, as does a null ped.

Example: `0x19E4965A` lists `3859676A` as forbidden and `D7600D60` as counting, and it is true exactly for a ped that wears `D7600D60` and not `3859676A`.

Conditions seen in scripts: `0x434FA23F` (checked with the player and in photo mode), `0xF263EEE5` (several story missions), `0x9D84E0AF`. All three were false for the two playable characters in their normal outfits.

### Player characters

When the ped is a persistent character, the call is forwarded to the persistent character variant of the native.

## Parameters
* **ped**: The ped whose worn items are checked.
* **condition**: Hash of one of the built-in outfit conditions.

## Return value
true when the ped's worn items satisfy the condition, false when they do not or when the condition hash is unknown.

## Examples
Check an outfit condition against the worn item tags

```lua
local ped = PlayerPedId()
local pedAppearance = joaat('pedappearance')
local matches = DoesPedMatchOutfitCondition(ped, 0x19E4965A)
local wearsRequired = IsPedWearingItemWithTag(ped, pedAppearance, 0xD7600D60)
local wearsForbidden = IsPedWearingItemWithTag(ped, pedAppearance, 0x3859676A)
print(matches, wearsRequired and not wearsForbidden)
```

## Research
```json
{
 "rva": "0x03E83DB0",
 "calls": 19,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(ped, hash)->BOOL: binary-searches the 0x30-byte condition table 0x14AB569E0 and counts the ped's worn kit items against it; ped twin of 0x99AD (same table). Scripts test 0xF263EEE5/0x434FA23F on player peds. Sorts _DOES_OUTFIT_EXIST < x < 0x99AD."
}
```
