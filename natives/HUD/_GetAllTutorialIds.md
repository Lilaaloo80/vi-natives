---
ns: HUD
aliases: ["GET_AVAILABLE_INTERACTION_COUNT", "_GET_ALL_ITEM_INTERACTION_IDS"]
confidence: rage.tools iter2-medium
---
## _GET_ALL_TUTORIAL_IDS

```c
// 0x5448A7292CE1DA13
Any* _GET_ALL_TUTORIAL_IDS();
```

## Return value

## Research
```json
{
 "rva": "0x044BE4A0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Returns a script array of HashString (service type FB9ED3D4) with the key of every live 0x48-byte record in table 149e24d70, the table 0x8459 reads into TutorialActionData; shared.cs calls it in the tutorial escalation class."
}
```
