---
ns: PATH
aliases: ["_RESET_RADAR_GPS_FLAG"]
confidence: rage.tools estimate low
---
## _RESET_RADAR_GPS_SETTING

```c
// 0xB6FE1171701C7161
void _RESET_RADAR_GPS_SETTING(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C11F60",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: reset twin of _SET_VALUE_OF_GPS_SETTING: same GPS mgr 147bc7e88 settings block, idx 0/1 clears the override flag at +0/+8 the setter writes {1,value} to. Precinct script sets (1,3) then resets 1. Window forces Reset[Pr..Ren]; RADAR guessed."
}
```
