---
ns: PED
aliases: ["_CREATE_AI_GROUP"]
confidence: rage.tools iter2-medium
---
## _CREATE_EMPTY_AI_GROUP

```c
// 0x9E922CE01563A2C8
Entity _CREATE_EMPTY_AI_GROUP();
```

## Return value

## Research
```json
{
 "rva": "0x04BF3240",
 "calls": 433,
 "arg_cells": 0,
 "return_cells": 2,
 "evidence": "Allocates an object from pool 0x14aa552d8 (the AI-group pool of _ADD_MEMBER_TO_AI_GROUP/_IS_PED_PART_OF_AI_GROUP), registers it with the script, returns a 2-cell handle; scripts then _ADD_MEMBER_TO_AI_GROUP(h,0,PLAYER_PED_ID); CreateAi fails window"
}
```
