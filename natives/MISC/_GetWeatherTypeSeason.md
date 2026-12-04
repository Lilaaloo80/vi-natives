---
ns: MISC
aliases: ["_GET_WEATHER_TYPE_OVERRIDE"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_WEATHER_TYPE_SEASON

```c
// 0xA8DEA12430B4DBDA
Hash _GET_WEATHER_TYPE_SEASON();
```

## Return value

## Research
```json
{
 "rva": "0x03E88930",
 "calls": 12,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Returns the hash at [0x14ab46538 + idx*0x18] of the current weather cycle (shared with _GET_WEATHER_TYPE_FROZEN); scripts compare it with Hash(\"Spring\"), Hash(\"Summer\") to choose seasonal ambience, so it is the current season."
}
```
