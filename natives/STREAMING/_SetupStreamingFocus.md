---
ns: STREAMING
aliases: ["_SET_WEATHER_SAMPLE_COORDS"]
confidence: rage.tools iter2-medium
---
## _SETUP_STREAMING_FOCUS

```c
// 0xF1D3C794F879B039
void _SETUP_STREAMING_FOCUS(Vector3 p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A953E0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Appends (coords,int) to a 6-entry queue in the streaming focus struct 14ab56f20 (_IS_FOCUS_SET reads it); 140885da0 flushes it into the focus list (1427600d0) and resets. shared.cs feeds the rendered cam coord, -1. _SET_WORLD_OBJECT_STATE < x < _SHIELD_*."
}
```
