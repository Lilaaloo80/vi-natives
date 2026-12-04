---
ns: PLAYER
confidence: rage.tools estimate low
---
## _IS_STORY_PARTNER_PENDING

```c
// 0xAAA541CDE20D92EE
BOOL _IS_STORY_PARTNER_PENDING();
```

## Return value

## Research
```json
{
 "rva": "0x04503C40",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns player manager byte +0x13d, beside +0x13c of _IS_SWITCH_PARTNER_ACTIVE; no native writes it. One story000 cleanup call with result unused. Window IsStoryCharacterUnlocked..IsStoryVehicle; noun guessed."
}
```
