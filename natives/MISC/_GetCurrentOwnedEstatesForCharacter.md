---
ns: MISC
aliases: ["_GET_CURRENT_OWNED_PROPERTIES_FOR_CHARACTER"]
confidence: rage.tools estimate low
---
## _GET_CURRENT_OWNED_ESTATES_FOR_CHARACTER

```c
// 0xB444D69D74E254E2
Any _GET_CURRENT_OWNED_ESTATES_FOR_CHARACTER(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445DC50",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: character hash -> {hash, kind} array (class 0x3B0650FF) from the per-character estate registry 147bd5a00; twin of 7D0E for any character. Scripts pass _GET_PLAYER_CHARACTER_HASH; kind can be 'property'. Sorts before 7D0E"
}
```
