---
ns: PLAYER
confidence: verified-medium
---
## _CHANGE_PLAYER_TO_PED

```c
// 0x0AB768C90340657C
BOOL _CHANGE_PLAYER_TO_PED(int player, Ped ped, BOOL p2, BOOL p3, BOOL p4);
```

Moves a player's control and the gameplay camera to another ped. `PLAYER_PED_ID` returns the new ped once the switch is done, which can take a few frames.

This is how to give the player another model in this build, because `SET_PLAYER_MODEL` has no effect:

1. Create a ped of the model where the player stands. A plugin must create it inside a script context, or the game refuses it.
2. Make it visible: peds from the game's async create can start invisible.
3. Call this native with `(player, ped, true, false, false)`.
4. Wait until `PLAYER_PED_ID` returns the new ped.

The old ped stays in the world. Keep it hidden to switch back later with the same call.

Tested in the game: the player went from the story character to `cs_abel` and back again. The camera followed both times.

## Parameters
* **player**: The player index, from `GET_PLAYER_INDEX`.
* **ped**: The ped the player takes over.
* **p2**: true in the tested call.
* **p3**: false in the tested call.
* **p4**: false in the tested call.

## Return value
A BOOL. Do not rely on it: check `PLAYER_PED_ID` instead.

## Research
```json
{
 "rva": "0x044FCEA0",
 "calls": 9,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "(player, ped, bool, bool, bool) -> bool: local player and CPed resolved, FUN_14284a940(player manager FUN_145506990, ped, b1, b2) switches the player to that ped; scripts pass _GET_PERSCHAR_PED_INDEX(...) when the current character is not player_jason 0x072B3FF4; sorts after _CHANGE_PLAYER_PERSCHAR_ASYNC; the list name CHANGE_PLAYER_PED is held by 0xF4F8302A9720DDC6 (0x445C5A0) | tested in the game: (player, created cs_abel ped, true, false, false) moved control and camera, PLAYER_PED_ID returned the ped; the same call moved back to the story character"
}
```
