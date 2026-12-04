---
ns: SCRIPT
aliases: ["_SET_ROBBERY_SITE_ENTITIES_AS_THREATS"]
confidence: rage.tools estimate low
---
## _LINK_ENTITIES_TO_ROBBERY_SITE

```c
// 0x03ED278E087DC09F
void _LINK_ENTITIES_TO_ROBBERY_SITE(Hash p0, Any* p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04469B50",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: job 14446c4c0: site by hash in DAT_14ab76980; each listed entity (or all of site +0xf0 when empty) goes to 142dfe2a0(site,entity,toggle), which adds/removes it on every member ped. Scripts hide a prop then call (site,[prop],1)."
}
```
