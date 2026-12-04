---
ns: LAW
aliases: ["_SET_FORCE_SUPPRESS_CRIMES"]
confidence: rage.tools iter2-medium
---
## _SET_FORCE_SUPPRESS_INCIDENTS

```c
// 0xD41C3E867A5D4652
void _SET_FORCE_SUPPRESS_INCIDENTS(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E90630",
 "calls": 115,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Sets bit 5 of law flag byte 0x14a1e8940; _CREATE_INCIDENT_FOR_ENTITY_FIRE bails on bits 1/3/5 and bit 3 is _DISABLE_INCIDENTS_THIS_FRAME, so this is its persistent form. Paired with _SET_INVESTIGATIONS_SUPPRESSED (bit 6) in cutscenes."
}
```
