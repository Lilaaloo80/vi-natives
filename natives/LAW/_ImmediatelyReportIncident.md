---
ns: LAW
aliases: ["_HALT_INCIDENT"]
confidence: rage.tools iter2-medium
---
## _IMMEDIATELY_REPORT_INCIDENT

```c
// 0x075570F6E288FDC5
void _IMMEDIATELY_REPORT_INCIDENT(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E825E0",
 "calls": 79,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Incident by id (pool 0x14a02ceb8 +0x2c2c); if active sets +0xb26e bit 2, creates a law dispatch response (145bba060), flags +0xaca8|=0xf, alerts law peds that can see the target and reports spotted; scripts use it when arresting. Window ok."
}
```
