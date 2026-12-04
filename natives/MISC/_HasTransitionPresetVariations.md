---
ns: MISC
aliases: ["_HAS_RESERVED_AMBIENT_PEDS_LOADED"]
confidence: rage.tools estimate low
---
## _HAS_TRANSITION_PRESET_VARIATIONS

```c
// 0x84CF02E7B3799D9D
BOOL _HAS_TRANSITION_PRESET_VARIATIONS();
```

## Return value

## Research
```json
{
 "rva": "0x03E89160",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: environment preset singleton (SET_SNOW, _REQUEST/_RELEASE_ENVIRONMENT_PRESET): current script's preset data +0x24 (variation map count) != 0; scripts then reserve (0x7F5A) or restore (0xAD8A) a stored id. Window HasPl.. < x < HitPool."
}
```
