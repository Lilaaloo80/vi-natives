---
ns: MAP
aliases: ["_SET_MINIMAP_ZONE"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_CURRENT_MAP_ZONE

```c
// 0x439336FF59A81362
void _SET_CURRENT_MAP_ZONE(Hash zone);
```

## Parameters
* **zone**:

## Research
```json
{
 "rva": "0x044C2C00",
 "calls": 21,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "If the minimap manager's zone (read via the _RESET_MINIMAP_CURRENT_ZONE helper) differs, writes it and refreshes the waypoint data; scripts pass Hash(\"void\") / Hash(\"world\"); modpapi calls it _SET_MINIMAP_ZONE, which sorts outside the window [RDR2 same native: _SET_MINIMAP_ZONE] [RDR2 same native: _SET_MINIMAP_ZONE] [R"
}
```
