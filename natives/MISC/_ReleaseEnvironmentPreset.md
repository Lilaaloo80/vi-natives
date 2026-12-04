---
ns: MISC
aliases: ["_RELEASE_HASH_REQUEST", "_RELEASE_AREA_DATA"]
confidence: rage.tools iter1-medium
---
## _RELEASE_ENVIRONMENT_PRESET

```c
// 0x3CFD57A79D6877CE
void _RELEASE_ENVIRONMENT_PRESET(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E8EE00",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03E8EE00->0x03E9A170 removes current thread entry matching presetHash from singleton 0x14856e340 (shared with 0x5F1F _REQUEST_ENVIRONMENT_PRESET & 0x53E6 poll). airportheistgangintegrationintro.cs releases after 0x53E6. Not PRELOAD_CLOUD_HAT. Window POPULATE_NOW..REMOVE_*"
}
```
