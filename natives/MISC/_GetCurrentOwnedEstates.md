---
ns: MISC
aliases: ["_GET_CURRENT_OWNED_PROPERTIES"]
confidence: rage.tools estimate low
---
## _GET_CURRENT_OWNED_ESTATES

```c
// 0x7D0EAC92549AC8DD
Any _GET_CURRENT_OWNED_ESTATES();
```

## Return value

## Research
```json
{
 "rva": "0x0445DCA0",
 "calls": 45,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: local player's character -> same registry 147bd5a00 walk as B444, {hash, kind} records; 45 sites pick kind 'property' (0xA7BCE98F), pass f_0 to 38C1 and log the GUID. Same registry 96C2/89DB scan with id 0"
}
```
