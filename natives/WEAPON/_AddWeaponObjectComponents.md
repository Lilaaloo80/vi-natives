---
ns: WEAPON
aliases: ["_ADD_VEHICLE_VARIATION_HASHES"]
confidence: rage.tools exe-ghidra-medium
---
## _ADD_WEAPON_OBJECT_COMPONENTS

```c
// 0x7EB4D8252084C7E1
BOOL _ADD_WEAPON_OBJECT_COMPONENTS(Object weaponObject, Any components);
```

## Parameters
* **weaponObject**:
* **components**:

## Return value

## Research
```json
{
 "rva": "0x04A7E7C0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(weapon object, component array) -> bool: object component 144f39fd0, each element resolved through item table 14a922f88 into a 0x28-entry list applied by 143b16cb0, shared only with _REMOVE_WEAPON_OBJECT_COMPONENT(S); shared.cs calls it right after _REMOVE_WEAPON_OBJECT_COMPONENTS"
}
```
