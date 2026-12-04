---
ns: MISC
aliases: ["_GET_ENTRY_HASH_FOR_LOCATION", "_GET_FIXED_LOCATION_TYPE_PARENT"]
confidence: rage.tools estimate low
---
## _GET_ENCLOSING_LOCATION

```c
// 0xAB054F7E44472D20
int _GET_ENCLOSING_LOCATION(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD1D70",
 "calls": 11,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: 1/1: returns field +0x88 of the content location record (142f04fe0), 0 when none; gamemodes requires it to equal the current location id, story000 chains it from a stored location. Parent-location reading; between GetDoors.. and GetEntryOf.."
}
```
