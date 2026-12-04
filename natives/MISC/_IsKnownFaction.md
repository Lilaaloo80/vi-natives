---
ns: MISC
aliases: ["_IS_GANG_HOSTILITY_ACTIVE", "_IS_LOCATION_ACTIVE"]
confidence: rage.tools estimate low
---
## _IS_KNOWN_FACTION

```c
// 0xFB1B5082EDF64AA7
BOOL _IS_KNOWN_FACTION(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0EC70",
 "calls": 8,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: byte +0 of faction record that _SET_FOUND_FACTION sets once (kingfishers in introboatchase, after this reads 0). Args are faction hashes (san4san, criminal). Renamed from GANG_DISCOVERED to keep FACTION noun; fits IsGameMode..IsLocal."
}
```
