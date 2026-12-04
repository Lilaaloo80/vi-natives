---
ns: AUDIO
confidence: rage.tools exe-ghidra-medium
---
## _GET_CURRENT_TRACK_DURATION

```c
// 0xBD161DCEA2827A85
float _GET_CURRENT_TRACK_DURATION(Hash radioStation);
```

## Parameters
* **radioStation**:

## Return value

## Research
```json
{
 "rva": "0x04BF3CC0",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Station hash -> station -> current track (same path as _GET_CURRENT_TRACK_TIME) -> returns the track length as float; scripts read it beside _GET_CURRENT_TRACK_TIME and test it <= 0."
}
```
