---
ns: TASK
confidence: rage.tools iter2-medium
---
## _SET_WALK_AND_TALK_STYLE

```c
// 0xEA9D86AA43C6E811
void _SET_WALK_AND_TALK_STYLE(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C3FF0",
 "calls": 12,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Sets a preset index (145b2f540 table) on follow-and-converse task 0xDD or lead task 0xDE, else on the player's walk-with component +0x10c0. Scripts toggle 1/0 with max move blend ratio. Matches PED::_SET_WALK_AND_TALK_PARTNER; SetWalk < SET_WAYPOINT_OFF."
}
```
