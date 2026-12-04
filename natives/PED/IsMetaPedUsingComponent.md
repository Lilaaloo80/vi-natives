---
ns: PED
confidence: verified-high
---
## IS_META_PED_USING_COMPONENT

```c
// 0xB9548C32BD16DC09
BOOL IS_META_PED_USING_COMPONENT(Ped ped, int kitHash);
```

Returns true when the ped's look currently uses the given kit (a clothing item or body-shape kit, identified by its hash), false otherwise. It only reads.

Scripts use it to ask whether the player wears a particular item before reacting to it; the hash is usually picked per character (one for Jason, one for Lucia) and skipped when it is 0.

### Behaviour

- The second argument is a kit hash. A kit that the ped's look contains returns true; any other value, including 0 and kits that belong only to the other playable character, returns false.
- On Lucia, her shoes, tank top, shorts and her `bodyshapeoverride` kit all returned true, and a hat she does not wear returned false.
- The check does not change the ped.

## Parameters
* **ped**: The ped to inspect; the player ped works.
* **kitHash**: Hash of the kit to look for in the ped's current appearance.

## Return value
true if the ped's current look uses the kit, false if not.

## Examples
Check what Lucia is wearing

```lua
local ped = PlayerPedId()
local shorts = 0xDAF6AC13
local hat = 0xC90A98EF
local wearingShorts = IsMetaPedUsingComponent(ped, shorts)
local wearingHat = IsMetaPedUsingComponent(ped, hat)
print(('Shorts: %s, hat: %s'):format(tostring(wearingShorts), tostring(wearingHat)))
```

## Research
```json
{
 "rva": "0x03E8BF70",
 "calls": 212,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(ped, item hash) -> bool: CPed -> item database lookups (thunk_FUN_143e22fc0 / FUN_143e24460), then the appearance component (FUN_1450a16e0) list +0x2c4 / +0x2c8 (FUN_143997fc0) or FUN_1408746b0 finds the item: true when the ped's look uses it; RDR2 name of the same (Ped, Hash) shape, not taken, between IS_ITEMSET_VALID and IS_POSITION_OCCUPIED; IS_META_PED_OUTFIT_EQUIPPED takes an outfit, not an "
}
```
