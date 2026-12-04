---
ns: STREAMING
aliases: ["_REQUEST_GUID_ASSET", "_REGISTER_GUID_ENTITY_WITH_KEY"]
confidence: rage.tools iter2-medium
---
## _LOAD_GUID_ASSET_WITH_KEY

```c
// 0x87B39BF60F47B847
Any _LOAD_GUID_ASSET_WITH_KEY(Any* p0, Any p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044606B0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Same Guid->id + request table 147bd7930 as _LOAD_GUID_ASSET but mixes an extra 64-bit key; returns the request key. shared.cs calls it instead of _LOAD_GUID_ASSET under flag 0x08000000; sits just before it (longer form sorts first)."
}
```
