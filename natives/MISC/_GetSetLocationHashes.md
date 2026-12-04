---
ns: MISC
aliases: ["_GET_SCRIPT_VALUES_FOR_KEY"]
confidence: rage.tools iter1-medium
---
## _GET_SET_LOCATION_HASHES

```c
// 0x5B18E7A46F12F62E
Any _GET_SET_LOCATION_HASHES(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E87AB0",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x03E87AB0->0x143eaf780 looks up key in active location-set manager 0x1498f80a8/b8, returns HashString[] (0xFB9ED3D410EDB0D9); gamemodes.story000.cs:263416 & shared.cs:1122329 iterate results via _TRY_GET_LOCATION_NAME_HASH; fits GET_SCRIPT_TIME_*..GET_SNOW_LEVEL"
}
```
