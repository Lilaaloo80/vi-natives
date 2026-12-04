---
ns: MISC
confidence: rage.tools exe-behaviour-medium
---
## _REQUEST_OUTFIT_NAMED

```c
// 0x9E4F889A82485E21
Any _REQUEST_OUTFIT_NAMED(int presetHash, Any cancellationToken, int taskType);
```

Asks the game to load an outfit preset by its name hash and returns a task that completes with a 12-byte appearance handle.

### Behaviour (read from the game's code, not run in the game)

The handler looks the hash up in the game's table of outfit presets. A preset says which body type it is for and names either a kit item or a whole outfit; the handler builds the matching key and queues the request. Like the other outfit requests it returns a task, which a game script would `await`; the result is a 12-byte appearance handle (two dwords, a byte and a type byte).

A hash of 0 or a hash that is not in the preset table gives a task that is already finished with an empty handle (its first dword is 0).

### Use in scripts

No decompiled script calls it: it only appears in an unused helper that forwards the hash and a cancellation token. The same presets are prefetched by scripts with `_REQUEST_OUTFIT_PRELOAD`, which takes only the preset hash.

### Calling it from a vi-scripting script

The last argument is the calling script's own type id for `Task<CharacterAppearanceHandle>`, which a vi-scripting script does not have and cannot wait on, so this native was not run in the game: a made-up id risks a fault inside the game.

## Parameters
* **presetHash**: Name hash of an outfit preset. 0 or an unknown hash gives an already finished task with an empty handle.
* **cancellationToken**: Cancellation token of the calling script's async code.
* **taskType**: The calling script's type id for the result task (`Task<CharacterAppearanceHandle>`).

## Return value
A task that completes with the 12-byte appearance handle of the requested preset (first dword 0 when nothing could be requested).

## Research
```json
{
 "rva": "0x03E8F720",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(preset hash, cancel token, caller line) -> Task: 1414739b0(hash) looks the hash up in the outfit preset map DAT_14ab567b8 (entry: body byte +8, kit or outfit +0xc, item +0x10), 141a67880 picks a kit-item key (141a67930) or an outfit key (141a678a0), then queues it; _REQUEST_OUTFIT_PRELOAD (0xF271, low) prefetches from the same map, so it sorts before that"
}
```
