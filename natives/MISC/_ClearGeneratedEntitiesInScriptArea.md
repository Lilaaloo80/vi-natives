---
ns: MISC
confidence: rage.tools estimate low
---
## _CLEAR_GENERATED_ENTITIES_IN_SCRIPT_AREA

```c
// 0x3CF6F9E680CEF858
void _CLEAR_GENERATED_ENTITIES_IN_SCRIPT_AREA(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BC7AA0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: looks the script area up by name hash, walks the GUID-keyed record registry (lock 14a9ec910) and drops records whose position lies in the area; same registry 0xB801 and 0x4792 use. Called before _CLEAR_VOLUME_AREA. Noun guessed."
}
```
