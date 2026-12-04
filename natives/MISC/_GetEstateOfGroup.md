---
ns: MISC
aliases: ["_GET_ESTATE_GROUP_HASH"]
confidence: rage.tools estimate low
---
## _GET_ESTATE_OF_GROUP

```c
// 0x1460DCEE7DFF25A3
Hash _GET_ESTATE_OF_GROUP(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445DF00",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: binary-searches the group table 147bd5a40 by key and returns the estate hash at +0x28 (the hash 38C1/2F4A match first, and 142b219d0 resolves in 147bd5be8). Scripts name it via _GET_PROPERTY_INFO and feed it to AC4B"
}
```
