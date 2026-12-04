---
ns: SCRIPT
confidence: corroborated
---
## GET_ID_OF_THIS_THREAD

```c
// 0x9410969FAAADA3CB
int GET_ID_OF_THIS_THREAD();
```

Returns the id of the script thread that is calling it, or 0 when the caller is not a script thread.

### Behaviour

The handler reads the current script thread from the calling thread's local storage and returns the thread's id (the field at +0x348 of the thread object); the value is 0 when no script thread is current. The id is the key of the game's script thread table, and is what `GET_NAME_OF_SCRIPT_WITH_THIS_ID` and the thread-guid natives take (scripts call `SCRIPT._GET_SCRIPT_THREAD_GUID(SCRIPT.GET_ID_OF_THIS_THREAD())`, and pass the id as the owner argument of `PERSCHAR._RELEASE_PERSCHAR_OWNERSHIP`).

### What was observed

Called from a vi-scripting script, the native returned 0 every time, which is the no-script-thread case: scripts run by vi-scripting are not game script threads. A non-zero id could not be produced here, so the exact range and stability of ids are unknown; only the code path and the script usage show what a game script gets.

## Return value
The id of the calling script thread, or 0 when there is none (always 0 from a vi-scripting script).

## Examples
Read the current thread id

```lua
local threadId = GetIdOfThisThread()
print(('Script thread id: %d'):format(threadId))
```

## Research
```json
{
 "rva": "0x04468FF0",
 "calls": 26528,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x55525C346BEF6960 (GET_ID_OF_THIS_THREAD)"
}
```
