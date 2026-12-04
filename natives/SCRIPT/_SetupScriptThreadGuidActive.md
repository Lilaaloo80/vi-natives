---
ns: SCRIPT
aliases: ["_SETUP_SCRIPT_THREAD_PAUSED", "_SET_ZONE_ENABLED"]
confidence: rage.tools iter1-medium
---
## _SETUP_SCRIPT_THREAD_GUID_ACTIVE

```c
// 0x16D61BD21189FA24
void _SETUP_SCRIPT_THREAD_GUID_ACTIVE(int zone, BOOL toggle);
```

## Parameters
* **zone**:
* **toggle**:

## Research
```json
{
 "rva": "0x03E921F0",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03E921F0->0x019075A0 resolves script thread (0x144f61f30), reads 16B program GUID at +0x410/+0x420 & inserts/removes it in 0x147bc47b8 (shares 5 globals with _SETUP_SCRIPT_THREAD_TAG_SCOPE). gamemodes.cs calls after _SET_PROGRAM_GUID_FOR_THREAD. Not SET_ZONE_ENABLED."
}
```
