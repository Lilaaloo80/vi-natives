---
ns: MISC
aliases: ["_IS_HASH_REQUEST_ACTIVE"]
confidence: rage.tools iter2-medium
---
## _IS_ENVIRONMENT_PRESET_LOADED

```c
// 0x53E6F24E5FE3AEE7
BOOL _IS_ENVIRONMENT_PRESET_LOADED(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8BC50",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Looks the hash up in the map of the environment preset singleton (shared with SET_SNOW) and returns whether its +0x48 data pointer is set; scripts wait on it after _REQUEST_ENVIRONMENT_PRESET and release with 0x3CFD. Window IsBullet < x < IsIncident."
}
```
