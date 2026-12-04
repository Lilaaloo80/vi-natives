---
ns: MISC
aliases: ["_TELEMETRY_ACTIVITY_SET_FIELD_UINT"]
confidence: rage.tools iter2-medium
---
## _TELEMETRY_EVENT_SET_UINT

```c
// 0x8BEF648E427E71EE
void _TELEMETRY_EVENT_SET_UINT(int p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044CAD40",
 "calls": 28,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Event field setter twin: field type byte must be 4, 4-byte write; scripts pass unsigned/hash values (vehicle name hash to field 12, high words of longs) and reset field 6 to 0 after a keep-alive send; last before _TELEMETRY_FAST_TRAVEL"
}
```
