---
ns: PLAYER
aliases: ["_REGISTER_INTERACTION_CUSTOM_ROUTE_BLIP", "_REGISTER_ENTITY_WAYPOINT"]
confidence: rage.tools estimate low
---
## _REGISTER_INTERACTION_DISPLAY_TARGET

```c
// 0xFFE8FBF09FF2555D
void _REGISTER_INTERACTION_DISPLAY_TARGET(Any p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04504CB0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: ignores arg0, calls the same folded body as 0xA39F: builds a target (entity or coords) from the id and hands it to the UI/waypoint manager; shared.cs picks this or 0xA39F by a bool; between REGISTER_INTERACTION_COMPLETION/END."
}
```
