---
ns: MISC
aliases: ["_IS_MANAGED_ARCHETYPE"]
confidence: verified-medium
---
## _IS_KIT_MANAGED

```c
// 0xF56CB563EE229030
BOOL _IS_KIT_MANAGED(int kit);
```

Tells whether a kit is managed by the game: the kits that make up the character's body (head, eyes, teeth, hands, hair, body shape) rather than clothes that can be put on or taken off.

### What is managed
In a test, all 37 kits of Lucia that are not clothes were managed (eyes, head, teeth, hands, feet, brows, lashes, body hair, toenails, hair, the body shape override and the other base-body kits), while her shoes (0xDC09F658), tank top (0x18CD978D) and shorts (0xDAF6AC13) were not. Of Jason's 39 kits only his two clothes (0x3266B406 and 0x99D82B84) were not managed. A hat (0xC90A98EF), the kit 0xBB240803, an outfit hash (0xAE903C7C) and a persistent character name all return false, as do an unknown hash, 0 and -1.

### Use
Scripts that copy the kits of a named outfit into a collection skip the managed ones: `if (!IsKitManaged(kit) && DoesKitExist(0, kit)) InsertOutfitCollectionItem(collection, kit)`. A managed kit that is inserted anyway is accepted, but it stays hidden from `GetElementsOfOutfit` unless its last argument is 1.

It only reads; it has no side effect.

## Parameters
* **kit**: Hash of the kit to test.

## Return value
True when the kit is a managed (body) kit; false for clothes, unknown kits and other hashes.

## Examples
Tell the body kits of a character from its clothes

```lua
local kits = { 0xDC09F658, 0x18CD978D, 0x144E6EE3, 0xE3213548 }
for _, kit in ipairs(kits) do
    print(('0x%08X managed: %s'):format(kit, tostring(IsKitManaged(kit))))
end
```

## Research
```json
{
 "rva": "0x03E8BF10",
 "calls": 12,
 "arg_cells": 1,
 "return_cells": 1,
 "estimate": "MISC::_IS_KIT_MANAGED",
 "estimate_confidence": "low",
 "estimate_evidence": "(kit hash) -> registry lookup (shared with _DOES_KIT_EXIST), its +0x18 key binary-searched in the 40-byte table 0x14ab567f8, returns entry byte +0x20; scripts skip such kits when copying included kits into outfits"
}
```
