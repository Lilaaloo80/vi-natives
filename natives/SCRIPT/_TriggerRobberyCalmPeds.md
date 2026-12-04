---
ns: SCRIPT
confidence: rage.tools estimate low
---
## _TRIGGER_ROBBERY_CALM_PEDS

```c
// 0xB01C41F816321FF0
void _TRIGGER_ROBBERY_CALM_PEDS(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0446A690",
 "calls": 21,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: site by hash (table 0x14ab76980): sends event 0x11F803DE to every site ped (+0xf0/+0xf8), sets item flag 0x2000, sets site state +0x18c to 1 and notifies; scripts call it on cleanup or when no threat remains. Sorts _TRIGGER_ROBBERY_ALERT_..<x<_ITEM_.."
}
```
