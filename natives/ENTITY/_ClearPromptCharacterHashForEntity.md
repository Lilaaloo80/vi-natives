---
ns: ENTITY
aliases: ["_CLEAR_PED_PERSONALITY"]
confidence: rage.tools estimate low
---
## _CLEAR_PROMPT_CHARACTER_HASH_FOR_ENTITY

```c
// 0x769471CF0B53E802
void _CLEAR_PROMPT_CHARACTER_HASH_FOR_ENTITY(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E83150",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: zeroes the hash at +0x20 of entity component 0x32, the field 0xB565 sets; script calls 0xB565(ped,v) when v set, else this. Noun shared with 0xB565/0x3A65; HASH > FOR keeps it after 0x3A65 in CLEAR_OVERRIDE_WEATHER..CLEAR_ROOM_FOR_ENTITY"
}
```
