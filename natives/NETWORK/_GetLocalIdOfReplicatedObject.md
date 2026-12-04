---
ns: NETWORK
aliases: ["_GET_LOCAL_OWNER_OF_REPLICATED_OBJECT"]
confidence: rage.tools iter2-stub
---
## _GET_LOCAL_ID_OF_REPLICATED_OBJECT

```c
// 0xF4E94F908573B33D
int _GET_LOCAL_ID_OF_REPLICATED_OBJECT(Any p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C13550",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Stub: writes 0, argument unused. worldevents uses the non-zero int as a dictionary key mapping back to the object's slot, removed beside 0x217B/0xE62A, so an id not an owner. Sorts GetListOfOnlineItems..GetMobilePhone."
}
```
