---
ns: MAP
aliases: ["CLEAR_SCENARIO_SPAWN_HISTORY", "_CLEAR_SCENE_STATE", "_CLEAR_SCRIPTED_OVERRIDE"]
confidence: rage.tools estimate low
---
## _CLEAR_SELECTED_MAP_LOCATION

```c
// 0x06F0F25CE8AA699A
void _CLEAR_SELECTED_MAP_LOCATION();
```

## Research
```json
{
 "rva": "0x03E832D0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: empties the location stack 1498f8058 (count 1498f8054, the stack 0x1911 pushes) and writes its root id into the locked record 149e254a0; gamemodes calls it with _SET_MAP_LOCATION_VISIT_TRACKING_ENABLED(0) when the map UI closes"
}
```
