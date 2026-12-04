---
ns: MISC
confidence: corroborated
---
## SET_GAME_PAUSED

```c
// 0xD74E21B50513F772
void SET_GAME_PAUSED(BOOL paused);
```

Pauses (true) or resumes (false) the whole game. Only scripts that own a pause screen use it.

### Behaviour (from the code, not run in game)

The handler takes the native lock and passes `arg != 0` to an internal function. When the flag is non-zero that function writes 1 to a global byte at 0x14744627A and 0 to the byte at 0x14744627B, otherwise it writes 0 and 1 respectively (the two bytes always hold opposite values). It then loops over a global table of entries, skipping the one passed in RCX, and sets a byte at offset 0x39D on every entry whose offset 0x348 field is non-zero and whose byte at 0x39E equals 1; what these entries are was not identified.

### Why it was not run

The flag is a game-wide pause, not a per-script one. Calling it from a script pauses the whole game, and a second call to resume it cannot be guaranteed if the calling script is itself stopped by the pause.

### Usage in scripts

The only two scripts that call it set `true` right after the player activates an interaction context (`ActivateContext` with a fixed hash) and set `false` when that context is deactivated and released, so it is used to hold the game while a full-screen interaction is open. The 18 sampled calls pass `false` 14 times and `true` 4 times.

## Parameters
* **paused**: True to pause the game, false to resume it. Any non-zero value counts as true.

## Research
```json
{
 "rva": "0x03E906E0",
 "calls": 18,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xFAEC088D28B1DE4A (SET_GAME_PAUSED)"
}
```
