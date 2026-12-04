---
ns: WEAPON
confidence: rage.tools exe-ghidra
---
## _SET_FLASHLIGHT_ON_WEAPON_OBJECT

```c
// 0xF293FF178DF6CD4B
void _SET_FLASHLIGHT_ON_WEAPON_OBJECT(Object weaponObject, BOOL toggle);
```

## Parameters
* **weaponObject**:
* **toggle**:

## Research
```json
{
 "rva": "0x04A8F6D0",
 "calls": 38,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(object,bool): weapon component of the object, extension 0x0A370096, bit 0 of +0x2c = bool (bit 6 marks a change); scripts pass GET_CURRENT_PED_WEAPON_ENTITY_INDEX and switch it off after _IS_FLASHLIGHT_ON_WEAPON_OBJECT is true."
}
```
