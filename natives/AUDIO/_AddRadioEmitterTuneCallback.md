---
ns: AUDIO
confidence: rage.tools iter2-medium
---
## _ADD_RADIO_EMITTER_TUNE_CALLBACK

```c
// 0x0EBE4BD680AD8903
int _ADD_RADIO_EMITTER_TUNE_CALLBACK(Entity p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF0D50",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Callback type 2 on the entity radio emitter; delegate gets the station (moteljanitor compares it with the hash it applied, story000 stores it); gamemodes routes it like _ADD_RADIO_STATION_CALLBACK. Sorts before ADD_RADIO_STATION_CALLBACK"
}
```
