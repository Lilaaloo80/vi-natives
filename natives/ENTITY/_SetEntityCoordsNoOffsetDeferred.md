---
ns: ENTITY
confidence: verified-medium
---
## _SET_ENTITY_COORDS_NO_OFFSET_DEFERRED

```c
// 0x8A3BB2FCB3507760
void _SET_ENTITY_COORDS_NO_OFFSET_DEFERRED(Entity entity, Vector3 coords, BOOL p2, BOOL p3, BOOL p4, float p5);
```

The queued form of SET_ENTITY_COORDS_NO_OFFSET. It stores the move, and a frame task (0x141B74230) makes it later in the frame through the same core (0x141B74440).

Use it to move an entity every frame from outside the game's scripts. A script hook tick runs on a script worker thread, in parallel with other game jobs. SET_ENTITY_COORDS_NO_OFFSET moves the entity at once on that thread and races those jobs. Called every frame on the player ped, it crashed the game within seconds (a pure virtual call in a worker job). The same loop with this native and the arguments below ran without a crash, and the ped moved.

Shipped scripts call this form 1297 times and the direct form 158 times. For the player they pass `(ped, coords, false, true, true, -1.0)`.

In the core, for a ped:
- `p2` true sets bit 0x10 of the move flags.
- `p3` true runs an extra step (0x1453ECC10) before the move.
- `p4` true sets bit 0x40 of the move flags.
- The core sets bit 0x02 itself for a far move.

## Parameters
* **entity**: The entity to move.
* **coords**: The new position. No offset is applied.
* **p2**: Sets move flag 0x10. Scripts pass false for the player.
* **p3**: Runs an extra step before the move. Scripts pass true for the player.
* **p4**: Sets move flag 0x40. Scripts pass true for the player.
* **p5**: Unknown. Scripts pass -1.0.

## Research
```json
{
 "rva": "0x03CD7220",
 "calls": 1297,
 "arg_cells": 8,
 "return_cells": 0,
 "evidence": "queues {entity, vector, 3 bools, float} in DAT_1492df780, drained by FUN_141b74230 into FUN_145872c60 -> FUN_141b74440 (the SET_ENTITY_COORDS_NO_OFFSET core); no heading; called with SET_ENTITY_ROTATION/HEADING"
}
```
