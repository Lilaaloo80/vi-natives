---
ns: PED
aliases: ["_UNEQUIP_PED_ITEM", "_UNREGISTER_PED_HASH_ENTRY"]
confidence: rage.tools iter1-high
---
## _UNREGISTER_PED_EVENT_CALLBACK

```c
// 0xA695E3A53E47CFC5
void _UNREGISTER_PED_EVENT_CALLBACK(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BDC9D0",
 "calls": 26,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04BDC9D0->0x04BDDA40 locks 0x147895A30 and removes eventType entry for ped from hash map 0x147895A48; shares all 6 globals (exclusively) and 0x01A0C9A0 with PED::_REGISTER_PED_EVENT_CALLBACK; sorts between _UNREGISTER_ENTITY_WITH_PED and _UNRESERVE_AMBIENT_PEDS."
}
```
