---
ns: AUDIO
aliases: ["_ADD_RADIO_EMITTER_TRACK_CALLBACK"]
confidence: rage.tools iter2-medium
---
## _ADD_RADIO_EMITTER_TOGGLE_CALLBACK

```c
// 0x162F83ECA6218A46
int _ADD_RADIO_EMITTER_TOGGLE_CALLBACK(Entity p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF0C80",
 "calls": 8,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Callback type 3 on the entity radio emitter (141c2efb0); delegates take a bool: mechaniccontact sets/clears a flag on 0/1, story000 stores it as the vehicle radio-on flag beside 0x0EBE's station. Sorts between 0x11D6 and 0x0EBE"
}
```
