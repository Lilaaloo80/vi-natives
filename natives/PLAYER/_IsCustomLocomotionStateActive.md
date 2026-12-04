---
ns: PLAYER
aliases: ["_IS_IN_TRAVERSAL_STATE"]
confidence: rage.tools estimate low
---
## _IS_CUSTOM_LOCOMOTION_STATE_ACTIVE

```c
// 0x379D9C2ABBEBA368
BOOL _IS_CUSTOM_LOCOMOTION_STATE_ACTIVE();
```

## Return value

## Research
```json
{
 "rva": "0x04502B20",
 "calls": 13,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: local player ped int property 0xDD068F98 (also read by _IS_PED_DOING_FORCED_ENTRY when on a vehicle) is any of 1..10; criminalfail holsters the gun while true. Twin 0xC7F3 tests 5/6. IsCore..IsDirection order."
}
```
