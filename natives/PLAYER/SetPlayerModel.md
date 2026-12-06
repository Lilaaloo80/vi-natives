---
ns: PLAYER
confidence: verified-descriptive
---
## SET_PLAYER_MODEL

```c
// 0x895CEAF912BFC7FF
void SET_PLAYER_MODEL(int player, Hash model, BOOL p2);
```

Asks the game to change a player's model. In this build the request has no effect.

The handler passes its three arguments to a function (rva `0x0451BDA0`) that adds them to a queue of 16 requests at rva `0x06D31698`. Each request is 24 bytes: the player index (byte), `0x1FFFF`, the model key and the flag. The count is at `0x06D31820` and the write index at `0x06D31818`. A second function (rva `0x0451D160`, reached only through a pointer) adds requests for a ped instead of a player index.

No code and no stored pointer reads the queue. Tested in the game: after one call with a loaded model (`cs_abel`) the count went from 0 to 1 and stayed at 1 for 180 frames, and the player's model did not change.

To give the player another model, create a ped of that model and move the player into it with `_CHANGE_PLAYER_TO_PED`.

## Parameters
* **player**: The player index. The handler reads one byte.
* **model**: The full 64-bit model key, as `GET_ENTITY_MODEL` returns it.
* **p2**: Stored with the request. The one call in the game's scripts passes false.

## Research
```json
{
 "rva": "0x044FCDC0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xED40380076A31506 (SET_PLAYER_MODEL) | handler reads byte player, qword model, bool and calls 0x451BDA0, which only adds a request to a 16-entry queue at 0x6D31698; no code or data reference reads it | tested in the game: queue count 0 -> 1 and stays, model unchanged"
}
```
