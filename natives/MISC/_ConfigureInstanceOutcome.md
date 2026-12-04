---
ns: MISC
aliases: ["_CONNECT_ID_TO_SECONDARY_GUID"]
confidence: rage.tools r1-medium
---
## _CONFIGURE_INSTANCE_OUTCOME

```c
// 0x62DA3479F92C2A34
void _CONFIGURE_INSTANCE_OUTCOME(Hash p0, int p1, int p2, int p3, int p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x04A7FFA0",
 "calls": 2,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "Outer map 0x14a922ef8 keyed by type hash, inner map by arg 2 holding three ints; the table 142b26fe0 applies on _RECORD_*_OUTCOME. gamemodes setup loop beside 0x161F (cooldown twin), zeros when empty. Nothing GUID-like; fits ConfigureCooldown..Control."
}
```
