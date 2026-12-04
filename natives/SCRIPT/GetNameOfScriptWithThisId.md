---
ns: SCRIPT
aliases: ["_GET_HASH_OF_THREAD"]
confidence: rage.tools exe-behaviour+list-medium
---
## GET_NAME_OF_SCRIPT_WITH_THIS_ID

```c
// 0xCA4D7C2F8DB34762
Hash GET_NAME_OF_SCRIPT_WITH_THIS_ID(int threadId);
```

Returns the name hash of the script that owns the thread with the given id, or 0 when there is no such thread or it is ending.

### Behaviour

The handler looks the thread id up in the game's script thread table and returns the 32-bit name hash stored in the thread object (+0x2b8), the same value `GET_HASH_OF_THIS_SCRIPT_NAME` returns for the calling script. The result is 0 when the id is 0, when no thread has that id, or when the thread's state byte (+0x344) is 4, 5, 6 or 7 (dying or finished states, as read from the code).

### Use

Game scripts pass the id from `GET_ID_OF_THIS_THREAD` (the calling script's own name) or an id stored in a data structure for another script, e.g. as the name given to `MISC._CREATE_SCRIPT_AREA` (0xB63FE7D7.cs:17333).

### What was observed

Only id 0 could be run: `GetNameOfScriptWithThisId(GetIdOfThisThread())` returned 0, because scripts run by vi-scripting are not game script threads and their thread id is 0. The valid-id case comes from the disassembly and the way game scripts use the result; no non-zero id was available to confirm it.

## Parameters
* **threadId**: Id of a script thread, as returned by GET_ID_OF_THIS_THREAD.

## Return value
The name hash of the script running the thread, or 0 when the id is 0, unknown or the thread is ending.

## Examples
Get the name hash of the current script

```lua
local scriptName = GetNameOfScriptWithThisId(GetIdOfThisThread())
print(('Script name hash: 0x%X'):format(scriptName))
```

## Research
```json
{
 "rva": "0x0445E410",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "(thread id) -> hash: 145e52510 maps the id to the thread (+0x348, 144f61f30) and returns +0x2b8, the script name hash GET_HASH_OF_THIS_SCRIPT_NAME reads (1420f36c0), 0 for a dying thread (state +0x344 4..7); GTA V's name, a hash for the string as VI does; RDR's GET_HASH_OF_THREAD fits the code but sorts before GET_IDEAL_PLAYER_SWITCH_TYPE"
}
```
