---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_PLAYER_ACTION_POINT_CONTEXT_NAME

```c
// 0x9D082B7562BFD308
void _SET_PLAYER_ACTION_POINT_CONTEXT_NAME(int p0, Any p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045073F0",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: interaction-group command class 0x3749B9DF (queue +0x7430, as APPEARANCE/CHARACTER_VOICE/DIALOGUE_CONTEXT) carrying a localized text; _REGISTER_INTERACTION_GROUP_FROM_STRUCT sets the same class. CharacterVoice < x < DialogueContext."
}
```
